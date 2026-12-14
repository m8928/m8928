# BLUEAT

### 데이터가 들어오는 순간부터, 다시 찾아 쓰이는 순간까지

대규모 데이터를 수집하고 저장하며 검색하는 시스템을 설계하고 개발합니다.  
실시간 이벤트 처리에서 시작해 데이터 수집 파이프라인, 검색과 집계, 분산 환경의 운영까지 관심 영역을 넓혀 왔습니다.

빠른 기능 구현만큼이나 **데이터가 계속 늘어났을 때의 비용**, **장애가 발생했을 때의 동작**, **운영자가 이해하고 통제할 수 있는 구조**를 중요하게 생각합니다.

## What I work on

- **Data ingestion**  
  높은 처리량을 안정적으로 받아들이고, 유실과 중복을 통제할 수 있는 스트리밍 파이프라인

- **Storage & search**  
  수십억 건 이상의 데이터에서도 시간 범위 검색, 필드 필터링, 집계가 예측 가능한 구조

- **Distributed systems**  
  확장, 복제, 장애 복구, 데이터 재처리까지 운영 흐름에 포함한 시스템

- **Developer tools**  
  반복되는 테스트와 운영 작업을 줄이고, 복잡한 동작을 관찰 가능한 형태로 만드는 도구

## Problems I enjoy thinking about

> 모든 데이터를 빠르게 검색할 수 있으면서도, 저장 비용은 감당할 수 있어야 합니다.

로그처럼 형태가 계속 달라지는 데이터에서는 무엇을 미리 색인할지 결정하는 것 자체가 설계의 일부입니다. 자주 쓰이는 필드는 빠르게 찾고, 처음 보는 필드도 검색할 수 있어야 하며, 필드의 중요도가 바뀌어도 전체 데이터를 매번 다시 처리하지 않는 방법을 고민합니다.

또한 다음과 같은 문제를 꾸준히 다루고 있습니다.

- 데이터가 유입되는 동안에도 중복과 누락 없이 검색 결과를 이어 보는 방법
- 대량의 검색 결과를 메모리에 쌓지 않고 집계하는 방법
- 시간과 데이터 특성에 따라 저장소와 인덱스를 나누는 방법
- 성능을 유지하면서도 배포, 마이그레이션, 장애 복구를 단순하게 만드는 방법
- 서로 다른 구현 사이에서 기존 데이터와 설정의 호환성을 지키는 방법

## Working with

현재 주로 다루는 영역은 Kafka 기반 데이터 파이프라인, OpenSearch와 ClickHouse를 활용한 검색·분석, Kubernetes 기반 분산 환경입니다. 검색 엔진 내부 구조와 고성능 데이터 처리, 시스템을 더 작은 실행 단위로 만드는 작업도 계속 탐구하고 있습니다.

<details>
<summary>English</summary>

### From the moment data arrives to the moment it becomes useful again

I design and build systems that ingest, store, and search large volumes of data. My work has grown from real-time event processing into ingestion pipelines, search and aggregation, and the operation of distributed systems.

I care about more than the happy path. I think about what happens as data keeps growing, how a system behaves during failure, and whether operators can understand and control it.

My current areas of focus include:

- High-throughput streaming pipelines with controlled loss and duplication
- Storage and search architectures with predictable filtering and aggregation
- Distributed systems designed around scaling, replication, recovery, and reprocessing
- Developer tools that make complex behavior observable and repeatable

I particularly enjoy problems where performance and operational simplicity pull in different directions: indexing evolving log fields without continually rebuilding historical data, paginating consistently while writes continue, aggregating large result sets with bounded memory, and preserving compatibility while implementations change.

I currently work mostly with Kafka-based data pipelines, OpenSearch and ClickHouse for search and analytics, and Kubernetes for distributed operations. I also continue to explore search-engine internals and high-performance data processing.

</details>
