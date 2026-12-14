# Tetragon

> 노드마다 eBPF 로 프로세스 실행, 파일 접근, 네트워크 연결을 커널에서 보는 런타임 보안 기반. 정책에 걸리면 기록하거나 그 자리에서 프로세스를 종료한다. 첫 사용처는 kube-chatops 의 웹셸 차단 (재현 공격 2건 모두 커널에서 종료, 오탐 0). 12-04 부터는 파드에 라벨만 붙이면 어느 네임스페이스에서든 런타임 보호가 걸리고, 12-06 부터는 기록에서 학습한 차단 정책 2개가 사람 승인을 거쳐 들어와 있다.
> 11-26 설치, 12-04 런타임 보호, 12-05 시그널 기록, 12-06 학습 정책 · Tetragon 1.8.0 (Helm, Argo CD) · `apps/operators/tetragon.yaml`, `apps/operators/tetragon-policies.yaml`, `components/operators/tetragon-policies/`

## 풀려는 문제

네트워크 정책은 "누가 누구와 통신하나" 만 막는다. 이미 허용된 웹 서버 안에서 공격자가 셸을 띄우는 것은 볼 수 없다. 지표와 로그는 앱이 남긴 것만 보여서, 앱이 장악되면 믿을 수 없다. 앱과 상관없이 커널에서 "어떤 프로세스가 무엇을 실행했나" 를 보는 층이 필요했다.

## 동작 방식

- **설치**: DaemonSet (노드당 1개, hostNetwork) + 오퍼레이터. 오퍼레이터가 정책 CRD(`TracingPolicy`, `TracingPolicyNamespaced`)를 만든다.
- **정책의 세 층**

  | 층 | 종류와 범위 | 누가 관리 | 하는 일 |
  |---|---|---|---|
  | 클러스터 기록 | `TracingPolicy`, 모든 파드 | 플랫폼(이 저장소) | 기록만. 다른 워크로드의 오탐을 먼저 본다 |
  | 런타임 보호 | `TracingPolicy`, 라벨이 붙은 파드만 | 플랫폼이 정책을 두고, 워크로드가 라벨로 고른다 | 라벨 값에 따라 기록 또는 차단(Sigkill) |
  | 테넌트 차단 | `TracingPolicyNamespaced`, 한 ns | 테넌트 저장소 | 자기 ns 에서 차단(Sigkill)까지 |

  테넌트는 자기 네임스페이스의 파드에만 정책을 걸 수 있다. 다른 테넌트나 플랫폼 파드에는 영향을 주지 못한다.
- **출력**
  - 이벤트 JSON → `export-stdout` 컨테이너 → Alloy → Loki (`{namespace="kube-system", container="export-stdout"}`)
  - 지표 → ServiceMonitor(15초) → Prometheus. `honorLabels` 라서 `namespace`, `pod` 는 이벤트가 난 파드 기준이다. 테넌트는 자기 ns 의 알림 규칙으로 그대로 쓸 수 있다.
- **로그 양 제한**: 기본값은 모든 ns 의 모든 실행·종료를 내보내 로그가 크게 는다. 그래서 Loki 로는 정책에 걸린 이벤트 전부와, `demo` 네임스페이스 및 런타임 보호 라벨이 붙은 파드의 실행 기록만 보낸다.

클러스터 전체 기록 정책은 다섯 개다. 처음에는 `webshell-audit` 하나였고 11-27 에 넷을 더했다.

- `webshell-audit`: 웹 서버 프로세스(java, php, apache, nginx)가 셸·다운로더를 실행.
- `dropper-audit`: 임시 경로나 메모리 파일(memfd)에 있는 프로그램 실행. memfd 실행은 runc 도 자기 복제에 써서 차단 전에 기록으로 먼저 본다.
- `privesc-audit`: `su`, `sudo`, `nsenter` 같은 권한을 바꾸는 도구 실행과 setuid/setgid 비트 설정.
- `webroot-tamper-audit`: 웹 서버·런타임 프로세스가 `/var/www`, `/etc`, `/usr` 에 쓰기.
- `memory-tamper-audit`: ptrace 로 다른 프로세스에 붙기, 다른 프로세스 메모리에 쓰기, `/proc/<pid>/mem` 열기, `/etc/ld.so.preload` 쓰기. 새 프로그램을 띄우지 않고 이미 도는 프로세스 안으로 들어가는 길이라 위 넷에는 걸리지 않는다.

