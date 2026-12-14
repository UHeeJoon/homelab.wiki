# Keycloak

> 여러 앱이 함께 쓸 로그인 서버(OIDC IdP). 12-01 에 Bitnami 차트의 26.3.3 에서 공식 이미지 26.8.2 로 옮기면서 본체는 Git 매니페스트로, DB 는 차트로 나눴다. 로그인 실패가 몰리면 알림이 온다.
> 11-27 로그인 지표·알림, 12-01 26.8.2 · Keycloak 26.8.2 (공식 이미지, ns `keycloak`, `auth.ascode.click`) · DB bitnami postgresql 차트 16.7.26 · `apps/platform/keycloak.yaml`, `components/platform/keycloak/`

## 풀려는 문제

앱마다 계정과 비밀번호를 따로 두면 사람이 늘 때마다 같은 일을 여러 번 한다. 로그인 서버를 하나 두고 앱은 OIDC 로 붙게 하려 했다.
이 Keycloak 은 한 앱 전용이 아니라 **여러 앱이 같이 쓴다**. 그래서 한 앱이 다른 앱의 사용자를 바꿀 수 없어야 한다.

설치는 Bitnami Keycloak 차트(25.2.0, 앱 26.3.3)로 했었다. 2025-08 Bitnami 카탈로그 변경으로 버전 태그가 붙은 이미지는 `bitnamilegacy` 로 옮겨졌고, 새 버전은 그곳에 올라오지 않는다.

## 동작 방식

```mermaid
flowchart LR
  B([브라우저]) -->|"https auth.ascode.click"| CF[Cloudflare Tunnel]
  CF --> GW[public-gateway]
  GW --> KC["Keycloak 26.8.2<br/>Deployment 1개, Recreate"]
  KC -->|JDBC| DB[("keycloak-postgresql<br/>longhorn-prod 8Gi")]
  V[(Vault)] -->|ESO| S[Secret keycloak-postgresql]
  S -.-> KC
  S -.-> DB
  KC -->|":9000 /metrics"| P[Prometheus]
  P -->|"KeycloakLoginFailuresHigh"| A[플랫폼 알림 · Slack]
```

Argo CD App `keycloak` 하나가 소스 셋을 읽는다.

| 소스 | 내용 |
|---|---|
| bitnami `postgresql` 차트 16.7.26 | DB. 릴리스 이름 `keycloak` 을 유지해 예전 StatefulSet 과 PVC 를 그대로 이어받는다 |
| 이 저장소 `postgresql-values.yaml` | DB 값. 비밀번호는 Vault → ESO Secret |
| 이 저장소 `manifests/` | Keycloak Deployment, Service, ServiceMonitor, 알림 규칙 |

- HTTPS 는 Cloudflare 와 Gateway 에서 끝난다. Keycloak 은 HTTP 로 받고 `X-Forwarded-*` 헤더로 원래 주소를 안다. 외부 주소 `https://auth.ascode.click` 이 토큰의 issuer 다.
- 캐시를 파드 안(`KC_CACHE=local`)에 두므로 파드는 1개다. 마이너 업그레이드 때 두 버전이 같은 DB 에 동시에 붙지 않도록 `Recreate` 로 바꿔 띄운다.
- 파드는 root 로 돌지 않고, 모든 capability 를 버리고, ServiceAccount 토큰도 마운트하지 않는다.

## 한 일

**로그인 실패 알림 (11-27).** 무차별 대입을 잡으려고 Keycloak 의 사용자 이벤트 지표(`keycloak_user_events_total`, realm 라벨만)를 켰다. 한 realm 에서 5분에 로그인 실패가 20건을 넘으면 `KeycloakLoginFailuresHigh` 가 울린다. 처음 생긴 시계열은 `increase()` 가 0 으로 보므로 새로 나타난 값도 따로 센다. 지표를 켰는데도 수집이 계속 시간 초과였는데, `monitoring` 의 송신 정책에 9000 포트가 없어서였다. 열고 나서 수집됐다.

**공식 이미지 26.8.2 로 (12-01).** 순서는 이랬다.

```mermaid
flowchart LR
  A["Keycloak 0개로<br/>멈춤"] --> B["pg_dump<br/>PVC keycloak-db-backup"]
  B --> C["임시 DB 에 복원<br/>26.8.2 로 먼저 시험"]
  C --> D["운영 전환<br/>본체는 manifests/<br/>DB 차트는 그대로"]
  D --> E["개수 비교<br/>realm · 사용자 · 클라이언트"]
  E --> F["예전 values 삭제"]
```

