# BLUEAT

**실시간 이벤트 처리와 대규모 로그 검색 시스템을 만드는 백엔드 개발자입니다.**

13년 넘게 Java로 데이터 시스템을 개발해 왔습니다. 처음에는 Java와 Esper로 실시간 이벤트를 분석했습니다. 지금은 Kafka로 들어오는 로그를 어떻게 저장하고, OpenSearch와 ClickHouse에서 어떻게 검색하고 집계할지 설계합니다. 이 시스템들을 Kubernetes에서 운영합니다.

[LogMaker · Rust](https://github.com/m8928/logmaker-rs)　/　[LogMaker · Java](https://github.com/m8928/logmaker)　/　[플러그인 예제](https://github.com/m8928/logmaker-mf2-time-maker)

## 로그 한 줄에서 사용자 세션까지

로그인, 파일 다운로드, 로그아웃 기록을 한 번에 검색하려면 세 이벤트에 같은 세션 ID가 있어야 합니다. 테스트 데이터를 만들 때 각 줄에 무작위 ID를 넣으면 개별 로그는 그럴듯해도 한 사용자의 행동을 따라갈 수 없습니다.

제가 만든 **LogMaker**는 이런 흐름을 재현하는 로그 시뮬레이터입니다. 웹에서 로그 형식과 발생 순서를 정하고, 한 번 생성한 값을 여러 이벤트에서 공유할 수 있습니다. 예를 들어 아래 세 줄을 순서대로 Kafka나 Syslog로 보낼 수 있습니다.

```text
10:00:00  session=4f2a  user=kim  action=login
10:00:08  session=4f2a  user=kim  action=download  file=report.csv
10:00:15  session=4f2a  user=kim  action=logout
```

### 같은 도구를 Java와 Rust로 구현하며

| 프로젝트 | 구현에서 눈여겨볼 부분 |
| --- | --- |
| [LogMaker · Java](https://github.com/m8928/logmaker) | Spring Boot 서버에 PF4J 기반 JAR 플러그인을 추가해 데이터 생성 방식과 전송 대상을 확장합니다. |
| [LogMaker · Rust](https://github.com/m8928/logmaker-rs) | Axum 서버와 SvelteKit 웹 UI를 실행 파일 하나로 배포합니다. 외부 플러그인은 네이티브 라이브러리로 불러옵니다. |
| [MF2 Time Maker](https://github.com/m8928/logmaker-mf2-time-maker) | 시작·종료 시각과 지속 시간을 생성하는 플러그인입니다. Rust로 옮기면서 플러그인 ID와 타입, 인자 이름을 유지해 Java 버전에서 만든 설정을 그대로 읽습니다. |

## 검색 엔진을 만들며 고민하는 것들

로그를 직접 저장하고 검색하는 엔진도 개발하고 있습니다. 설계할 때 자주 돌아오는 질문이 세 가지 있습니다.

- **색인 비용** — 어제까지 드물게 쓰던 필드가 오늘부터 주요 검색 조건이 된다면, 과거 데이터를 얼마나 다시 처리해야 할까?
- **검색 일관성** — 같은 시각에 기록된 로그가 수천 건이고 새 로그도 계속 들어올 때, 다음 페이지를 중복이나 누락 없이 어떻게 보여줄까?
- **집계 성능** — 검색 결과가 수억 건이어도 결과 전체를 JVM 힙에 올리지 않고 시간대별 건수와 상위 값을 어떻게 계산할까?

<details>
<summary>English</summary>

### Real-time event processing and log search

I’ve spent over 13 years building data systems in Java. I started with real-time event processing in Esper. Today I design and operate log pipelines on Kubernetes, using Kafka for ingestion and OpenSearch and ClickHouse for search and analytics.

### LogMaker

A login, a download, and a logout only tell a coherent story if they share a session ID. I built LogMaker to simulate sequences like these. Its web UI lets you define log formats, share generated values across events, and send the results to Kafka or Syslog.

- [Java implementation](https://github.com/m8928/logmaker) — A Spring Boot server with PF4J plugins for generating and sending data.
- [Rust implementation](https://github.com/m8928/logmaker-rs) — An Axum server with an embedded SvelteKit UI, shipped as a single binary.
- [MF2 Time Maker](https://github.com/m8928/logmaker-mf2-time-maker) — A plugin I ported to Rust while preserving the identifiers and parameters needed to load existing Java configurations.

### Building a log search engine

I’m also developing a log storage and search engine. I’m exploring how to index newly popular fields without reprocessing years of data, paginate reliably while writes continue, and compute histograms and top values without materializing every match on the JVM heap.

</details>
