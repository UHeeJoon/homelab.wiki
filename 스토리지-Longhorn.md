# 스토리지: Longhorn

## StorageClass

- Longhorn 1.11.2. StorageClass:
  - `longhorn-prod` (기본, reclaim **Retain**) → PVC 를 지워도 볼륨이 남는다. 정리할 때 PV/볼륨을 따로 지운다.
  - `longhorn-single` (복제본 1, `dataLocality: best-effort`) → 앱이 스스로 복제하는 DB(CNPG 등)나 임시 데이터용.

## WiFi 위 복제 문제 (2026-11)

**증상**: MinIO, PostgreSQL, Redis 볼륨이 반복해서 faulted, Pod 가 재시작 카운트 없이 다시 만들어짐, PostgreSQL probe 500.

**원인**: Longhorn 은 쓰기마다 다른 노드 복제본에 동기 기록한다. 노드 간 RTT 가 12~600ms 로 튀는 WiFi 에서 복제본 응답이 제한 시간(8초)을 넘기면
faulted → 재구축 → WiFi 포화 → 다른 볼륨도 faulted 가 연쇄로 일어난다. `auto-delete-pod-when-volume-detached-unexpectedly=true`라서 Longhorn 이 Pod 를 지운다.

**임시 조치 (11-25)**:
- `engineReplicaTimeout` 30초, `concurrentReplicaRebuildPerNodeLimit` 1 (`apps/operators/longhorn.yaml` + 실행 중 Setting CR).
- 볼륨 11개 복제본 2 → 1 (원래 값: `~/repo-split-backup/longhorn-replica-before-20261125-2024.tsv`).

**근본 해결**: 두 노드 `eno1`을 랜선으로 직결하고 노드 간 경로만 그 선으로 (langGraph `docs/direct-link-runbook.md`). 연결 후 위 조치를 되돌린다 (8초, 5, 복제본 2).