- 업그레이드 전에 Keycloak 을 0개로 줄이고 DB 를 덤프해 PVC `keycloak-db-backup` 에 뒀다.
- 그 백업을 임시 DB 에 복원해 26.8.2 가 DB 를 올리는 것을 먼저 시험했다.
- 운영에서는 DB 를 건드리지 않고 본체만 바꿨다. DB 차트의 릴리스 이름이 같아 StatefulSet 과 PVC 가 그대로 이어졌다. 첫 기동 때 DB 스키마를 올리느라 오래 걸릴 수 있어 startupProbe 를 최대 10분으로 잡았다.
- 이미지는 Java 21.0.13.1 이 든 `26.8.2-3` 을 digest 로 고정했다. 예전 Java 의 CVE(CVE-2026-114938)는 두 노드 CPU 에 조건 명령어(AVX-512 VBMI)가 없어 해당하지 않았지만, 고친 Java 로 바꿨다.
- 관리자 비밀번호는 더 이상 파드에 넣지 않는다. 관리자 계정이 이미 DB 에 있다.

**다른 앱의 사용자를 건드리지 못하게 (설계).** KubeScope 가 자기 사용자를 Keycloak 에 만들 계획이 있다. 공용 realm 에서 `manage-users` 전체 권한을 주면 다른 앱의 사용자까지 중지하거나 바꿀 수 있다. 26.8.2 임시 서버에서 그룹 하나에만 권한을 준 서비스 계정(FGAP v2)을 시험했다.

| 동작 | 그룹 하나에만 권한 | `manage-users` 전체 |
|---|---|---|
| 다른 앱 사용자 조회·중지 | 거절 (403) | 된다 |
| SCIM 으로 사용자 만들기 | 거절 (403) | 된다 |
| Admin API 로 그 그룹에 사용자 만들기 | 된다 | 된다 |
| Admin API 로 다른 그룹에 사용자 만들기 | 거절 (403) | 된다 |

그래서 SCIM 대신 권한을 좁힌 Admin API 를 쓰기로 했다. 연결은 아직 하지 않았다. 설계는 langGraph `docs/kubescope-access-design.md`.

## 결과

- 업그레이드 뒤 realm 2, 사용자 5, 클라이언트 15, credential 5 로 백업과 개수가 같았다. DB 파드는 재시작하지 않았다.
- `master`, `sapari` realm 의 공개 주소와 관리 화면이 200, 지표 수집과 알림 규칙이 그대로 동작했다.
- 규칙에 `title`·`impact`·`action` 을 채워 [플랫폼 알림](플랫폼-알림) 틀로 나온다.

## 겪은 문제와 남은 것

- **실제 계정 로그인은 확인하지 않았다.** 업그레이드 확인은 주소, 관리 화면, 개수까지다.
- **자동 백업이 없다.** 백업은 업그레이드 때 받은 덤프 하나(PVC `keycloak-db-backup`)뿐이다. 계정 해시와 서명 키가 들어 있어 클러스터 밖으로 꺼내지 않는다. DB 를 CNPG 로 옮기면 [MinIO와 백업](MinIO와-백업) 의 정기 백업에 들어갈 수 있다.
- **되돌리기가 간단하지 않다.** 26.8 로 올린 DB 는 26.3 에서 쓸 수 없다. 되돌리려면 Keycloak 을 멈추고 덤프를 빈 DB 에 복원해야 하고, 그 사이의 변경은 사라진다.
- **DB 이미지가 `bitnamilegacy` 다.** 차트의 "공식 이미지만" 검사를 꺼 두고 쓴다.
- `sapari` realm(사용자 3, 클라이언트 2)이 남아 있다. 쓰지 않는 것으로 보이지만 지우지 않는다.

## 기술 선택

- **Bitnami 차트 대신 공식 이미지 + 매니페스트.** 이미지 공급이 끊긴 차트에 묶이지 않고, 쓰는 설정이 환경 변수 몇 줄로 보인다. DB 는 데이터를 이어받으려고 같은 차트를 남겼다.
- **SCIM 대신 그룹으로 좁힌 Admin API.** 시험한 구성에서 SCIM 으로 사용자를 만들려면 realm 전체 권한이 필요했다. 공용 realm 에서는 받아들일 수 없다.
- **파드 1개와 Recreate.** 사용자 수가 적어 고가용성보다 업그레이드 때 두 버전이 섞이지 않는 쪽을 골랐다. 바꿀 때 잠깐 로그인이 멈춘다.
