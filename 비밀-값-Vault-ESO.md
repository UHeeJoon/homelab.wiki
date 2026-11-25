# 비밀 값: Vault + External Secrets

> 비밀번호와 API 키는 Vault 에만 두고, Git 에는 "어디서 무엇을 가져올지" 만 적는다. 테넌트는 자기 경로의 비밀 값만 읽을 수 있다.
> Vault 1.21.2 (ns `security`) · External Secrets Operator 차트 2.5.0 · `apps/secrets/`, `components/secrets/`

## 풀려는 문제

GitOps 는 "모든 것을 Git 에" 가 원칙인데, 비밀 값만은 Git 에 넣을 수 없다.
게다가 테넌트가 생기면서 문제가 하나 더 생겼다. 테넌트가 플랫폼의 비밀 값, 예를 들어 DB 관리자 비밀번호를 가져갈 수 있으면 안 된다.

## 동작 방식

```mermaid
flowchart LR
  H([사람]) -->|vault kv put| V[(Vault<br/>secret/)]
  subgraph platform["플랫폼 ns"]
    CSS[ClusterSecretStore<br/>vault-backend]
  end
  subgraph tenant["테넌트 ns: aiops, mcp, demo, mlops"]
    SS[SecretStore vault<br/>SA eso-vault] --> ES[ExternalSecret] --> SEC[Secret] --> POD[Pod env]
  end
  V -->|role eso, 전체| CSS
  V -->|role kube-chatops<br/>kube-chatops/* 읽기만| SS
```

- **Vault** 는 비밀 값을 보관하는 서버다. 여기서는 KV v2 엔진을 `secret/` 경로에 마운트해 쓴다.
- **External Secrets Operator(ESO)** 는 Vault 의 값을 읽어 쿠버네티스 Secret 을 만들어 주는 오퍼레이터다.
- Git 에는 `ExternalSecret`, 즉 "Vault 의 어느 경로에서 어느 키를 읽어 어떤 Secret 으로 만들지" 만 있다. 값 자체는 Vault 와 클러스터 Secret 에만 있다. 플랫폼과 테넌트 저장소 CI 모두 gitleaks 로 비밀 값이 커밋되지 않았는지 검사한다.

## 한 일

**플랫폼용과 테넌트용 저장소(Store)를 분리.** ESO 에서 Vault 에 접속하는 설정을 Store 라고 한다. 처음 쓰던 `ClusterSecretStore` 는 기본적으로 모든 네임스페이스가 쓸 수 있어서, 테넌트가 ExternalSecret 하나만 만들면 Vault 전체를 읽을 수 있는 구조였다. 그래서 둘로 나눴다.

| Store | 쓸 수 있는 곳 | 읽을 수 있는 Vault 경로 |
|---|---|---|
| `vault-backend` (ClusterSecretStore) | 플랫폼 ns 5개: cicd, keycloak, monitoring, storage, frontend | `secret/*` 전체 |
| `vault` (네임스페이스별 SecretStore) | 테넌트 ns 4개 각각 | `secret/kube-chatops/*` 읽기만 |

ClusterSecretStore 에는 `conditions` 로 플랫폼 네임스페이스만 허용했다. 테넌트 네임스페이스에는 각자 SecretStore 를 두고, 그 네임스페이스의 ServiceAccount `eso-vault` 토큰으로 Vault 에 로그인한다.

**Vault 쪽 권한은 최소로.** Vault 에 `kube-chatops` 정책과 역할을 만들었다. 정책은 `secret/data/kube-chatops/*` 읽기만 허용하고, 역할은 ServiceAccount `eso-vault` 와 테넌트 네임스페이스 4개에만 묶었다. 이 설정은 사람이 Vault 에서 직접 했고 Git 에는 없다.

```
policy kube-chatops:  path "secret/data/kube-chatops/*" { capabilities = ["read"] }
role   kube-chatops:  bound_service_account_names=eso-vault
                      bound_service_account_namespaces=aiops,mcp,demo,mlops
                      policies=kube-chatops
```

현재 kube-chatops 경로에는 Slack 토큰, Anthropic API 키, n8n 암호화 키, MCP 서버용 토큰, agent API 토큰이 들어 있다.

**사람이 알 필요 없는 비밀번호는 자동 생성.** 클러스터 안에서만 쓰는 DB 비밀번호는 Vault 에 넣지 않고 ESO 의 Password generator 로 만든다. `refreshInterval: "0"` 이라 처음 한 번만 만들어진다. ExternalSecret 을 지우고 다시 만들면 새 비밀번호가 생기고, CloudNativePG 가 Secret 라벨 `cnpg.io/reload: "true"` 를 보고 DB 계정 비밀번호를 따라 바꾼다.

**운영하며 익힌 것.**
- Vault 파드에는 `openssl` 이 없어서 무작위 값은 `head -c 32 /dev/urandom | od -An -tx1 | tr -d ' \n'` 로 만든다.
- Vault 에 값을 넣은 뒤 바로 반영하려면 ExternalSecret 에 `force-sync=<시각>` 어노테이션을 단다. 기본 갱신 주기를 기다리지 않아도 된다.
- Vault 는 재시작하면 봉인 상태가 되어 사람이 직접 unseal 해야 한다.

## 결과

2026-11-25 에 격리를 확인했다. `aiops` 네임스페이스에서 플랫폼용 `vault-backend` 를 쓰는 ExternalSecret 을 만들면 다음 오류로 거부된다.

```
using cluster store "vault-backend" is not allowed from namespace "aiops"
```

## 기술 선택

- **ClusterSecretStore 하나를 모두가 쓰는 대신 테넌트별 SecretStore.** 하나로 두면 설정은 간단하지만, 어떤 네임스페이스든 Vault 전체를 읽을 수 있다. 테넌트마다 Store 와 Vault 역할을 따로 두면 테넌트가 늘 때 설정이 조금 늘지만, 읽기 범위가 Vault 정책으로 강제된다.
- **사람이 쓰는 값은 Vault, 기계끼리만 쓰는 값은 Password generator.** DB 내부 비밀번호까지 Vault 에 손으로 넣을 필요는 없어서 나눴다.
