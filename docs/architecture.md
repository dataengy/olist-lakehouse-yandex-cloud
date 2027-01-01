**EN** | [RU](architecture.ru.md)

# Architecture: yandex-cloud

*Planned.* This page shows the target of the setup as far as its README states it. What the
README does not name is shown as open and is decided by [spec 001](../specs/001-yandex-cloud-deployment/spec.md).
The system context and the other setups: `docs/architecture/c4/README.md` in the parent project
[olist-lakehouse](https://github.com/dataengy/olist-lakehouse).

## Data path

```mermaid
flowchart LR
    src[/"Olist dataset"/] -->|"producer open"| k[["Managed Kafka"]]
    src --> sp["Spark"]
    k --> sp
    sp --> ice[("Iceberg tables")]
    ice --> tr["Trino"]
    ice --> ch[("ClickHouse")]
    ch --> sem["Semantic layer<br/>evaluation"]
    ch --> mb["Metabase"]
    tr --> mb
    af["Airflow with Cosmos"] -.-> sp
    af -.-> ch
```

## C4 level 2 — containers

```mermaid
C4Container
    title yandex-cloud — containers (planned)
    Person(eng, "Engineer")
    Person(analyst, "Analyst")
    System_Ext(src, "Olist dataset")
    System_Boundary(s, "yandex-cloud setup") {
        Container(af, "Orchestrator", "Airflow with Cosmos", "Schedules loads; runs the dbt project")
        ContainerQueue(k, "Broker", "managed Kafka", "Topics with order events")
        Container(sp, "Processing", "Spark", "Loads files and topics into tables")
        ContainerDb(ice, "Lakehouse tables", "Iceberg", "Storage expected to be object storage")
        Container(tr, "Query engine", "Trino", "Interactive SQL over the tables; role open")
        ContainerDb(ch, "Serving store", "ClickHouse", "Marts")
        Container(sem, "Semantic layer evaluation", "tool open", "Metrics over the marts")
        Container(mb, "BI", "Metabase", "Dashboards")
    }
    Rel(eng, af, "Operates")
    Rel(k, src, "Gets order events from", "producer open")
    Rel(af, sp, "Triggers loads")
    Rel(sp, src, "Reads source files")
    Rel(sp, k, "Consumes events")
    Rel(sp, ice, "Writes tables")
    Rel(tr, ice, "Queries")
    Rel(af, ch, "Triggers mart builds")
    Rel(ch, ice, "Marts are built from")
    Rel(sem, ch, "Queries marts")
    Rel(mb, ch, "Reads marts")
    Rel(mb, tr, "Reads tables")
    Rel(analyst, mb, "Views dashboards")
```

## Deployment

The README names managed Kafka. Which of the other components run as managed services and which on virtual machines or containers is open (parent question 13), so they are drawn in one compute node. The platform offers managed Airflow, Trino and ClickHouse as well ([documentation](https://yandex.cloud/en/docs/), read on 2027-01-01).

```mermaid
C4Deployment
    title yandex-cloud — deployment (planned)
    Deployment_Node(yc, "Yandex Cloud", "cloud and folder of the owner") {
        Deployment_Node(mk, "Managed Kafka", "managed service") {
            Container(k, "Kafka cluster", "Kafka", "Topics with order events")
        }
        Deployment_Node(cmp, "Compute", "managed services or virtual machines: open") {
            Container(af, "Airflow with Cosmos", "Airflow", "Schedules loads and dbt runs")
            Container(sp, "Spark", "Spark", "Writes Iceberg tables")
            Container(tr, "Trino", "Trino", "Interactive SQL over the tables")
            ContainerDb(ch, "ClickHouse", "ClickHouse", "Serving store")
            Container(sem, "Semantic layer", "tool open", "Metrics over the marts")
            Container(mb, "Metabase", "Metabase", "Dashboards")
        }
        Deployment_Node(st, "Object storage", "expected; to be confirmed") {
            ContainerDb(ice, "Iceberg tables", "Iceberg", "Data and metadata files; where the catalog runs is open")
        }
    }
    Rel(af, sp, "Submits jobs")
    Rel(sp, k, "Consumes")
    Rel(sp, ice, "Writes")
    Rel(tr, ice, "Reads")
    Rel(af, ch, "Builds marts")
    Rel(ch, ice, "Marts are built from")
    Rel(sem, ch, "Queries")
    Rel(mb, ch, "Queries")
    Rel(mb, tr, "Queries")
```

## Differences from the local core

| Capability | Local core | This setup |
|---|---|---|
| Broker | Redpanda or Kafka in a container | managed Kafka |
| Orchestration | Airflow with Cosmos or Dagster, as alternatives | Airflow with Cosmos only |
| Query engine | none besides Spark and ClickHouse | Trino added |
| Semantic layer | MetricFlow and Cube | one evaluation; the tool is open |
| Cost | the machine only | billed cloud resources; a ceiling is set first |

## Open points

- The role of Trino next to Spark and ClickHouse; which components are managed services; the monthly cost ceiling (parent question 13).
- Which tool evaluates the semantic layer (parent question 9). `dbt-metricflow` 0.16.0 has extras for both ClickHouse and Trino.
- Where the Iceberg catalog runs and which storage holds the files.
- Which engine runs dbt over the Iceberg tables, and how the marts reach ClickHouse (parent question 13).
- How the source files get into the cloud and what produces the order events (parent question 5).
- The region, and what enforces the cost ceiling: a [budget](https://yandex.cloud/en/docs/billing/concepts/budget) of the platform sends notifications and stops nothing.

**EN** | [RU](architecture.ru.md)
