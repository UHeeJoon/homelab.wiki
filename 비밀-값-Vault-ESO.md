# 비밀 값: Vault + External Secrets

> 비밀번호와 API 키는 Vault 에만 두고, Git 에는 "어디서 무엇을 가져올지" 만 적는다. 테넌트는 자기 네임스페이스 경로의 비밀 값만 읽을 수 있다.
> Vault 1.21.2 (차트 0.32.0, ns `security`) · External Secrets Operator 차트 2.5.0 · `apps/secrets/`, `components/secrets/`, `components/operators/vault-unsealer/`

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
  subgraph tenant["테넌트 ns: aiops, mcp, demo, mlops, frontend"]
    SS[SecretStore vault<br/>SA eso-vault] --> ES[ExternalSecret] --> SEC[Secret] --> POD[Pod env]
  end
  V -->|role eso, 전체| CSS
  V -->|네임스페이스별 role<br/>자기 경로 읽기만| SS
```

- **Vault** 는 비밀 값을 보관하는 서버다. 여기서는 KV v2 엔진을 `secret/` 경로에 마운트해 쓴다.
- **External Secrets Operator(ESO)** 는 Vault 의 값을 읽어 쿠버네티스 Secret 을 만들어 주는 오퍼레이터다.
- Git 에는 `ExternalSecret`, 즉 "Vault 의 어느 경로에서 어느 키를 읽어 어떤 Secret 으로 만들지" 만 있다. 값 자체는 Vault 와 클러스터 Secret 에만 있다. 플랫폼과 테넌트 저장소 CI 모두 gitleaks 로 비밀 값이 커밋되지 않았는지 검사한다.

## 한 일

**플랫폼용과 테넌트용 저장소(Store)를 분리.** ESO 에서 Vault 에 접속하는 설정을 Store 라고 한다. 처음 쓰던 `ClusterSecretStore` 는 기본적으로 모든 네임스페이스가 쓸 수 있어서, 테넌트가 ExternalSecret 하나만 만들면 Vault 전체를 읽을 수 있는 구조였다. 그래서 둘로 나눴다.

| Store | 쓸 수 있는 곳 | 읽을 수 있는 Vault 경로 |
|---|---|---|
| `vault-backend` (ClusterSecretStore) | 플랫폼 ns 4개: cicd, keycloak, monitoring, storage | `secret/*` 전체 |
| `vault` (네임스페이스별 SecretStore) | kube-chatops ns 4개와 frontend 각각 | 그 네임스페이스가 쓰는 경로만, 읽기만 |

ClusterSecretStore 에는 `conditions` 로 플랫폼 네임스페이스만 허용했다. 테넌트 네임스페이스에는 각자 SecretStore 를 두고, 그 네임스페이스의 ServiceAccount `eso-vault` 토큰으로 Vault 에 로그인한다.

**Vault 쪽 권한은 최소로.** 처음(11-25)에는 Vault 에 `kube-chatops` 정책과 역할을 하나 만들었다. 정책은 `secret/data/kube-chatops/*` 읽기만 허용하고, 역할은 ServiceAccount `eso-vault` 와 테넌트 네임스페이스 4개에 묶었다. 이 설정은 사람이 Vault 에서 직접 했고 Git 에는 없다.

```
policy kube-chatops:  path "secret/data/kube-chatops/*" { capabilities = ["read"] }
role   kube-chatops:  bound_service_account_names=eso-vault
                      bound_service_account_namespaces=aiops,mcp,demo,mlops
                      policies=kube-chatops
```

**역할 하나를 네임스페이스별로 쪼갬 (12-03).** 위 구조는 테넌트와 플랫폼 사이는 막지만 테넌트 안은 막지 못했다. 역할 하나가 네 네임스페이스에 묶여 있어서, 예를 들어 `demo` 의 ExternalSecret 이 `aiops` 가 쓰는 값까지 읽을 수 있었다. 보안 검토에서 이 점이 나와 역할을 네임스페이스마다 하나씩(`kube-chatops-aiops`, `-mcp`, `-mlops`, `-demo`)으로 나누고, 각 역할은 그 네임스페이스의 `eso-vault` 계정에만 묶어 그 네임스페이스가 쓰는 경로만 읽게 했다.

같은 날 sapari 의 `frontend` 도 공용 `vault-backend` 에서 뺐다. `frontend` 는 테넌트인데 플랫폼용 Store 를 쓰고 있어서 Vault 전체를 읽을 수 있는 위치였다. 전용 역할 `frontend` 와 SecretStore 를 만들어 자기 경로만 읽게 했다.

현재 kube-chatops 경로에는 Slack 토큰, Anthropic API 키, n8n 암호화 키, MCP 서버용 토큰, agent API 토큰, 그리고 12-13 부터 수정안 루프가 쓰는 Argo CD 읽기 토큰이 들어 있다. MinIO 의 테넌트 전용 사용자(`mlops`, `aiops-pg` 백업)도 키는 테넌트 경로에 두고, 플랫폼의 MinIO 준비 Job 과 테넌트가 같은 값을 읽는다([MinIO와 백업](MinIO와-백업)).

**사람이 알 필요 없는 비밀번호는 자동 생성.** 클러스터 안에서만 쓰는 DB 비밀번호는 Vault 에 넣지 않고 ESO 의 Password generator 로 만든다. `refreshInterval: "0"` 이라 처음 한 번만 만들어진다. ExternalSecret 을 지우고 다시 만들면 새 비밀번호가 생기고, CloudNativePG 가 Secret 라벨 `cnpg.io/reload: "true"` 를 보고 DB 계정 비밀번호를 따라 바꾼다.

**운영하며 익힌 것.**
- Vault 파드에는 `openssl` 이 없어서 무작위 값은 `head -c 32 /dev/urandom | od -An -tx1 | tr -d ' \n'` 로 만든다.
- Vault 에 값을 넣은 뒤 바로 반영하려면 ExternalSecret 에 `force-sync=<시각>` 어노테이션을 단다. 기본 갱신 주기를 기다리지 않아도 된다.
- Vault 는 재시작하면 봉인(sealed) 상태로 뜬다. 12-03 전까지는 사람이 직접 unseal 해야 했다. 아래 참고.

**재부팅 뒤 unseal 을 자동으로 (12-03).** 노드를 재부팅하면 Vault 가 잠긴 채로 뜨고, 사람이 풀 때까지 ESO 갱신과 새 ExternalSecret 이 전부 실패했다. 알림도 없어서 잠긴 줄 모르고 지나갈 수 있었다. 두 가지를 더했다.

```mermaid
stateDiagram-v2
  state "Sealed (잠김)" as Sealed
  state "Unsealed (열림)" as Unsealed
  state "VaultSealedOrDown 알림" as Alert
  state "ESO 가 값을 다시 읽음" as Refresh
  [*] --> Sealed: 노드 재부팅, Vault 재시작
  Sealed --> Unsealed: vault-unsealer 가 키 파일로 unseal
  Sealed --> Alert: 5분 넘게 준비 안 됨
  Alert --> Unsealed: 사람이 확인 후 unseal
  Unsealed --> Refresh
  Refresh --> [*]
```

- `vault-unsealer` 파드가 Vault 상태를 계속 확인하다가 sealed 면 unseal 키를 넣는다. 키는 Secret `security/vault-unseal-keys` 에 있고, 이 Secret 은 Git 에 두지 않고 사람이 직접 만든다. 파드는 ServiceAccount 토큰도 RBAC 도 없이 키 파일만 마운트해 읽고, 키와 응답은 로그에 남기지 않는다.
- Vault 가 5분 넘게 준비되지 않으면 `VaultSealedOrDown`, 파드가 10분째 없으면 `VaultAbsent` 알림이 Slack 으로 간다.

알고 쓰는 위험이 있다. unseal 키가 클러스터 Secret 에 있다는 것은 잠긴 데이터 옆에 열쇠를 두는 셈이라, 노드 디스크나 etcd 를 통째로 가져간 사람은 Vault 를 열 수 있다. 클라우드 KMS 로 바꾸면 이 위험이 없어진다. 지금은 Secret 을 Git 밖에 두고, 읽는 주체를 이 파드 하나로 줄이는 데까지 했다.

## 결과

2026-11-25 에 격리를 확인했다. `aiops` 네임스페이스에서 플랫폼용 `vault-backend` 를 쓰는 ExternalSecret 을 만들면 다음 오류로 거부된다.

```
using cluster store "vault-backend" is not allowed from namespace "aiops"
```

## 기술 선택

- **ClusterSecretStore 하나를 모두가 쓰는 대신 테넌트별 SecretStore.** 하나로 두면 설정은 간단하지만, 어떤 네임스페이스든 Vault 전체를 읽을 수 있다. 테넌트마다 Store 와 Vault 역할을 따로 두면 테넌트가 늘 때 설정이 조금 늘지만, 읽기 범위가 Vault 정책으로 강제된다.
- **수동 unseal 대신 클러스터 안 자동 unseal.** 열쇠를 클러스터 안에 두는 위험을 알고 골랐다. 재부팅할 때마다 사람이 풀 때까지 비밀 값 갱신이 멈추는 것을 없애는 쪽을 택했다.
- **사람이 쓰는 값은 Vault, 기계끼리만 쓰는 값은 Password generator.** DB 내부 비밀번호까지 Vault 에 손으로 넣을 필요는 없어서 나눴다.
