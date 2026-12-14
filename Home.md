# homelab: 집에서 운영하는 쿠버네티스 플랫폼

> 미니 PC 2대로 만든 kubeadm 쿠버네티스 클러스터. 앱을 올리면 배포, 비밀 값, 스토리지, 네트워크, 모니터링이 갖춰진 상태로 돌아가도록 플랫폼을 직접 구성했다.
> Kubernetes v1.35 · Cilium v1.19.4 · Argo CD v3.4.3 · 저장소 `homelab` (`apps/`, `components/`, `bootstrap/`)

## 이 플랫폼이 하는 일

집에 있는 PC 두 대(`kube-master`, `kube-worker`)에 kubeadm 으로 쿠버네티스를 설치하고, 그 위에 "앱 팀이 쓰는 회사 플랫폼" 에 가까운 것을 만들었다.
앱 저장소는 매니페스트만 Git 에 올리면 되고, 나머지는 플랫폼이 맡는다.

- **배포는 Git 으로만.** Argo CD 가 Git 을 읽어 클러스터를 맞춘다(GitOps). 변경은 PR 로 `main` 에 들어가고, CI 검사를 통과한 커밋만 `release` 브랜치로 승격되며, Argo CD 는 `release` 만 본다.
- **비밀 값은 Git 밖에.** 비밀번호와 API 키는 Vault 에 두고, External Secrets Operator(ESO)가 쿠버네티스 Secret 으로 옮겨 준다.
- **외부 공개는 터널로.** 공유기 포트를 열지 않고, Cloudflare Tunnel → Cilium Gateway → 서비스 경로로 `*.ascode.click` 을 연다.
- **노드 사이는 전용 선.** 두 노드를 2.5G 랜선으로 직결해 노드 간 통신과 볼륨 복제를 WiFi 에서 뺐다.
- **데이터는 Longhorn 볼륨에.** 두 노드 디스크를 묶어 복제되는 볼륨을 만든다. 로그·트레이스·DB 백업은 클러스터 안의 MinIO 에 쌓는다.
- **로그인은 공용 Keycloak.** 여러 앱이 같이 쓸 OIDC 서버를 둔다.
- **관측과 알림.** Prometheus, Grafana, Loki, Tempo, Alloy 로 메트릭·로그·트레이스와 네트워크 흐름을 모은다. 경고·장애는 한국어 한 가지 틀로 Slack 에 올라가고, 풀리면 같은 글이 "해소" 로 바뀐다.
- **오퍼레이터.** PostgreSQL(CloudNativePG), MinIO, Kafka(Strimzi), Elasticsearch(ECK), cert-manager, KServe, Argo Workflows 를 오퍼레이터로 운영한다.
- **보안은 두 시점에서.** 배포할 때는 Kyverno 가 이미지 서명과 digest 고정을 확인해 어기면 거절하고, 실행 중에는 Tetragon 이 커널에서 프로세스 실행을 보고 기록하거나 종료한다. 런타임 보호는 파드에 라벨을 붙인 워크로드에만 걸린다.
- **자동화 계정은 API 서버가 한 번 더 본다.** AI 조치, 재학습, 수정안 루프, KubeScope 의 계정은 RBAC 에 더해 ValidatingAdmissionPolicy 로 바꿀 수 있는 모양까지 좁혔다.

## 구조

```mermaid
flowchart TB
  U([사용자 브라우저]) -->|https *.ascode.click| CF[Cloudflare Tunnel]
  DEV([나]) -->|push main| GH[GitHub homelab]
  GH -->|CI 통과 후 승격| REL[release 브랜치]

  subgraph cluster["kubeadm 클러스터: kube-master ⇄ kube-worker 2.5G 직결선"]
    GW[Cilium Gateway<br/>public / admin]
    ARGO[Argo CD]
    subgraph platform["플랫폼"]
      VAULT[Vault + ESO]
      LH[Longhorn 스토리지]
      MINIO[MinIO<br/>로그 · 트레이스 · DB 백업]
      KCK[Keycloak<br/>auth.ascode.click]
      OBS[Prometheus · Grafana<br/>Loki · Tempo]
      SEC[Kyverno · Tetragon<br/>ValidatingAdmissionPolicy]
      OPS[오퍼레이터<br/>CNPG · cert-manager<br/>KServe · Argo Workflows]
    end
    subgraph tenants["테넌트"]
      SAP[sapari<br/>frontend · backend]
      KC[kube-chatops<br/>aiops · mcp · demo · mlops]
      KS[kubescope]
    end
  end

  CF --> GW
  GW --> tenants
  GW --> OBS
  REL --> ARGO
  ARGO --> platform
  ARGO --> tenants
  VAULT -.->|Secret| tenants
  LH -.->|볼륨| tenants
  OBS -.-> MINIO
  SEC -.->|admission · 런타임| tenants
```

| 항목 | 내용 |
|---|---|
| 노드 | `kube-master` 192.168.123.105, `kube-worker` 192.168.123.100 (WiFi, 인터넷과 관리용). 노드끼리는 11-26 부터 랜선 직결(`eno1` 2.5G, `10.10.10.1` / `10.10.10.2`)로 통신한다. [노드 직결선](노드-직결선) |
| 네트워크 | Cilium (native routing, kube-proxy 대체), Gateway API, LoadBalancer IP 풀 192.168.123.200-210 |
| 배포 | Argo CD 가 App 68개를 관리 (2026-12-12 기준 모두 Synced, Healthy) |

