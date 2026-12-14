# KubeScope

> 클러스터의 리소스 변화와 Event 를 모아 시간순으로 보여 주는 탐색기. 앱 코드는 kube-scope 저장소에 있고, 이 저장소는 그 앱이 클러스터에서 쓸 권한과 그 권한의 한계를 정한다. 화면에서 한 조회와 변경은 KubeScope 의 계정이 아니라 로그인한 사람의 쿠버네티스 신원으로 API 서버에 간다.
> 11-30 테넌트 추가, 12-02 사용자 신원 조회·변경, 12-10 차트 + values · ns `kubescope`, `scope.ascode.click` (admin-gateway) · `apps/platform/tenant-apps`, `components/platform/kubescope/values.yaml`, `components/platform/rbac/kubescope-*.yaml`

## 풀려는 문제

KubeScope 는 클러스터 전체를 읽어야 기록을 만든다. 화면에서 ConfigMap 값을 보거나 파드를 재시작하는 기능도 있다.
앱 계정 하나에 이 권한을 다 주면 두 가지가 문제다. KubeScope 가 뚫리면 그 계정의 권한이 통째로 나간다. 그리고 화면을 쓰는 사람마다 볼 수 있는 범위가 달라야 하는데, 앱 계정으로 대신 읽으면 앱의 판단만 남는다.

## 동작 방식

```mermaid
flowchart LR
  U([사용자]) -->|scope.ascode.click| BE[KubeScope backend]
  subgraph ks["kubescope ns"]
    AG[agent<br/>읽기 전용]
    BE
    LV[live<br/>impersonate 만]
    AM[access 관리기<br/>RoleBinding 만]
    PG[(PostgreSQL)]
  end
  API[kube-apiserver]
  AG -->|"get · list · watch<br/>Secret 없음"| API
  AG --> PG
  BE --> PG
  BE --> LV
  LV -->|"사용자 신원으로<br/>kubescope-users/이름"| API
  AM -->|"정해 둔 역할의<br/>RoleBinding 만"| API
  BE -->|사용량| P[Prometheus]
  BE -->|"Tetragon · Hubble<br/>런타임 판단"| L[Loki]
  AMGR[Alertmanager] -->|/hooks| BE
  CG[chat-gateway] -->|/hooks| BE
```

KubeScope 의 계정은 넷이고, 각자 한 가지만 한다.

| 계정 | 권한 | 막는 것 |
|---|---|---|
| `kubescope-agent` | 클러스터 전체 리소스 `get`·`list`·`watch`. 종류 목록용 `list` 는 `kubescope-agent rbac` 로 만든 별도 역할 | Secret 은 읽지 않는다. ConfigMap 은 이름과 소유자만 보내고 값은 버린다 |
| `kubescope-live` | `kubescope-users` 네임스페이스의 ServiceAccount 이름으로 impersonate 하는 것뿐 | 스스로는 아무것도 읽지 못한다 |
| `kubescope-access` | RoleBinding 만들기·지우기, 정해 둔 역할 17개만 `bind` | 수정·일괄 삭제·escalate·impersonate 없음. VAP `kubescope-access-manager` 가 대상과 이름을 한 번 더 확인 |
| 로그인한 사용자의 신원 | 관리기가 연결해 준 역할만 | VAP `kubescope-users-changes` 가 변경의 모양을 좁힘 |

**사용자 신원.** 로그인한 사람마다 `kubescope-users` 네임스페이스에 같은 이름의 ServiceAccount 가 있는 것처럼 다룬다. 실제 ServiceAccount, 토큰, 파드는 만들지 않는다. 실제로 만들면 토큰을 발급받아 KubeScope 를 거치지 않고 그 권한을 쓸 수 있기 때문이다. VAP `kubescope-users-no-identities` 가 이 네임스페이스에 `default` 말고는 ServiceAccount 와 파드를 만들지 못하게 막는다. 관리자도 막힌다.

## 한 일

**보는 권한부터 하나씩 (11-30~12-01).** 테넌트로 등록하면서 에이전트에는 Argo CD Application(배포 이력 재연)부터 노드·파드 사용량, 네트워크 정책, Kyverno 정책과 검사 결과, HPA, Gateway API, PDB, 오퍼레이터 리소스까지 커밋마다 하나씩 읽기 권한을 더했다. 12-01 에는 화면에 설치된 모든 종류를 보이려고 152종의 `list` 권한을 별도 역할로 만들었다. Secret 과 Role 계열은 뺐다. 새 CRD 를 설치하면 그 역할을 다시 만들어야 하고, 없으면 그 종류는 화면에 "권한 없음" 으로 나온다.

**바꾸는 권한은 정책 먼저 (12-02).** 재시작, 크기 조정, ConfigMap 값 수정, 삭제, YAML 수정, 리소스 만들기, 터미널을 하루에 하나씩 더했다. 매번 "정책 커밋 → 역할 커밋 → 관리기가 그 역할을 연결할 수 있게" 순서였다. RBAC 는 동사와 리소스까지만 나눌 수 있다. 예를 들어 재시작도 Deployment `patch` 라서, RBAC 만으로는 재시작 권한으로 이미지를 바꿀 수 있다. 그래서 `kubescope-users-changes` 가 모양을 본다.

