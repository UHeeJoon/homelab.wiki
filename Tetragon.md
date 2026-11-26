# Tetragon

> 노드마다 eBPF 로 프로세스 실행, 파일 접근, 네트워크 연결을 커널에서 보는 런타임 보안 기반. 정책에 걸리면 기록하거나 그 자리에서 프로세스를 종료한다. 첫 사용처는 kube-chatops 의 웹셸 차단 (재현 공격 2건 모두 커널에서 종료, 오탐 0).
> 11-26 · Tetragon 1.8.0 (Helm, Argo CD) · `apps/operators/tetragon.yaml`, `apps/operators/tetragon-policies.yaml`, `components/operators/tetragon-policies/`

## 풀려는 문제

네트워크 정책은 "누가 누구와 통신하나" 만 막는다. 이미 허용된 웹 서버 안에서 공격자가 셸을 띄우는 것은 볼 수 없다. 지표와 로그는 앱이 남긴 것만 보여서, 앱이 장악되면 믿을 수 없다. 앱과 상관없이 커널에서 "어떤 프로세스가 무엇을 실행했나" 를 보는 층이 필요했다.

## 동작 방식

- **설치**: DaemonSet (노드당 1개, hostNetwork) + 오퍼레이터. 오퍼레이터가 정책 CRD(`TracingPolicy`, `TracingPolicyNamespaced`)를 만든다.
- **정책의 두 층**

  | 종류 | 범위 | 누가 관리 | 용도 |
  |---|---|---|---|
  | `TracingPolicy` | 클러스터 전체 | 플랫폼(이 저장소) | 기록만. 오탐을 먼저 본다 |
  | `TracingPolicyNamespaced` | 한 ns | 테넌트 저장소 | 자기 ns 에서 차단(Sigkill)까지 |

  테넌트는 자기 네임스페이스의 파드에만 정책을 걸 수 있다. 다른 테넌트나 플랫폼 파드에는 영향을 주지 못한다.
- **출력**
  - 이벤트 JSON → `export-stdout` 컨테이너 → Alloy → Loki (`{namespace="kube-system", container="export-stdout"}`)
  - 지표 → ServiceMonitor(15초) → Prometheus. `honorLabels` 라서 `namespace`, `pod` 는 이벤트가 난 파드 기준이다. 테넌트는 자기 ns 의 알림 규칙으로 그대로 쓸 수 있다.
- **로그 양 제한**: Loki 로는 정책 이벤트 전부와 `demo` 의 실행 기록만 보낸다. 기본값은 모든 ns 의 모든 실행·종료를 보낸다.

## 결과

- 웹셸 재현(PHP, Java) 2건 모두 셸이 실행되기 전에 종료, 웹 서버는 유지. 자세한 내용은 [kube-chatops 위키: 보안 탐지와 차단](https://github.com/UHeeJoon/kube-chatops/wiki/보안-탐지와-차단).
- 클러스터 전체 기록 정책에서 다른 워크로드 오탐 0.
- 노드당 메모리 약 360Mi, CPU 10m 이하.

## 겪은 문제

**정책 CRD 가 없어 첫 동기화가 실패했다.** CRD 는 Helm 이 아니라 Tetragon 오퍼레이터가 기동하면서 만든다. 정책 App 이 먼저 동기화되면 `no matches for kind "TracingPolicy"` 로 실패한다. 정책 App 에 `SkipDryRunOnMissingResource` 와 재시도를 걸어 오퍼레이터를 기다리게 했다.

**AppProject 가 차트 저장소를 막았다.** `operators` 프로젝트의 `sourceRepos` 에 `https://helm.cilium.io` 를 넣었지만, 프로젝트 App 이 먼저 반영되기 전이라 `repo ... is not permitted` 가 났다. 프로젝트 App 을 새로 고쳐 해결했다. 새 차트 저장소를 쓸 때는 프로젝트 변경이 먼저 반영돼야 한다.

**다른 노드의 지표를 수집하지 못했다.** [운영 기록](운영-기록#prometheus-가-다른-노드의-tetragon-지표를-못-읽음) 참고.

## 기술 선택

- **Falco 대신 Tetragon.** 탐지와 커널 안 차단을 한 도구로 한다. CNI 인 Cilium 과 같은 팀이라 차트 저장소, 버전 주기, 운영 방식이 같다.
- **Cilium 처럼 bootstrap 이 아니라 Argo CD 로.** Cilium 은 클러스터 네트워크라 Argo CD 보다 먼저 있어야 하지만, Tetragon 은 없어도 클러스터가 돈다. 그래서 일반 오퍼레이터처럼 GitOps 로 관리한다.