## 올라가 있는 서비스 (테넌트)

플랫폼 저장소와 앱 저장소를 나눴다. 앱 쪽을 **테넌트**라고 부르고, 테넌트는 정해진 네임스페이스 안에서만 배포할 수 있다.

- **sapari**: 원래 이 클러스터에서 돌던 애플리케이션. GitLab `sagopanda/sapari-helm-manifest` 저장소에서 `frontend`, `backend` 네임스페이스로 배포된다.
- **kube-chatops**: Slack 으로 장애를 물어보면 AI 가 메트릭·로그를 조사해 답하는 AIOps 프로젝트. GitHub `UHeeJoon/kube-chatops-deploy` 저장소에서 `aiops`, `mcp`, `demo`, `mlops` 네임스페이스로 배포된다.
- **kubescope**: 클러스터의 리소스 변화와 Event 를 모아 시간순으로 보여 주는 탐색기. GitHub `world-to-code/kube-scope` 저장소의 Helm 차트를 이 저장소의 values 로 `kubescope` 네임스페이스에 배포한다.

## 읽는 순서

```mermaid
flowchart LR
  subgraph base["기반"]
    A1[GitOps 배포 흐름] --> A2[테넌트 구조]
    A2 --> A3[비밀 값 Vault와 ESO]
  end
  subgraph infra["네트워크 · 데이터"]
    B1[노드 직결선] --> B2[네트워크]
    B1 --> B3[스토리지 Longhorn]
    B3 --> B4[MinIO와 백업]
  end
  subgraph sec["보안 · 권한"]
    C1[Kyverno] --> C2[자동화 계정 권한]
    C3[Tetragon] --> C2
    C2 --> C4[KubeScope]
    C5[Keycloak]
  end
  subgraph ml["ML 기반"]
    D1[cert-manager] --> D2[KServe]
    D3[Argo Workflows]
  end
  base --> infra --> sec
  base --> ml
  sec --> E1[플랫폼 알림] --> E2[운영 기록]
```

1. [GitOps 배포 흐름](GitOps-배포-흐름): Git 에 올린 변경이 어떻게 검사를 거쳐 클러스터에 반영되는지.
2. [테넌트 구조](테넌트-구조): 앱 저장소가 플랫폼을 건드리지 못하게 막는 장치들.
3. [비밀 값 Vault와 ESO](비밀-값-Vault-ESO): 비밀 값을 Git 에 두지 않고 앱에 전달하는 방법과 테넌트 간 격리.
4. [네트워크](네트워크-Cilium-Gateway): 외부 요청이 들어오는 길, 기본 차단 네트워크 정책.
5. [노드 직결선](노드-직결선): WiFi 대신 2.5G 랜선으로 노드를 잇고 노드 IP 와 API 서버 주소를 옮긴 일. 왕복 시간 600ms → 0.28ms.
6. [스토리지 Longhorn](스토리지-Longhorn): 복제 볼륨, 그리고 WiFi 때문에 볼륨이 연쇄로 떨어진 사건.
7. [MinIO와 백업](MinIO와-백업): 클러스터 안 S3, PostgreSQL 백업과 WAL 보관, 빈 WAL 이 볼륨을 채운 사건.
8. [Keycloak](Keycloak): 여러 앱이 같이 쓸 로그인 서버, 공식 이미지 26.8.2 로 옮긴 일.
9. [cert-manager](cert-manager): KServe 웹훅에 필요한 인증서 자동 발급.
10. [KServe](KServe): 머신러닝 모델을 표준 API 로 서빙하는 기반.
11. [Argo Workflows](Argo-Workflows): 모델 학습 파이프라인을 파드 단계로 돌리는 기반.
12. [Tetragon](Tetragon): 커널에서 프로세스 실행을 보고 막는 런타임 보안 기반. 파드 라벨로 고르는 런타임 보호, 기록에서 학습한 차단 정책.
13. [Kyverno](Kyverno): 배포 시점에 자체 이미지의 서명과 digest 고정을 확인하고, 어기면 거절한다.
14. [자동화 계정 권한](자동화-계정-권한): AI 조치·재학습·수정안 루프 계정을 RBAC 와 ValidatingAdmissionPolicy 로 좁힌 방법. dry-run 만 되는 계정.
15. [KubeScope](KubeScope): 탐색기가 로그인한 사람의 신원으로 조회·변경하게 만든 권한 구조.
16. [플랫폼 알림](플랫폼-알림): 경고·장애를 Slack 에 한국어 한 틀로, 묶음마다 글 하나, 해소는 원래 글을 고친다.
17. [운영 기록](운영-기록): 실제로 겪은 장애와 원인, 해결.

## 관련 위키

- [kube-chatops 위키](https://github.com/UHeeJoon/kube-chatops/wiki): 이 플랫폼 위에서 돌아가는 AIOps 에이전트, MCP 서버, 모델 쪽 이야기.
- [kube-chatops-deploy 위키](https://github.com/UHeeJoon/kube-chatops-deploy/wiki): 테넌트 저장소에서 앱을 배포하는 방법.
