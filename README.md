## BLUEAT

Java로 대규모 로그를 실시간으로 수집하고 검색하는 시스템을 만듭니다.

요즘은 **어떤 필드를 미리 색인할지**에 관심이 많습니다. 로그마다 필드가 달라서 전부 색인하면 저장 비용이 커지고, 너무 적게 색인하면 검색할 때 읽어야 할 데이터가 늘어납니다. 자주 쓰는 필드는 빠르게 검색하면서도 처음 보는 필드까지 조회할 수 있는 구조를 실험하고 있습니다.

주로 Kafka로 로그를 수집하고, OpenSearch와 ClickHouse로 검색과 집계를 처리합니다. 서비스는 Kubernetes에서 운영합니다.

<details>
<summary>English</summary>

I build systems in Java that ingest large volumes of logs and make them searchable in real time.

One question I keep coming back to is **which fields to index up front**. Log formats vary. Indexing every field gets expensive, while indexing too few means scanning more data at query time. I’m experimenting with ways to keep common queries fast while still letting people search fields they’ve never seen before.

I use Kafka for ingestion, OpenSearch and ClickHouse for search and aggregation, and Kubernetes to run these services.

</details>
