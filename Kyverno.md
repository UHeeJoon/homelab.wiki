# Kyverno

> 파드가 만들어지는 순간에 정책을 확인하는 admission 컨트롤러. 범위를 좁혀, 테넌트에 뜨는 자체 이미지가 CI 가 서명한 것인지와 이미지가 digest 로 고정됐는지만 본다. 기록 모드로 시작해 위반 0 을 확인한 뒤 12-03 에 둘 다 차단 모드로 올렸다.
> 11-27 설치, 12-03 차단 모드 · Kyverno 1.20 (차트 3.10.0, Argo CD) · `apps/operators/kyverno.yaml`, `apps/operators/kyverno-policies.yaml`, `components/operators/kyverno-policies/`

## 풀려는 문제

kube-chatops 이미지는 GitHub Actions 가 빌드하고 cosign 으로 서명한다. 그런데 서명을 확인하는 곳이 CI 안뿐이었다. CI 를 거치지 않고 레지스트리에 올라온 이미지나, 매니페스트의 이미지 주소를 직접 고친 배포는 클러스터가 그대로 받았다. 실행 중 침해는 [Tetragon](Tetragon) 이 보지만, "무엇이 배포되는가" 를 클러스터에서 확인하는 층이 없었다.

## 동작 방식

```mermaid
flowchart TB
  A["파드 생성 요청<br/>Argo CD · 컨트롤러 · 오퍼레이터"] --> NS{"네임스페이스가<br/>kube-system · cicd 인가"}
  NS -->|예| SKIP[웹훅을 거치지 않음]
  NS -->|아니오| WH{Kyverno 웹훅 응답}
  WH -->|"죽음 · 시간 초과<br/>failurePolicy Ignore"| PASS1[확인 없이 생성]
  WH -->|응답| T{"aiops · mcp · mlops · demo 인가"}
  T -->|아니오| PASS2[생성]
  T -->|예| DG{"require-image-digest<br/>모든 컨테이너 이미지가 @sha256 고정<br/>사이드카 · init 포함"}
  T -->|예| SG{"verify-kube-chatops-images<br/>ghcr.io/uheejoon/kube-chatops 이미지에<br/>build.yml@main 의 cosign 서명 · Rekor"}
  DG -->|위반| X[거절]
  SG -->|위반| X
  DG -->|통과| OK["둘 다 통과하면 생성<br/>PolicyReport 에 pass"]
  SG -->|통과| OK
```

- **설치**: admission 컨트롤러와 reports 컨트롤러만 띄운다. 변형·생성·정리 규칙은 쓰지 않으므로 background, cleanup 컨트롤러는 껐다.
- **서명 확인** (`ImageValidatingPolicy verify-kube-chatops-images`)
  - 대상: `aiops`, `mcp`, `mlops`, `demo` 의 파드 중 `ghcr.io/uheejoon/kube-chatops/*` 이미지
  - 조건: 서명자가 `kube-chatops` 저장소의 `build.yml`(main 브랜치), 발급자가 GitHub Actions OIDC 인 cosign keyless 서명. Rekor 투명성 로그로 확인한다.
- **digest 고정 검사** (`ValidatingPolicy require-image-digest`): 같은 네임스페이스의 파드 이미지가 `@sha256:` 으로 고정됐는지.
- **결과 보기**: `kubectl get policyreport -A`. 이미 떠 있는 파드도 주기적으로 검사해 보고서에 넣는다.
- **배포를 멈추지 않게 한 장치**
  - `kube-system`, `cicd` 는 웹훅 대상에서 뺐다. CNI 와 Argo CD 는 Kyverno 상태와 무관하다.
  - 두 정책 모두 `failurePolicy: Ignore` 다. Kyverno 가 죽거나 웹훅이 시간 초과면 파드는 확인 없이 뜬다. 정책 엔진 장애로 배포 전체가 멈추는 것보다 낫다고 봤다.
  - 처음에는 `validationActions: [Audit]`(기록만)로 두고 보고서만 봤다. 지금은 `[Deny]` 라서 어기면 파드가 만들어지지 않는다.

## 결과

기록 모드로 본 첫 결과(11-27)는 이랬다.

| 항목 | 결과 |
|---|---|
| 서명 확인 | 테넌트 4개 네임스페이스 37개 파드 전부 pass |
| 검증이 실제로 도는지 | 서명자를 다른 워크플로로 바꾼 임시 정책 → `no matching signatures` 로 fail. 확인 후 삭제 |
| digest 미고정 | 5건, 전부 외부 이미지 (CNPG postgres, kserve storage-initializer, Argo 워크플로 파드). 자체 이미지는 0건 |
| 자원 | admission 58Mi, reports 91Mi |

