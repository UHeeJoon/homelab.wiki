# Argo Workflows

## 무엇을

- argo-helm 차트 **2.0.18** (앱 v4.1.6), ns `argo` (`apps/operators/argo-workflows.yaml`, 2026-11-25 설치).
- `argo-workflows-workflow-controller`(워크플로 실행), `argo-workflows-server`(UI/API, `workflows.ascode.click`).

## 왜

- kube-chatops MLOps 의 **학습 파이프라인**(데이터 추출 → 학습 → 평가 → MLflow 등록)을 쿠버네티스 Pod 단계로 돌리기 위해서.
- CronWorkflow 로 정기 재학습, n8n 에서 API 로 수동 재학습을 트리거할 수 있다.
- Argo CD 와 같은 생태계라 CRD/UI 가 익숙하고, 단계별 로그와 아티팩트가 남는다. Airflow/Kubeflow 보다 가볍다.

## 어떻게: 설정과 이유

| 값 | 설정 | 이유 |
|---|---|---|
| 컨트롤러 위치 | 플랫폼 ns `argo` | 컨트롤러는 클러스터 범위 권한이 필요 → 테넌트 저장소에 둘 수 없음 |
| `controller.workflowNamespaces: [mlops]` | 워크플로 실행용 SA/Role 을 `mlops`에만 생성 | 테넌트는 자기 ns 에서만 워크플로 실행 |
| `workflow.serviceAccount` | `argo-workflow` (mlops), Role: `workflowtaskresults` create/patch | 실행 Pod 가 결과를 보고하는 최소 권한 |
| `workflowDefaults` | SA `argo-workflow`, 완료 후 7일 보관(`ttlStrategy`), 성공 Pod 즉시 삭제(`podGC: OnPodSuccess`) | 실패 Pod 는 남겨 디버깅, 오래된 워크플로 자동 정리 |
| `server.authModes: [client]` | 토큰 로그인 | `server` 모드는 UI 접속자 누구나 서버 SA 권한으로 워크플로를 실행할 수 있다. 외부 노출 가능성이 있으니 막는다 |
| `crds.keep: true` | | CRD 삭제로 워크플로가 지워지지 않게 |
| 메트릭 | `serviceMonitor` | 실패 워크플로 알림 |

## UI 로그인 (임시)

```bash
kubectl -n argo create token argo-workflows-server --duration=8h   # 출력 앞에 "Bearer " 를 붙여 입력
```

서버 SA 토큰이라 권한이 넓다. Keycloak SSO 연동 전까지의 임시 방법.
외부에서 보려면 Cloudflare Tunnel 에 `workflows.ascode.click → 192.168.123.202:80` 추가 필요.

## 아직 할 일 (Day 4)

- 아티팩트 저장소: MinIO 버킷 + `artifactRepository` 설정.
- `mlops` 네트워크 정책: 워크플로 Pod → kube-apiserver(taskresults), MinIO, Prometheus(학습 데이터).
