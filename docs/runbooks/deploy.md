**EN** | [RU](deploy.ru.md)

# Runbook: deploying yandex-cloud

*Not verified: nothing is deployable yet.* This page fixes the shape of the procedure and what
must be known before the first deployment. A command appears here only after it was run.
Target picture: [architecture](../architecture.md). Requirements: [spec 001](../../specs/001-yandex-cloud-deployment/spec.md).

## Before the first deployment

- [ ] The specification is approved and its plan is written.
- [ ] The cost drivers below are reviewed and a spending ceiling is set.
- [ ] The teardown command exists and was tried on an empty deployment.

## Prerequisites (expected)

- A Yandex Cloud account with billing enabled and a folder for the setup.
- The `yc` command-line tool.
- The nine CSV files of the Olist dataset in a folder outside the repository.
- An infrastructure-as-code tool; chosen in the plan.
- `make` and `just`.

## Configuration (planned)

`make init` creates `.env` from `.env.template`. Every key is required; there are no defaults.
Secrets stay outside the repository.

## Deploy (planned)

`make doctor` checks the prerequisites, `make run` deploys. The run generates and opens
`scripts/run/index.html` with the service URLs.

## Verify (planned)

Every URL on the run page answers; the served datasets pass the shared data contracts.

## Tear down (planned)

One command removes everything the deployment created. After it, none of the cost drivers below may show a running resource.

## Cost drivers

- The managed Kafka cluster.
- Compute for Airflow, Spark, Trino, ClickHouse, Metabase, the semantic layer and the Iceberg catalog.
- Object storage for the tables (expected).
- Public addresses and outgoing traffic.

## Troubleshooting

Empty until the first deployment.

**EN** | [RU](deploy.ru.md)
