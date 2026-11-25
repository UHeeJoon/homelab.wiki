# GitOps 배포 흐름

## 무엇을

- Argo CD v3.4.3 (ns `cicd`)가 이 저장소의 **`release` 브랜치**를 읽어 클러스터를 맞춘다.
- `bootstrap/root-app.yaml`의 `root` App이 `apps/**`를 읽어 Application을 만든다 (평평한 app-of-apps).
- `bootstrap/`은 Argo CD가 관리하지 않는다 (Argo CD 자신, Cilium 값). 클러스터를 새로 만들 때 직접 설치한다.

## 어떻게

```mermaid
flowchart LR
  D([사람]) -->|push| M[main]
  M --> G[gitleaks]
  G --> Y[YAML 검사]
  Y --> P[promote<br/>deploy key]
  P -->|fast-forward| R[release]
  R --> A[Argo CD<br/>자동 동기화]
  A --> K[(클러스터)]
  D -.-x|Ruleset 으로 금지| R
```

테넌트 저장소(kube-chatops-deploy)도 같은 모양이다. 거기서는 YAML 검사 대신 폴더 규칙 검사와 cosign 서명 검증이 들어간다.

| 장치 | 설정 | 이유 |
|---|---|---|
| `release` 브랜치 | CI만 갱신 | 검사를 통과한 커밋만 클러스터에 반영 |
| promote | 쓰기 권한 deploy key (secret `PROMOTE_DEPLOY_KEY`) | 기본 `GITHUB_TOKEN`으로 push 하면 보호 규칙을 우회할 수 없음 |
| Ruleset `release-protect` | 직접 push, 삭제, force-push 금지. Deploy key만 예외 | 사람이 release 를 직접 바꾸지 못하게 |
| Ruleset `main-protect` | 삭제, force-push 금지 | 기록 보존 |

## AppProject (분류별)

| Project | 범위 |
|---|---|
| `platform` | ns, rbac, netpol, StorageClass, keycloak, tenant-apps |
| `operators` | longhorn, vault, eso, cnpg, strimzi, eck, minio-operator, cert-manager, kserve, argo-workflows |
| `secrets` | ClusterSecretStore, ExternalSecret |
| `data`, `observability`, `networking` | 이름 그대로 |
| `sapari`, `kube-chatops` | 테넌트. [테넌트 구조](테넌트-구조) 참고 |

각 Project의 `sourceRepos`에는 **실제로 쓰는 저장소만** 넣는다. 새 Helm 저장소를 쓰려면 먼저 여기에 추가해야 한다.

## App 공통 설정과 이유

| 설정 | 이유 |
|---|---|
| `automated: { prune: true, selfHeal: true }` | Git이 유일한 기준. 손으로 바꾼 것은 되돌린다 |
| `ServerSideApply=true` | 큰 CRD(KServe, Prometheus)는 client-side apply 주석 크기 제한에 걸림. 여러 관리자(필드 매니저)와 공존 |
| `compare-options: ServerSideDiff=true` | API 서버가 채우는 기본값(HTTPRoute `weight`/`matches`, ExternalSecret 전략 필드)을 차이로 보지 않게. 없으면 계속 OutOfSync → selfHeal 이 같은 리비전을 반복 동기화 |
| `allowEmpty: true` | App 의 리소스를 모두 빼서 내릴 때 필요 (자동 동기화는 기본적으로 빈 App 을 거부). Kafka, ES 를 내릴 때 사용 |
| `SkipDryRunOnMissingResource=true` | 아직 없는 CRD 의 리소스(KServe 의 cert-manager Certificate)를 dry-run 에서 실패시키지 않음 |

## 외부 Helm 저장소 등록

- 일반 Helm 저장소는 App 에 URL만 쓰면 된다.
- **OCI Helm 저장소**(예: `ghcr.io/kserve/charts`)는 저장소 Secret 에 `type: helm`, `enableOCI: "true"`를 넣어 등록해야 한다 (`components/secrets/cicd/repo-oci-kserve.yaml`). App 의 `repoURL`은 `oci://` 없이 `ghcr.io/kserve/charts`.

## 운영 팁

- **동기화가 끝나지 않으면 먼저 `argocd-application-controller` 재시작 횟수와 `lastState`(OOMKilled)를 본다.** 컨트롤러는 클러스터의 모든 리소스를 캐시하므로 CRD/리소스가 늘면 메모리가 는다 (현재 limit 4Gi, 평소 약 2Gi). Argo CD 자체는 `bootstrap/argocd-values.yaml`로 `helm upgrade` 한다 (GitOps 대상 아님).

- 새 커밋을 빨리 반영하려면 `argocd.argoproj.io/refresh=normal` 주석. **`hard`는 남용 금지**: 레포 서버가 git fetch 를 반복하다 repo lock 오류를 낸 적이 있다.
- 저장소를 옮긴 뒤에는 모든 App 의 마지막 동기화 소스가 새 저장소인지 확인한다 ([운영 기록](운영-기록) `not our ref`).
- root 동기화는 App 40여 개를 하나씩 apply 해서 수 분~십수 분 걸릴 수 있다 (WiFi 위 API 서버 지연).
