# 비밀 값: Vault + External Secrets

## 무엇을

- **Vault 1.21.2** (ns `security`): KV v2, 마운트 `secret/`. 재시작하면 **수동 unseal** 필요.
- **External Secrets Operator** (chart 2.5.0): Vault 값을 읽어 쿠버네티스 Secret 으로 만든다.
- Git 에는 `ExternalSecret`(어느 경로의 어느 키를 읽을지)만 있고 값은 없다. 두 CI 가 gitleaks 로 검사한다.

```mermaid
flowchart LR
  H([사람]) -->|vault kv put| V[(Vault<br/>secret/)]
  subgraph platform["플랫폼 ns"]
    CSS[ClusterSecretStore<br/>vault-backend] 
  end
  subgraph tenant["테넌트 ns (aiops, mcp, demo, mlops)"]
    SS[SecretStore vault<br/>SA eso-vault] --> ES[ExternalSecret] --> SEC[Secret] --> POD[Pod env]
  end
  V -->|role eso, 전체| CSS
  V -->|role kube-chatops<br/>kube-chatops/* 읽기만| SS
```

Git 에는 화살표 오른쪽(ExternalSecret)만 있다. 값은 Vault 와 클러스터 Secret 에만 있다.

## 저장소(Store) 구조와 이유

| Store | 종류 | 쓸 수 있는 곳 | 읽을 수 있는 Vault 경로 |
|---|---|---|---|
| `vault-backend` | ClusterSecretStore | `cicd, keycloak, monitoring, storage, frontend` (`spec.conditions`) | `secret/*` 전체 (Vault role `eso`) |
| `vault` | SecretStore, 테넌트 ns 마다 (`aiops, mcp, demo, mlops`) | 그 네임스페이스 | `secret/kube-chatops/*` 읽기만 (Vault role `kube-chatops`, policy `kube-chatops`) |

- 왜 나눴나: ClusterSecretStore 는 기본적으로 **모든 네임스페이스**에서 쓸 수 있어서, 테넌트가 `ExternalSecret` 하나로 플랫폼 비밀 값(DB 관리자 비밀번호 등)을 가져갈 수 있다. `conditions`로 플랫폼 ns 만 허용하고, 테넌트는 자기 경로만 읽는 별도 role 을 쓴다.
- 테넌트 SecretStore 는 그 네임스페이스의 ServiceAccount `eso-vault` 토큰으로 Vault kubernetes auth 에 로그인한다. Vault role 은 SA `eso-vault` + ns 4개에만 묶여 있다.
- 검증(2026-11-25): `aiops`에서 `vault-backend`를 쓰는 ExternalSecret 을 만들면 `using cluster store "vault-backend" is not allowed from namespace "aiops"`로 거부된다.

## Vault 쪽 설정 (사람이 직접, 값은 Git 에 없음)

```
policy kube-chatops:  path "secret/data/kube-chatops/*" { capabilities = ["read"] }
role   kube-chatops:  bound_service_account_names=eso-vault
                      bound_service_account_namespaces=aiops,mcp,demo,mlops
                      policies=kube-chatops
```

현재 들어 있는 경로: `secret/kube-chatops/slack` (bot_token, app_token), `secret/kube-chatops/anthropic` (api_key), `secret/kube-chatops/n8n` (encryption_key), `secret/kube-chatops/mcp` (prometheus, loki, k8s), `secret/kube-chatops/agent` (api_token).

값을 손으로 만들 때 Vault 파드에는 `openssl` 이 없다. `head -c 32 /dev/urandom | od -An -tx1 | tr -d ' \n'` 를 쓴다.
ESO 가 바로 다시 읽게 하려면 ExternalSecret 에 `force-sync=<시각>` 어노테이션을 단다 (기본 갱신 주기를 기다리지 않음).

## Vault 밖에서 만드는 비밀 값

클러스터 안에서만 쓰는 DB 비밀번호는 ESO **Password generator** 로 만든다 (사람이 알 필요 없음). 예: kube-chatops-deploy 의 `aiops/postgres/secrets.yaml`.
- `refreshInterval: "0"` → 처음 한 번만 생성.
- ExternalSecret 을 지우고 다시 만들면 새 비밀번호가 나오고, CNPG managed role 이 그 값을 따라간다 (Secret 라벨 `cnpg.io/reload: "true"`).