같은 이름의 차단 정책(`webshell-block`, `dropper-block`, `privesc-block`, `webroot-tamper-block`)은 테넌트 저장소가 `demo` 네임스페이스에 건다.

## 라벨로 고르는 런타임 보호 (12-04)

차단 정책은 `demo` 네임스페이스에만 있었다. 다른 워크로드를 보호하려면 그 네임스페이스에 같은 정책을 복사해 넣어야 했고, 플랫폼 설정(어느 네임스페이스의 실행 기록을 내보낼지)에도 `demo` 가 이름으로 박혀 있었다. 보호 대상을 늘릴 때마다 정책과 플랫폼 설정을 둘 다 고쳐야 하는 구조다.

대상을 네임스페이스가 아니라 **파드 라벨**로 고르게 했다. 정책은 클러스터에 한 벌만 두고(`runtime-guard.yaml`, `TracingPolicy` 6개), 워크로드가 Deployment 의 파드 템플릿에 라벨을 붙여 스스로 들어온다.

| 라벨 값 | 동작 |
|---|---|
| `kube-chatops.io/runtime-guard: audit` | 기록만 한다. 새 워크로드는 여기서 시작해 며칠 본 뒤 올린다 |
| `kube-chatops.io/runtime-guard: enforce` | 아래 차단 정책이 걸리고, 기록 정책도 함께 걸린다 |

손으로 쓴 정책 여섯 개가 하는 일은 이렇다.

- `runtime-guard-recon-block` (enforce): 내려받기·정찰·원격 접속 도구(`curl`, `wget`, `nc`, `socat`, `nmap`, `ssh`, `scp`, `telnet`, `ftp` 등)를 실행하면 그 프로세스를 종료한다.
- `runtime-guard-pkg-block` (enforce): 돌고 있는 컨테이너에 패키지를 까는 실행(`apt`, `dpkg`, `apk`, `pip`, `npm`, `yum`, `dnf`)을 종료한다. 이미지는 빌드 때 정해져야 한다.
- `runtime-guard-tools-audit` (audit): 위 두 정책의 도구 실행을 기록만 한다. enforce 로 올려도 되는지 보는 자료다.
- `runtime-guard-delete-audit` (둘 다): `/etc`, `/usr`, `/app`, `/var/www`, `/opt`, `/boot` 아래의 파일·폴더 지우기를 기록한다. 이 기록에서 나온 제안으로 12-06 부터 enforce 파드의 지우기는 막힌다(아래 학습 정책).
- `runtime-guard-mount-audit` (둘 다): mount 와 커널 모듈 올리기 시도를 기록한다. 권한을 버린 파드에서는 어차피 실패하지만 시도 자체가 신호다.
- `runtime-guard-signal-audit` (둘 다, 12-05): 다른 프로세스에 종료·중지 시그널(HUP·INT·QUIT·KILL·TERM·STOP)을 보내는 `kill` 시스템 호출을 기록한다. 셸에서 친 `kill` 은 셸 내장 명령이라 새 프로그램 실행이 생기지 않는다. 그래서 그때까지는 누가 들어와 프로세스를 죽여도 7일 기록(하루 약 1,500줄)에 한 건도 남지 않았다. 앱이 스스로 워커를 정리할 때도 잡히므로 1분에 한 번만 내보내고, 이상인지는 뒤의 런타임 이상 판단이 정한다.

셸은 막지 않는다. KubeScope 의 터미널 기능이 셸을 쓰기 때문이다.

**알림.** 차단 정책에 걸리면 `RuntimeGuardBlocked` 알림(`tetragon-alerts.yaml`)이 Slack 과 KubeScope 채널로 간다. 규칙이 정책 이름을 `runtime-guard-…-block` 모양으로 고르기 때문에 네임스페이스를 가리지 않고, 나중에 더하는 차단 정책도 이름만 맞추면 처음부터 알림을 받는다. 그 프로세스만 종료하고 보고하며, 파드를 격리하지는 않는다.

