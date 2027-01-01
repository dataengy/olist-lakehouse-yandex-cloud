[EN](architecture.md) | **RU**

# Архитектура: yandex-cloud

*План.* Страница показывает цель сетапа настолько, насколько она описана в его README. То,
чего README не называет, показано как открытое и решается [спецификацией 001](../specs/001-yandex-cloud-deployment/spec.ru.md).
Контекст системы и остальные сетапы: `docs/architecture/c4/README.md` в родительском проекте
[olist-lakehouse](https://github.com/dataengy/olist-lakehouse). Подписи внутри схем оставлены английскими: это имена компонентов и команд.

## Путь данных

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

## C4, уровень 2 — контейнеры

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

## Развёртывание

README называет управляемую Kafka. Какие из остальных компонентов работают как управляемые сервисы, а какие на виртуальных машинах или в контейнерах — открытый вопрос (вопрос 13 родителя), поэтому они показаны одним вычислительным узлом. Платформа предлагает также управляемые Airflow, Trino и ClickHouse ([документация](https://yandex.cloud/en/docs/), прочитано 2027-01-01).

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

## Отличия от локального ядра

| Возможность | Локальное ядро | Этот сетап |
|---|---|---|
| Брокер | Redpanda или Kafka в контейнере | управляемая Kafka |
| Оркестрация | Airflow с Cosmos или Dagster, альтернативно | только Airflow с Cosmos |
| Движок запросов | нет, кроме Spark и ClickHouse | добавлен Trino |
| Семантический слой | MetricFlow и Cube | одна оценка; инструмент не выбран |
| Расходы | только сама машина | платные облачные ресурсы; сначала задаётся потолок |

## Открытые пункты

- Роль Trino рядом со Spark и ClickHouse; какие компоненты — управляемые сервисы; месячный потолок расходов (вопрос 13 родителя).
- Каким инструментом оценивается семантический слой (вопрос 9 родителя). У `dbt-metricflow` 0.16.0 есть дополнения и для ClickHouse, и для Trino.
- Где работает каталог Iceberg и в каком хранилище лежат файлы.
- На каком движке dbt работает с таблицами Iceberg и как витрины попадают в ClickHouse (вопрос 13 родителя).
- Как исходные файлы попадают в облако и что создаёт события заказов (вопрос 5 родителя).
- Регион и то, что удерживает потолок расходов: [бюджет](https://yandex.cloud/en/docs/billing/concepts/budget) платформы присылает уведомления и ничего не останавливает.

[EN](architecture.md) | **RU**
