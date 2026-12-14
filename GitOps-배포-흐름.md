# GitOps 배포 흐름

> 클러스터에 무엇이 떠 있어야 하는지는 Git 이 정하고, Argo CD 가 클러스터를 그 상태로 맞춘다. 변경은 PR 로 `main` 에 들어가고, 검사를 통과한 커밋만 `release` 로 승격된다.
> Argo CD v3.4.3 (ns `cicd`) · `bootstrap/root-app.yaml`, `apps/`, `.github/workflows/ci.yml`

## 풀려는 문제

`kubectl apply` 로 손으로 배포하면, 지금 클러스터가 왜 이 상태인지 아무도 모르게 된다. 누가 바꿨는지, 이전 상태가 뭐였는지 남지 않는다.
그래서 두 가지를 원칙으로 잡았다.

1. **Git 이 유일한 기준.** 클러스터에서 손으로 바꾼 것은 Argo CD 가 Git 내용으로 되돌린다.
2. **검사 안 된 커밋은 클러스터에 닿지 않는다.** 비밀 값이 섞였거나 YAML 이 깨진 커밋이 바로 반영되면 안 된다.

## 동작 방식

```mermaid
flowchart LR
  D([사람]) -->|브랜치 push| B[작업 브랜치<br/>fix/** 포함]
  B -->|PR 머지| M[main]
  B --> CI1[gitleaks · YAML 검사<br/>승격 없음]
  M --> G[gitleaks]
  G --> Y[YAML 검사]
  Y --> P["promote<br/>environment promote 의 deploy key"]
  P -->|fast-forward| R[release]
  R --> A[Argo CD<br/>자동 동기화]
  A --> K[(클러스터)]
  D -.-x|Ruleset 으로 금지| R
```

1. 변경은 브랜치에서 만들어 PR 로 `main` 에 머지한다. 브랜치에서도 같은 검사가 돈다.
2. `main` 에 들어오면 GitHub Actions 가 **gitleaks**(커밋에 비밀 값이 들어갔는지 찾는 도구)와 YAML 파싱 검사를 돌린다.
3. 둘 다 통과하면 `promote` 작업이 `main` 을 `release` 로 fast-forward 한다. 강제 push 가 아니라서, `release` 가 `main` 의 조상이 아니면 실패한다. 의도한 동작이다.
4. Argo CD 는 `release` 만 읽고 클러스터를 맞춘다.

테넌트 저장소(kube-chatops-deploy)도 같은 모양이다. 거기서는 YAML 검사 대신 폴더 규칙 검사와 cosign 이미지 서명 검증이 들어간다. kubescope 저장소만 예외로, 아직 `release` 브랜치가 없어 Argo CD 가 차트는 `main` 에서 바로 읽는다. 이 클러스터의 값은 이 저장소의 `release` 에서 읽으므로 값 변경은 위 검사를 거친다.

Argo CD 가 읽는 구조는 **app-of-apps** 다. `root` 라는 Application 하나가 `apps/` 아래 파일을 읽어 나머지 Application 을 만든다.

```mermaid
flowchart TB
  ROOT[root App<br/>bootstrap/root-app.yaml] --> AP[apps/platform]
  ROOT --> AO[apps/operators]
  ROOT --> AS[apps/secrets]
  ROOT --> AD[apps/data]
  ROOT --> AOB[apps/observability]
  ROOT --> AN[apps/networking]
  AP --> TA[tenant-apps<br/>ApplicationSet]
  TA --> T1[sapari App 들]
  TA --> T2[kube-chatops App 들]
  TA --> T3[kubescope App]
```

## 한 일

**브랜치 규칙 세 개.** GitHub Ruleset 으로 두 브랜치를 지킨다.

| Ruleset | 대상 | 규칙 | 예외 |
|---|---|---|---|
| `release-protect` | `release` | 직접 push, 삭제, force-push 금지 | 쓰기 권한이 있는 deploy key 하나 |
| `main-protect` | `main` | 삭제, force-push 금지 | 없음 |
| `main-pr` (12-13) | 기본 브랜치 `main` | PR 로만 머지 (필수 승인 0) | 저장소 관리자 |

CI 는 deploy key(`PROMOTE_DEPLOY_KEY`)로 `release` 에 push 한다. 기본 `GITHUB_TOKEN` 으로는 보호 규칙을 우회할 수 없어서 deploy key 를 따로 만들었다.

**PR 필수와 배포 키 격리 (12-13).** kube-chatops 의 수정안 루프가 이 저장소에 `fix/` 브랜치와 PR 을 올리게 되면서 두 가지를 바꿨다. 첫째, `main-pr` 규칙으로 `main` 에는 PR 머지로만 들어가게 했다. 자동화는 `main` 에 바로 쓸 수 없고, 관리자의 직접 push 만 우회로 남는다. 둘째, 배포 키를 저장소 비밀에서 GitHub environment `promote` 의 비밀로 옮겼다. 이 environment 는 `main` 브랜치에서만 쓸 수 있다. 저장소 비밀은 어느 브랜치의 워크플로에서도 꺼낼 수 있어서, `fix/` 브랜치의 워크플로를 고치면 배포 키를 읽을 수 있었다. CI 는 `fix/**` 브랜치에서도 검사를 돌리지만 승격은 하지 않는다. 수정안 루프의 다른 권한은 [자동화 계정 권한](자동화-계정-권한) 참고.