**실행 기록도 라벨 기준으로.** `apps/operators/tetragon.yaml` 의 내보내기 목록에 "이 라벨이 붙은 파드의 실행 기록" 을 더했다(값은 무엇이든). 라벨을 붙이면 차단·기록과 함께 평소 실행 기록이 Loki 에 쌓이고, 이것이 사고 조사의 근거이자 아래 정책 제안 학습의 재료가 된다.

**기록에서 정책 제안으로.** `mlops` 네임스페이스의 정책 제안 학습 파드(`policy-learn`)가 Loki 의 Tetragon 기록을 읽는다. `monitoring` 은 기본 차단이라 플랫폼 쪽에 `policy-learn-loki-ingress` 를 더해 `mlops` 의 두 파드(정책 제안 학습 `policy-learn`, 런타임 이상 판단 `runtime-judge`)만 Loki(3100)에 닿게 했다. 제안은 Slack 카드로 오고, 사람이 승인하면 n8n 이 GitHub App(`kube-chatops-8dd0b9[bot]`) 이름으로 이 저장소에 PR 을 올린다. 머지는 사람이 한다.

```mermaid
flowchart LR
  L[파드 라벨<br/>runtime-guard: audit / enforce] --> T[Tetragon<br/>runtime-guard 정책]
  T -->|차단| A[RuntimeGuardBlocked<br/>Slack · KubeScope]
  T -->|실행 기록| LK[(Loki)]
  LK --> PL[mlops policy-learn<br/>정책 제안]
  PL -->|Slack 카드 승인| PR[PR: 제안마다 파일 하나]
  PR -->|리뷰·머지| T
  LK --> RJ[mlops runtime-judge<br/>세션 판단]
  RJ -->|RuntimeSession* 알림| A2[에이전트 조사 · KubeScope]
```

## 기록에서 학습한 차단 정책 (12-05~06)

손으로 쓴 차단 정책은 "알려진 나쁜 도구" 목록이다. 실제로 막아야 할 것은 워크로드마다 다르고, 평소 쓰지 않는 동작을 사람이 다 떠올릴 수는 없다. 그렇다고 기록만 쌓아 두면 아무도 보지 않는다.

정책 제안 학습이 "공격 세션에서는 했고 평소에는 0번인 동작" 을 찾아 차단 정책 초안을 만든다. 첫 두 건이 12-06 에 승인·머지됐다. 머지 뒤 두 노드 모두 켜진 정책 수가 같고 오류 0, enforce 파드는 다시 죽지 않았다.

| 제안 | 막는 것 | 근거 | PR |
|---|---|---|---|
| `f96cb2ef592f` | enforce 파드에서 `/etc`, `/usr`, `/app`, `/var/www`, `/opt`, `/boot` 와 그 아래의 파일·폴더 지우기 (지우기 실패 + 프로세스 종료) | 공격 중 19번, enforce 파드 7일 0번, 파드를 하나씩 재시작한 시작 동작도 0번 | #1 |
| `e3d669c0ab85` | enforce 파드에서 `base64` 실행 (종료) | 공격 세션에서 `/bin/sh` 가 `base64 -d` 를 실행했는데 막히지 않음. 11일 기록 13,502건 중 enforce 파드 0번 (7일 base64 실행 33건 모두 시험 공격 파드) | #2 |

