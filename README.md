# x-stream-jobs

Production artifacts for the x-stream streaming platform — Flink job definitions, workflow topology files, connector config, and cluster infrastructure.

## Repository layout

```
x-stream-jobs/
├── flink-jobs/          # Generated PyFlink job files (one per pipeline node)
│   └── <pipeline>/
│       └── <label>_<id>_job.py
├── workflows/           # Generated workflow YAML (one per pipeline)
│   └── <pipeline>.yaml
├── config/
│   ├── connectors.yaml  # Kafka, ScyllaDB, ClickHouse connection settings
│   ├── flink.yaml       # Flink cluster URLs, parallelism, checkpointing
│   └── jobs.yaml        # Per-job submission defaults
├── docker/
│   ├── Dockerfile       # Custom Flink image (PyFlink + connectors)
│   ├── entrypoint.sh
│   └── flink-conf.yaml
└── k8s/
    └── flink.yaml       # Flink JobManager + TaskManager K8s manifests
```

## How artifacts are generated

The **x-stream UI** (companion repo) writes into this repo automatically on every pipeline save:
- Each node → `flink-jobs/<pipeline>/<label>_<id>_job.py`
- Full pipeline → `workflows/<pipeline>.yaml`

Point the UI at this repo by setting `jobs_repo.path` in the UI's `config.yaml`.

## Running Flink locally

```bash
# Build the custom Flink image
docker build -t xstream/flink:latest docker/

# Start JobManager + TaskManager (assumes Kafka/ScyllaDB/ClickHouse are already up)
docker run -d --name flink-jm -p 8082:8081 -p 8083:8083 \
  -e FLINK_PROPERTIES="jobmanager.rpc.address: localhost" \
  xstream/flink:latest jobmanager

docker run -d --name flink-tm \
  -e FLINK_PROPERTIES="jobmanager.rpc.address: localhost
taskmanager.numberOfTaskSlots: 4" \
  xstream/flink:latest taskmanager
```

## Deploying on Kubernetes

```bash
kubectl apply -f k8s/flink.yaml
```

## Submitting a generated job

```bash
# Via Flink SQL Gateway (used by the UI backend)
curl -X POST http://localhost:8083/v1/sessions \
  -H 'Content-Type: application/json' \
  -d '{"sessionName": "xstream"}'

# Or run a job file directly with PyFlink
python flink-jobs/<pipeline>/<node>_job.py
```

## Config overrides via environment variables

| Variable            | Config key                         |
|---------------------|------------------------------------|
| `SCYLLADB_USERNAME` | `connectors.scylladb.username`     |
| `SCYLLADB_PASSWORD` | `connectors.scylladb.password`     |
| `CLICKHOUSE_PASSWORD` | `connectors.clickhouse.password` |