**차단 모드로 올리기 (12-03).** 서명 확인은 위반 0, 통과 118 인 것을 보고 바로 `Deny` 로 바꿨다. digest 검사는 그때 위반이 7건 남아 있어서 먼저 외부 이미지를 하나씩 digest 로 고정했다. CNPG 오퍼레이터(1.30.2)와 PostgreSQL(18.7), KServe storage-initializer, Argo Workflows 실행기(argoexec)가 대상이었고, 각각 `apps/operators/` 의 차트 값에 `태그@sha256:…` 로 적었다. 위반 0 을 확인한 뒤 digest 검사도 `Deny` 로 올렸다.

이제 `aiops`, `mcp`, `mlops`, `demo` 에서는 digest 가 없는 이미지와, 서명이 없거나 다른 워크플로가 서명한 자체 이미지는 파드가 만들어지지 않는다.

## 겪은 문제

**익숙한 `ClusterPolicy` 는 폐기 예정이었다.** 1.20 의 CRD 에 "removed in a future release" 경고가 붙어 있었다. 새 형식(`policies.kyverno.io/v1` 의 `ImageValidatingPolicy`, `ValidatingPolicy`, CEL 식)으로 썼다. 문서보다 설치될 차트의 CRD 스키마를 먼저 렌더링해 필드를 확인했다.

**Argo CD 앱이 10분쯤 Degraded 였다.** CRD 20여 개가 크고 하나씩 적용되며 건강 상태를 기다렸다. 그사이 컨트롤러와 정책은 이미 동작했다. `ServerSideApply=true` 가 없으면 CRD 가 주석 크기 한도에 걸린다.

**네트워크 정책 세 곳을 열어야 했다.** API 서버 → 웹훅(9443), Prometheus → 지표(8000), 그리고 서명 확인을 위한 바깥 443(레지스트리, sigstore). API 서버와 노드는 Cilium 예약 신원이라 `fromEntities` 로 허용한다.

**오퍼레이터가 끼워 넣는 이미지를 놓쳤다 (12-03).** digest 검사를 차단으로 올린 뒤 `aiops` 의 PostgreSQL(`aiops-pg`) 파드가 거절됐다. 같은 날 백업 방식을 CNPG Barman Cloud 플러그인으로 옮겼는데, 플러그인이 DB 파드에 넣는 사이드카 이미지가 태그뿐이었다. 테넌트 매니페스트에는 보이지 않는 이미지라, 미리 digest 로 고정해 둔 목록에서 빠져 있었다. 플러그인 차트 값(`apps/operators/plugin-barman-cloud.yaml`)에서 사이드카를 digest 로 고정해 해결했다. 차단 정책이 있는 네임스페이스에서는 매니페스트의 이미지만이 아니라 오퍼레이터가 주입하는 사이드카와 init 컨테이너도 먼저 확인해야 한다.

## 기술 선택

- **Kyverno vs ValidatingAdmissionPolicy**: 단순 검증은 쿠버네티스 기본 기능으로 충분하다. 이미지 서명 확인은 레지스트리와 sigstore 를 조회해야 해서 기본 기능으로는 안 된다. 서명 확인 하나 때문에 도입했고, 그래서 범위를 그만큼만 잡았다. 테넌트 권한 상승 방지(`tenant-guard`), 자동화 계정의 변경 모양([자동화 계정 권한](자동화-계정-권한)), KubeScope 사용자 변경([KubeScope](KubeScope)) 같은 나머지 admission 검사는 모두 ValidatingAdmissionPolicy 다.
- **기록 모드로 시작**: 차단 모드에서 정책이 틀리면 테넌트 배포 전체가 멈춘다. 그래서 기록으로 며칠 보고 위반 0 을 확인한 뒤에 `Deny` 로 올렸다. 처음 계획은 서명 정책만 올리고 digest 검사는 외부 이미지 때문에 기록으로 두는 것이었는데, 외부 이미지를 전부 digest 로 고정할 수 있어서 둘 다 올렸다.
- **`failurePolicy` 는 `Ignore` 로 유지**: `Fail` 로 두면 Kyverno 가 죽었을 때 테넌트 배포가 전부 막힌다. 대신 Kyverno 가 내려가 있는 동안은 확인 없이 통과한다는 것을 알고 쓴다.

## 다음

- 정책 위반 수(`kyverno_policy_results`) 알림.