정책 하나가 파일 하나다(`learned-<제안 id>.yaml`). 파일 머리에 제안 번호, 승인한 곳(Slack 또는 KubeScope), 승인 시각, 값이 적혀 있다. 처음 두 파일에는 승인한 사람의 Slack ID 도 있었는데, 12-12 에 제안을 올리는 n8n 흐름이 승인한 곳만 적게 바뀌면서 두 파일에서도 뺐다(PR #9, 주석만 바뀌어 정책 동작은 같다). 되돌리기는 그 파일을 지우는 PR 하나다. 이름은 제안 내용의 해시라 다른 제안끼리 겹치지 않고, 같은 제안을 두 번 승인해도 브랜치와 파일이 이미 있어 PR 이 두 번 생기지 않는다.

**런타임 이상 판단의 재료 (12-05).** 같은 Loki 기록을 `mlops` 의 `runtime-judge` 도 1분마다 읽는다. 라벨 붙은 파드 안의 세션을 실행·시그널·지우기 기록으로 묶어 위험도와 이유를 매기고, 규칙에 걸리지 않은 행동(예: 들어온 사람이 다른 프로세스를 `kill`)도 `RuntimeSessionAnomalous`·`RuntimeSessionCritical` 알림으로 올린다. 이 파드도 `monitoring` 정책에 이름으로 더해 Loki 에만 닿게 했다. 판단 결과는 KubeScope 의 보안 › 런타임 판단 화면에서 본다.

## 결과

- 웹셸 재현(PHP, Java) 2건 모두 셸이 실행되기 전에 종료, 웹 서버는 유지. 자세한 내용은 [kube-chatops 위키: 보안 탐지와 차단](https://github.com/UHeeJoon/kube-chatops/wiki/보안-탐지와-차단).
- 클러스터 전체 기록 정책에서 다른 워크로드 오탐 0.
- 12-12 기준 클러스터 정책 13개(클러스터 기록 5, 런타임 보호 6, 학습 차단 2)와 `demo` 의 네임스페이스 정책 5개가 걸려 있다. 런타임 보호 라벨은 `demo` 의 `demo-app`, `waf`, `load-gen` 이 enforce, `attack-lab` 세 개가 audit 다.
- 자원: 설치 직후(11-26) 노드당 메모리 약 360Mi 였고, 기록 정책을 클러스터 전체로 넓힌 11-27 에 530~605Mi 까지 올라 limit 을 768Mi 에서 1Gi 로 올렸다. 12-03 에는 OOM 재시작 동안 차단이 꺼지는 것을 막으려고 1.5Gi 로 더 올렸다. 12-12 두 노드는 511Mi, 563Mi 다. CPU 는 10m 대.

![Tetragon 메모리 사용량과 limit](images/tetragon-memory.png)

## 겪은 문제

**정책 CRD 가 없어 첫 동기화가 실패했다.** CRD 는 Helm 이 아니라 Tetragon 오퍼레이터가 기동하면서 만든다. 정책 App 이 먼저 동기화되면 `no matches for kind "TracingPolicy"` 로 실패한다. 정책 App 에 `SkipDryRunOnMissingResource` 와 재시도를 걸어 오퍼레이터를 기다리게 했다.

**AppProject 가 차트 저장소를 막았다.** `operators` 프로젝트의 `sourceRepos` 에 `https://helm.cilium.io` 를 넣었지만, 프로젝트 App 이 먼저 반영되기 전이라 `repo ... is not permitted` 가 났다. 프로젝트 App 을 새로 고쳐 해결했다. 새 차트 저장소를 쓸 때는 프로젝트 변경이 먼저 반영돼야 한다.

**다른 노드의 지표를 수집하지 못했다.** [운영 기록](운영-기록#prometheus-가-다른-노드의-tetragon-지표를-못-읽음) 참고.

**쓰기 거부(Override)가 로드되지 않았다 (11-27).** 파일 쓰기만 실패시키는 정책은 커널 함수의 반환값을 바꿔야 한다. 이 커널(el10 6.12)은 `bpf_override_return` 이 없고(`tetra probe`: `override_return: false`), BPF LSM 훅은 Tetragon 1.8 의 프로그램이 검증기 한도(명령 100만 개)를 넘어 가장 단순한 정책도 실패했다. 남은 길은 fmod_ret 인데, Tetragon 은 kprobe_multi 로 붙인 함수에는 Override 를 허용하지 않는다. `extraArgs: { disable-kprobe-multi: "true" }` 로 끄고 나서 `/etc` 쓰기가 `Operation not permitted` 로 실패했다. 함수를 하나씩 붙여서 정책 로드가 조금 느려지는 것 말고 차이는 보이지 않았다. 이 값은 ConfigMap 이 아니라 파드 인자로 들어가고, 바꾸면 DaemonSet 이 롤링 재시작한다 (그동안 수 초 정책이 빈다).

**Tetragon 이 죽어도 아무도 몰랐다 (12-03).** Tetragon 이 내려가거나 정책이 빠지면 그동안 차단과 기록이 꺼지는데 알림이 없었다. 파드가 죽는 것은 기본 규칙이 잡지만 "살아 있는데 정책이 빠진" 상태는 잡지 못한다. 그래서 지표 수집 실패, 정책 로드 실패, 노드마다 정책 수가 다름, 정책 수가 1시간 전보다 줄어듦, 메모리가 limit 의 85% 를 넘음을 알림으로 만들었다. 메모리 limit 도 1Gi 에서 1.5Gi 로 올렸다. OOM 으로 재시작하는 동안 차단이 꺼지기 때문이다.

**busybox 이미지는 실행 파일 훅에 걸리지 않았다 (12-04).** busybox 이미지의 `/usr/bin/wget` 은 busybox 로 가는 링크라, 실제 실행 파일을 보는 훅에는 `busybox` 로 보인다. `pip`, `npm` 도 스크립트라 실제 실행 파일은 python, node 다. 그래서 차단 정책은 실행 파일 훅과 함께 시스템 호출(`execve`)에 넘긴 경로도 본다.

**첫 번째 차단은 알림이 놓쳤다 (12-04).** Tetragon 은 파드의 첫 차단 때 카운터를 1 로 새로 만든다. `increase()` 는 없던 시계열이 생긴 것을 증가로 보지 않아 첫 차단이 빠졌다. "5분 전에는 없던 카운터" 를 조건에 함께 넣어 해결했다.

**`rm -rf /` 한 번에 이벤트 수천 건 (12-04).** 지우기 기록은 파일마다 이벤트가 나온다. 지우기와 mount 기록은 1분에 한 번만 내보내게 했다.

**시그널 기록 정책이 로드되지 않았다 (12-05).** 첫 배포에서 `runtime-guard-signal-audit` 가 `load_error` 였다. 인자 비교 `Equal` 은 값을 4개까지만 받는데 시그널 6개를 한 줄에 넣었다. 선택자를 둘(4개, 2개)로 나눠 해결했다.

**`/app` 을 막으면 `/apple` 도 막혔다 (12-06).** 첫 학습 정책 초안은 경로를 `Prefix /app` 으로 비교해 `/apple`, `/app-data` 의 지우기도 걸렸다. 머지 전 검토에서 찾아 "그 경로 자체(`Equal /app`) 또는 그 아래(`Prefix /app/`)" 두 선택자로 바꾸고, 초안을 만드는 n8n 틀도 같게 고쳤다.

**한 파일에 덧붙이면 PR 끼리 충돌했다 (12-06).** 처음에는 승인된 제안을 `learned-policies.yaml` 하나에 덧붙였다. 같은 날 제안이 두 개 나오자, 둘 다 승인하면 두 PR 이 같은 파일 끝을 고쳐 나중 것이 충돌한다는 것이 보였다. 첫 PR 을 머지하기 전에 제안마다 파일 하나로 바꿨다.

## 기술 선택

- **네임스페이스 대신 라벨.** 네임스페이스로 고르면 보호 대상을 늘릴 때마다 정책과 플랫폼 설정을 고쳐야 하고, 같은 네임스페이스 안에서 일부만 보호할 수 없다. 라벨이면 워크로드가 자기 매니페스트 한 줄로 들어오고 나간다. audit 에서 enforce 로 올리는 것도 라벨 값 하나를 바꾸는 커밋이다.

- **학습 정책은 제안마다 파일 하나, 머지는 사람.** 자동으로 정책을 넣으면 잘못 배운 정책 하나가 앱을 멈출 수 있다. 사람이 카드와 PR 을 보고 머지하고, 되돌리기는 파일 하나를 지우는 것으로 끝나게 했다.
- **Falco 대신 Tetragon.** 탐지와 커널 안 차단을 한 도구로 한다. CNI 인 Cilium 과 같은 팀이라 차트 저장소, 버전 주기, 운영 방식이 같다.
- **Cilium 처럼 bootstrap 이 아니라 Argo CD 로.** Cilium 은 클러스터 네트워크라 Argo CD 보다 먼저 있어야 하지만, Tetragon 은 없어도 클러스터가 돈다. 그래서 일반 오퍼레이터처럼 GitOps 로 관리한다.