- 재시작은 파드 템플릿의 재시작 표시 어노테이션만 바꿀 수 있다.
- ConfigMap 은 이미 있는 키 하나의 값만 바꾼다.
- 삭제는 UID 를 적은 보통 삭제만. 종료 대기를 바꾸거나 하위 리소스를 남기는 삭제는 막는다. PVC 는 지울 수 없다.
- YAML 수정은 `kubescope-edit` 동사를 가진 역할만. 이미 있던 호스트 권한은 둘 수 있지만 더할 수는 없다.
- 터미널은 `exec` 만. `attach`, `portforward`, `proxy` 는 막는다.
- 보호하는 네임스페이스에서는 최고 관리자 표시(`kubescope-user-root`)가 있는 신원만 바꾼다.

```mermaid
flowchart TB
  R[사용자가 화면에서 재시작] --> LV[live 가 사용자 신원으로 PATCH]
  LV --> RB{RBAC<br/>연결된 역할에 patch 가 있나}
  RB -->|없음| X1[403]
  RB -->|있음| VAP{"kubescope-users-changes<br/>재시작 표시만 바뀌었나<br/>보호 ns 면 최고 관리자 표시가 있나"}
  VAP -->|아니오| X2[거절]
  VAP -->|예| OK[적용]
```

**권한 관리기 (12-02).** 화면에서 사람에게 권한을 주면 관리기가 RoleBinding 을 만든다. RBAC 만으로는 관리기가 자기 자신에게 역할을 연결하거나 남의 바인딩을 지우는 것을 막지 못한다. `kubescope-access-manager` 정책이 확인하는 것은 이렇다. RoleBinding 만 다루고, 정해 둔 역할만, 대상은 KubeScope 사용자 한 명, KubeScope 가 만들었다는 표시, 역할과 사용자로 정해지는 이름. 보호하는 네임스페이스에 역할을 붙이려면 그 사람이 거기서 최고 관리자 표시를 먼저 가져야 한다. Secret 읽기 같은 조회는 admission 을 거치지 않으므로, 관리기 코드가 잘못돼도 일반 사용자에게 열리지 않게 여기서 막는다.

**다른 시스템과 잇기.** 플랫폼 쪽에서 연 길은 이렇다.

- Prometheus 9090, Loki 3100 을 backend 파드만 읽는다(`kubescope-backend-ingress`, `kubescope-backend-loki-ingress`). Loki 에서는 격리된 파드의 Tetragon 이벤트, Hubble 흐름, `runtime-judge` 판단을 읽는다.
- Alertmanager 가 모든 알림을 KubeScope 채널로도 보낸다(12-03, `continue: true` 라 Slack 은 그대로). 받는 토큰은 ESO 로 만든다.
- kube-chatops 의 chat-gateway 가 채널에 글을 넣고, kube-chatops 에이전트가 `/mcp` 로 KubeScope 를 읽는다.

**차트 + 이 저장소의 values (12-10).** 오픈소스로 공개할 kube-scope 저장소에 이 클러스터의 주소와 연동 값이 들어 있던 것을 values 로 뺐다. 클러스터 범위 리소스는 `clusterResources: false` 로 차트가 만들지 않고 이 저장소의 `components/platform/rbac` 가 적용한다. 테넌트 AppProject 는 클러스터 범위 리소스를 만들 수 없기 때문이다. 비밀값은 ESO Password 생성기로 만든다. 경과는 [테넌트 구조](테넌트-구조).

**격리 라벨을 값으로 (12-12).** kube-scope 차트의 기본 격리 라벨이 `kubescope.io/quarantine` 으로 바뀌었다. 이 클러스터에서 파드를 격리하는 것은 kube-chatops 라서, values 에 `quarantine.label: security.kube-chatops/quarantine` 을 적어 그 라벨을 계속 읽게 했다. 격리하는 쪽 권한은 [자동화 계정 권한](자동화-계정-권한).

## 결과

- KubeScope 가 가진 계정 중 Secret 값을 읽을 수 있는 것은 없다. 값은 로그인한 사람이 그 권한을 가졌을 때만 그 사람의 신원으로 읽힌다.
- 변경 정책은 kube-scope 저장소의 시험 스크립트(`deploy/kubescope-live`)로 먼저 확인한 뒤 이 저장소에 옮겼다.
- 12-10 차트 전환 때 렌더링 비교에서 리소스 52개가 같았다.

## 겪은 문제와 남은 것

- **새 CRD 는 자동으로 보이지 않는다.** 종류 목록 역할을 다시 만들어 적용해야 한다.
- **`kubescope/data-postgres-0` 볼륨이 늘 degraded 다.** 노드가 2대인데 복제본이 3개로 잡혀 있다.
- **Keycloak 로그인은 아직이다.** 지금은 KubeScope 자체 로그인이다. Keycloak 이 여러 앱의 공용이라, 사용자 만들기 권한을 그룹 하나로 좁히는 설계까지 했다([Keycloak](Keycloak)).

## 기술 선택

- **앱 계정 하나 대신 impersonate.** 쿠버네티스가 사람마다 RBAC 를 판단한다. KubeScope 가 뚫려도 live 계정은 스스로 아무것도 읽지 못한다.
- **RBAC 만 대신 RBAC + ValidatingAdmissionPolicy.** RBAC 는 "patch 할 수 있다" 까지만 말한다. 무엇을 바꾸는지는 admission 에서만 볼 수 있다. Kyverno 없이 쿠버네티스 기본 기능으로 된다.
- **정책을 역할보다 먼저.** 역할이 먼저 들어가면 정책이 없는 사이에 넓은 권한이 열린다. 커밋 순서를 정책 → 역할로 지켰다.
