# Gateway Endpoints

Implemented endpoints, all under `/v1/clusters` (auth via `X-ClusterOrbit-Token`). The authoritative table, with env vars, is in [`app/gateway/README.md`](../../app/gateway/README.md).

- `GET /v1/clusters`
- `GET /v1/clusters/{id}/snapshot`
- `GET /v1/clusters/{id}/events`
- `POST /v1/clusters/{id}/workloads/{workloadId}/scale`
- `POST /v1/clusters/{id}/workloads/{workloadId}/restart`
- `POST /v1/clusters/{id}/nodes/{node}/cordon`, `uncordon`, `drain`
- `GET /v1/clusters/{id}/nodes/{node}/drain/{jobId}`
- `GET /v1/clusters/{id}/approvals`, `GET /v1/clusters/{id}/approvals/{rid}`
- `POST /v1/clusters/{id}/approvals/{rid}/approve`, `reject`

Not built yet: sessions, topology stream, resource detail, mutation validate/apply, node join-plan, audit lookup endpoint (the audit log is a JSON-Lines sink).