**Argo CD 자신은 GitOps 밖에.** `bootstrap/` 에는 Argo CD 설정 값과 Cilium 설정 값이 있다. 이 둘은 Argo CD 가 관리하지 않고 `helm upgrade` 로 직접 설치한다. Argo CD 가 자기 자신이나 네트워크를 잘못 바꾸면 복구할 길이 없어지기 때문이다. 그래서 Argo CD 로컬 계정(`kube-chatops-fix`, 12-13)처럼 `bootstrap/argocd-values.yaml` 을 바꾼 커밋은 머지만으로 반영되지 않고 `helm upgrade` 를 따로 해야 한다.

**AppProject 로 분류.** AppProject 는 Argo CD 에서 "이 App 들은 어느 저장소를 읽고 어느 네임스페이스에 배포할 수 있다" 를 정하는 묶음이다. `platform`, `operators`, `secrets`, `data`, `observability`, `networking` 과 테넌트용 `sapari`, `kube-chatops`, `kubescope` 로 나눴다. 각 Project 의 소스 저장소에는 실제로 쓰는 저장소만 넣었다. 그래서 새 Helm 저장소를 쓰려면 먼저 Project 에 추가해야 한다.

**모든 App 에 같은 동기화 규칙.**

| 설정 | 하는 일 |
|---|---|
| `prune`, `selfHeal` | Git 에서 지운 리소스는 클러스터에서도 지우고, 손으로 바꾼 것은 되돌린다 |
| `ServerSideApply` | 큰 CRD(KServe, Prometheus)가 client-side apply 의 주석 크기 제한에 걸리지 않게 |
| `ServerSideDiff` | API 서버가 채워 넣는 기본값을 차이로 보지 않게 |
| `allowEmpty` | App 의 리소스를 모두 빼서 서비스를 내릴 수 있게 |
| `SkipDryRunOnMissingResource` | 아직 설치되지 않은 CRD 의 리소스 때문에 첫 동기화가 막히지 않게 |

**OCI Helm 저장소 등록.** KServe 차트는 `ghcr.io/kserve/charts` 라는 OCI 저장소에 있다. 일반 Helm 저장소와 달리 Argo CD 에 저장소 Secret 을 `type: helm`, `enableOCI: "true"` 로 등록해야 했다. App 의 `repoURL` 에는 `oci://` 를 빼고 쓴다.

## 결과

- 2026-12-12 기준 Argo CD 가 관리하는 App 68개가 모두 `Synced`, `Healthy` (11-26 에는 49개였다).
- 클러스터 변경은 모두 `homelab` 저장소 커밋으로 남는다. 예를 들어 Argo CD 컨트롤러 메모리를 늘린 일, 네트워크 정책을 연 일이 각각 커밋 하나다. 12-06 첫 PR(학습한 Tetragon 정책) 뒤로 12-14 까지 PR 15개가 머지됐고, `main-pr` 규칙이 생긴 12-13 뒤로는 모든 변경이 PR 로 들어왔다.

## 겪은 문제

**설정이 맞는데 App 이 계속 OutOfSync.** HTTPRoute, ExternalSecret 같은 리소스는 API 서버가 `weight`, `matches` 같은 기본값을 채워 넣는다. Git 에는 그 값이 없으니 Argo CD 가 계속 차이로 봤고, selfHeal 이 같은 리비전을 끝없이 다시 동기화했다. 비교를 API 서버에 맡기는 `ServerSideDiff=true` 를 켜서 해결했다.

**root 동기화가 1시간 넘게 끝나지 않음.** Argo CD 컨트롤러가 메모리 한도 2Gi 에서 반복해서 OOMKilled 되고 있었다. 컨트롤러는 클러스터의 모든 리소스를 메모리에 캐시하는데, KServe·Argo Workflows·cert-manager 를 설치하면서 CRD 가 늘어 캐시가 커진 것이다. 한도를 4Gi 로 올린 뒤 root 동기화가 36초 만에 끝났다. 자세한 내용은 [운영 기록](운영-기록).

**`error acquiring repo lock`.** 변경을 빨리 반영하려고 `refresh=hard` 를 짧은 간격으로 여러 번 걸었더니, 저장소 서버가 git fetch 를 겹쳐 돌리다 잠금 오류를 냈다. 평소에는 `refresh=normal` 만 쓴다.

**저장소 이전 뒤 `not our ref`.** GitLab 에서 GitHub 로 저장소를 옮긴 뒤, 그 이후 바뀐 게 없는 App 은 마지막 동기화 기록이 여전히 GitLab 을 가리켰다. 해당 App 을 한 번씩 동기화해 해결했다.

## 기술 선택

- **`main` 하나 대신 `main` → `release` 승격.** 검사를 Argo CD 앞에 두기 위해서다. Argo CD 가 `main` 을 바로 읽으면 검사가 끝나기 전에 반영된다.
- **App 을 하나씩 등록하는 대신 app-of-apps.** `apps/` 에 파일을 추가하는 것만으로 새 App 이 생기고, 그 추가도 리뷰 가능한 커밋이 된다.
