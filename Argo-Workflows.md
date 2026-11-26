# Argo Workflows

> 여러 단계로 된 작업을 단계마다 파드 하나씩 띄워 순서대로 돌리는 워크플로 엔진. kube-chatops 모델 학습 파이프라인을 돌리기 위해 설치했다.
> argo-helm 차트 2.0.18 (앱 v4.1.6, ns `argo`) · `apps/operators/argo-workflows.yaml` · 2026-11-25 설치

## 풀려는 문제

kube-chatops 의 이상 탐지 모델은 주기적으로 다시 학습해야 한다. 학습은 데이터 추출 → 학습 → 평가 → MLflow 등록 같은 여러 단계로 되어 있고, 단계마다 로그와 결과물이 남아야 나중에 무엇이 잘못됐는지 볼 수 있다.
이걸 스크립트 하나로 돌리면 어디서 실패했는지 알기 어렵고, 정기 실행과 수동 실행을 따로 만들어야 한다.

## 동작 방식

```mermaid
flowchart LR
  CRON[CronWorkflow<br/>정기 재학습] --> WF
  N8N[n8n<br/>수동 재학습] -->|API| WF
  subgraph mlops["mlops ns: 단계마다 파드 1개"]
    WF[Workflow] --> S1[데이터 추출] --> S2[학습] --> S3[평가] --> S4[MLflow 등록]
  end
  CTRL[workflow-controller<br/>argo ns] -.->|실행 관리| WF
  UI[argo-workflows-server<br/>UI · API] -.->|조회| WF
```

- `workflow-controller` 가 Workflow 리소스를 보고 단계별 파드를 띄운다.
- `argo-workflows-server` 는 UI 와 API 를 제공한다(`workflows.ascode.click`).
- 실행 경로는 두 가지다. CronWorkflow 로 정기 재학습, n8n 에서 API 로 수동 재학습.

파이프라인 단계는 kube-chatops 쪽에서 만들 예정이고(Day 4), 이 저장소에는 엔진과 실행 권한만 있다.

## 한 일

**엔진은 플랫폼에, 실행은 테넌트에.** 컨트롤러는 여러 네임스페이스의 파드를 다뤄야 해서 클러스터 범위 권한이 필요하다. 테넌트 저장소는 클러스터 범위 리소스를 만들 수 없으니 컨트롤러는 플랫폼 네임스페이스 `argo` 에 뒀다. 대신 워크플로 실행에 필요한 ServiceAccount 와 Role 은 `controller.workflowNamespaces: [mlops]` 로 `mlops` 에만 만들었다. 테넌트는 자기 네임스페이스에서만 워크플로를 돌린다.

**실행 파드의 권한은 최소로.** 워크플로 파드는 ServiceAccount `argo-workflow` 로 돈다. 이 계정은 단계 결과를 컨트롤러에 보고하는 데 필요한 `workflowtaskresults` 생성·수정 권한만 가진다.

**자동 정리.** 끝난 워크플로는 7일 뒤 지우고(`ttlStrategy`), 성공한 파드는 바로 지운다(`podGC: OnPodSuccess`). 실패한 파드는 남겨서 로그를 볼 수 있게 했다.

**UI 는 토큰 로그인만.** Argo Workflows 서버의 `server` 인증 모드는 UI 에 접속한 누구나 서버 계정 권한으로 워크플로를 실행할 수 있다. 외부에 노출될 수 있으니 토큰을 넣어야 하는 `client` 모드만 켰다. Keycloak SSO 연동 전까지는 아래처럼 임시 토큰을 만들어 로그인한다. 서버 계정 토큰이라 권한이 넓으니 8시간짜리로만 쓴다.

```bash
kubectl -n argo create token argo-workflows-server --duration=8h   # 앞에 "Bearer " 를 붙여 입력
```

**그 밖에.** CRD 를 지워도 워크플로 기록이 사라지지 않게 `crds.keep: true` 로 했고, 실패한 워크플로 알림을 위해 ServiceMonitor 로 메트릭을 수집한다.

## 결과

- `argo-workflows-workflow-controller`, `argo-workflows-server` 파드가 Running.
- 11-26 첫 워크플로 `anomaly-train` 이 4단계를 2분에 통과했다. 단계 사이 결과물은 Argo artifactRepository 대신 코드가 MinIO `mlops` 버킷에 직접 쓰고 경로만 출력 파라미터로 넘긴다. 플랫폼은 버킷·전용 사용자를 만드는 Job(`minio-provision`)과 `mlops` → MinIO, Prometheus 네트워크 허용을 맡는다.
- 외부에서 UI 를 보려면 Cloudflare Tunnel 에 `workflows.ascode.click → 192.168.123.202:80` 을 추가해야 한다.

## 겪은 문제

**UI 용 HTTPRoute 가 Gateway 에 붙지 않음.** 상태가 `NotAllowedByListeners` 였다. admin-gateway 의 허용 네임스페이스에 `argo` 를 빠뜨린 것이 원인이라 추가했다.

## 기술 선택

- **Airflow, Kubeflow 대신 Argo Workflows.** 둘보다 가볍고, 이미 쓰는 Argo CD 와 같은 생태계라 CRD 와 UI 가 익숙하다. 단계마다 파드라서 로그와 결과물이 단계별로 남는다.
