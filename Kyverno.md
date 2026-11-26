# Kyverno

> 파드가 만들어지는 순간에 정책을 확인하는 admission 컨트롤러. 범위를 좁혀, 테넌트에 뜨는 자체 이미지가 CI 가 서명한 것인지와 이미지가 digest 로 고정됐는지만 본다. 지금은 기록 모드다 (서명 확인 37개 파드 전부 통과).
> 11-27 · Kyverno 1.20 (차트 3.10.0, Argo CD) · `apps/operators/kyverno.yaml`, `apps/operators/kyverno-policies.yaml`, `components/operators/kyverno-policies/`

## 풀려는 문제

kube-chatops 이미지는 GitHub Actions 가 빌드하고 cosign 으로 서명한다. 그런데 서명을 확인하는 곳이 CI 안뿐이었다. CI 를 거치지 않고 레지스트리에 올라온 이미지나, 매니페스트의 이미지 주소를 직접 고친 배포는 클러스터가 그대로 받았다. 실행 중 침해는 [Tetragon](Tetragon) 이 보지만, "무엇이 배포되는가" 를 클러스터에서 확인하는 층이 없었다.

## 동작 방식

- **설치**: admission 컨트롤러와 reports 컨트롤러만 띄운다. 변형·생성·정리 규칙은 쓰지 않으므로 background, cleanup 컨트롤러는 껐다.
- **서명 확인** (`ImageValidatingPolicy verify-kube-chatops-images`)
  - 대상: `aiops`, `mcp`, `mlops`, `demo` 의 파드 중 `ghcr.io/uheejoon/kube-chatops/*` 이미지
  - 조건: 서명자가 `kube-chatops` 저장소의 `build.yml`(main 브랜치), 발급자가 GitHub Actions OIDC 인 cosign keyless 서명. Rekor 투명성 로그로 확인한다.
- **digest 고정 검사** (`ValidatingPolicy require-image-digest`): 같은 네임스페이스의 파드 이미지가 `@sha256:` 으로 고정됐는지.
- **결과 보기**: `kubectl get policyreport -A`. 이미 떠 있는 파드도 주기적으로 검사해 보고서에 넣는다.
- **배포를 멈추지 않게 한 장치**
  - `kube-system`, `cicd` 는 웹훅 대상에서 뺐다. CNI 와 Argo CD 는 Kyverno 상태와 무관하다.
  - 두 정책 모두 `failurePolicy: Ignore`, `validationActions: [Audit]`. Kyverno 가 죽거나 sigstore 에 닿지 못해도 파드는 뜬다.

## 결과

| 항목 | 결과 |
|---|---|
| 서명 확인 | 테넌트 4개 네임스페이스 37개 파드 전부 pass |
| 검증이 실제로 도는지 | 서명자를 다른 워크플로로 바꾼 임시 정책 → `no matching signatures` 로 fail. 확인 후 삭제 |
| digest 미고정 | 5건, 전부 외부 이미지 (CNPG postgres, kserve storage-initializer, Argo 워크플로 파드). 자체 이미지는 0건 |
| 자원 | admission 58Mi, reports 91Mi |

## 겪은 문제

**익숙한 `ClusterPolicy` 는 폐기 예정이었다.** 1.20 의 CRD 에 "removed in a future release" 경고가 붙어 있었다. 새 형식(`policies.kyverno.io/v1` 의 `ImageValidatingPolicy`, `ValidatingPolicy`, CEL 식)으로 썼다. 문서보다 설치될 차트의 CRD 스키마를 먼저 렌더링해 필드를 확인했다.

**Argo CD 앱이 10분쯤 Degraded 였다.** CRD 20여 개가 크고 하나씩 적용되며 건강 상태를 기다렸다. 그사이 컨트롤러와 정책은 이미 동작했다. `ServerSideApply=true` 가 없으면 CRD 가 주석 크기 한도에 걸린다.

**네트워크 정책 세 곳을 열어야 했다.** API 서버 → 웹훅(9443), Prometheus → 지표(8000), 그리고 서명 확인을 위한 바깥 443(레지스트리, sigstore). API 서버와 노드는 Cilium 예약 신원이라 `fromEntities` 로 허용한다.

## 기술 선택

- **Kyverno vs ValidatingAdmissionPolicy**: 단순 검증은 쿠버네티스 기본 기능으로 충분하다. 이미지 서명 확인은 레지스트리와 sigstore 를 조회해야 해서 기본 기능으로는 안 된다. 서명 확인 하나 때문에 도입했고, 그래서 범위를 그만큼만 잡았다.
- **기록 모드로 시작**: 차단 모드에서 정책이 틀리면 테넌트 배포 전체가 멈춘다. 위반 0 이 며칠 이어지는 것을 본 뒤 서명 정책만 `Deny` + `Fail` 로 바꾼다. digest 검사는 외부 이미지 때문에 기록으로 둔다.

## 다음

- 서명 확인 정책을 차단 모드로.
- 정책 위반 수(`kyverno_policy_results`) 알림.
