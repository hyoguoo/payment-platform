# 범위 밖 할 일

작업 중 발견했지만 그 작업의 범위가 아니었던 문제, 리뷰에서 보류한 항목, 다음 토픽 후보를 남긴다. 처리하면 지운다.
일부만 처리했으면 처리한 문장만 지우고 남은 일은 둔다. discuss에서 다음 작업을 고를 때 참고한다.

항목 코드(`T4-A`, `TQ-2` 등)는 예전 문서와 archive가 같은 코드로 가리키므로 유지한다. 코드의 숫자는 일정 단계를 뜻하지 않는다.

## 목록

| 코드 | 내용 | 필요한 환경 | 상세 |
|---|---|---|---|
| RETRY-WINDOW | 재시도 창이 줄어 격리로 남는 결제가 늘었다. 격리 복구·환불의 우선순위 재평가 | 없음 | [아래](#retry-window--재시도-창-축소로-커진-격리-복구의-무게) |
| OUTBOX-STALE-PUBLISH | 결과를 기다리는 결제에 확정 명령이 뒤늦게 나가는 경로 | 없음 | [아래](#outbox-stale-publish--결과를-기다리는-결제에-확정-명령이-뒤늦게-나가는-경로) |
| QUARANTINE-TRACE-EXPIRY | 선차감 흔적(8일)이 만료되기 전에 격리 종결을 알리는 알람 | 없음 | [아래](#quarantine-trace-expiry--선차감-흔적-만료-임박-알람) |
| KAFKA-PARTITION-DEFAULT | 파티션·컨슈머 동시성을 기본값으로 올릴지 결정 | 없음(되돌릴 수 없는 변경) | [아래](#kafka-partition-default--파티션컨슈머-동시성-기본값-결정) |
| KAFKA-PG-ERROR-HANDLER | pg-service 컨슈머에 실패 처리 정책이 없어 inbox 저장이 계속 실패하면 결제 명령이 사라진다 | 없음 | [아래](#kafka-pg-error-handler--pg-service-컨슈머의-실패-처리-정책-부재) |
| KAFKA-OFFSET-RESET | 운영 컨슈머의 `auto.offset.reset`이 기본값 `latest`다 | 없음 | 운영 설정 어디에도 없어 Kafka 기본 `latest`가 적용된다. 새 환경의 첫 기동, 그룹 이름 변경, 그룹이 빈 채로 오프셋 보존 기간(브로커 기본 7일)이 지난 뒤에는 그 사이 쌓인 메시지를 건너뛴다. 통합 테스트 6곳은 `earliest`를 명시한다. 받는 쪽마다 멱등 처리가 있어 `earliest`를 명시해도 중복은 걸러진다. 2026-11-08 Kafka 소비 정책 점검에서 확인 |
| REPLICA-ROUTING | 읽기 복제본을 상시 운영으로 올릴 때 첫 조회 공백 확인 | 없음 | [아래](#replica-routing--읽기-복제본-상시-운영-전-확인) |
| STOCK-GATE-NODE-BATCHING | 재고 게이트의 캐시 왕복을 Redis 노드 단위로 묶기 | 없음(병목으로 드러나면) | [아래](#stock-gate-node-batching--캐시-왕복을-노드-단위로-묶기) |
| STOCK-CACHE-SYNC-VERIFY | 캐시(`redis-stock`)와 DB(product) 간 재고 동기화 방식과 정합성 검증 방법 정의·구현 | 없음 | [아래](#stock-cache-sync-verify--캐시-db-재고-동기화-방식-및-검증-방법) |
| STOCK-DECREMENT-PARALLEL | 다상품 주문의 재고 차감을 순차 반복에서 병렬 처리로 변경 | 없음 | [아래](#stock-decrement-parallel--재고-차감-병렬-처리로-변경) |
| CONFIRM-IDEMPOTENCY-KEY | 확정 요청에 `Idempotency-Key` 헤더가 없다 | 없음 | 주문 접수에는 헤더가 있으나 확정에는 없다. 재고 게이트 작업에서 주문 단위 선점으로 대응했고 헤더 도입은 범위 밖으로 남겼다 |
| WIKI-BROKEN-REFS | 위키의 끊긴 참조 2곳 | 위키 저장소 | `architecture.md`의 FCG 상세 링크가 `pg-confirm-flow`를 가리키는데 그 문서에 FCG 설명이 없다. `message-delivery-and-dedupe.md` 서두가 DLQ 처리를 다룬다고 하는데 본문에 DLQ 절이 없다 |
| BLOG-POST-2 | 블로그 2편 "재시도 소진 이후 처리" | blog 저장소 | 1편(모놀리식 → 4서비스 분리, `msa-transition-decisions.md`)은 끝났다. 1편 결말이 "payment→pg HTTP 조회 통로를 두지 않은 결정이 넉 달 뒤 문제가 됐다"로 이어지게 써 뒀다. 소재는 `docs/archive/retry-exhaustion-disposition/` |
| CHECKSTYLE-SUPPRESSION-SCOPE | Checkstyle 억제 목록이 디렉토리 단위로 모든 검사를 끈다 | 없음 | `config/checkstyle/checkstyle-suppressions.xml`이 `dto`, `entity`, `infrastructure`, `presentation`, `util`, `config` 등에서 `checks=".*"`로 전부 억제해, `var`·`@Data` 금지 같은 코드 규칙이 그 아래 파일에 적용되지 않는다(2026-11-06 hook 판정 중 확인). 규칙별로 억제 범위를 좁힐지 정한다. 좁히면 기존 위반이 드러난다 |
| STALE-COMMENTS | 코드·스크립트 주석의 낡은 서술 | 없음 | `scripts/smoke/create-topics.sh` 머리 주석에 남은 옛 디렉토리 이름(phase-gate), `OutboxRelayService`의 메시지 생성 주석에 남은 "pg-service Redis dedupe 키", `docker/docker-compose.infra.yml`의 redis-dedupe 주석(pg는 Redis를 쓰지 않는다), `payment-service/src/main/resources/application.yml` 주석의 "CONCERNS.md L6"(문서는 PITFALLS로 합쳐짐) |
| T4-A | Toxiproxy 장애 주입 시나리오 8종 | 장애 주입 | [아래](#t4-a--toxiproxy-장애-주입-시나리오) |
| T4-B | 알람 정밀화(guard-skip 라벨, coordinator lag 임계) | 멀티 broker | [아래](#t4-b--알람-정밀화) |
| T4-C | 로컬 오토스케일러 | 부하 측정 | Prometheus 큐 길이·CPU 임계로 payment-service 레플리카를 자동으로 늘리고 줄인다. 결정 로그와 Grafana 대시보드 |
| T4-D | CircuitBreaker와 타임아웃 튜닝 | 부하 측정 | [아래](#t4-d--circuitbreaker와-타임아웃-튜닝) |
| T4-E | scale-out 후속: payment 무중단 재시작, 재고 갭 관찰 | 멀티 인스턴스 | [아래](#t4-e--scale-out-후속) |
| STOCK-COMMIT-NULL-KEY | 재고 확정 메시지의 `idempotencyKey`가 null이면 이후 8일간 null 키 메시지가 모두 중복으로 무시된다 | 없음 | product-service `JdbcEventDedupeStore`의 `INSERT IGNORE`가 NOT NULL 기본 키(`stock_commit_dedupe.event_uuid`)에 NULL 대신 빈 문자열(`''`)을 넣고, 만료 삭제 조건 `event_uuid = NULL`은 어떤 행과도 맞지 않는다. 그래서 같은 상품의 두 번째 null 키 메시지부터 중복으로 끝난다(KOTLIN-PILOT-PRODUCT 특성 테스트 `StockCommitMessageCompatibilityIntegrationTest` FS-12로 확인). 정상 발행 경로는 키를 항상 UUID로 채워 생기지 않는다. 코틀린 이관은 이 동작을 그대로 지켰다. 즉시 격리로 바꿀지 따로 정한다. 바꾸면 특성 테스트 기대값도 함께 바꾼다 |
| STOCK-DECREASE-INPUT-VALIDATION | product `POST /api/v1/products/stock/decrease`에 입력 검증이 없다 | 없음 | 음수 수량을 보내면 재고가 늘어난다. 잘못된 JSON, 배열이 아닌 본문, 숫자가 아닌 경로·쿼리 파라미터는 `GlobalExceptionHandler`의 `RuntimeException` 처리로 400이 아니라 500 `PRODUCT_INTERNAL_ERROR`가 된다. 저장소 안에 이 API를 부르는 곳은 없다. KOTLIN-PILOT-PRODUCT 특성 테스트(`ProductHttpContractIntegrationTest`)가 지금 동작을 고정하므로, 고칠 때 테스트 기대값도 함께 바꾼다 |
| DEDUPE-SHARED-CALENDAR | product 중복 판정 저장소가 UTC `Calendar` 하나를 모든 스레드가 함께 쓴다 | 없음 | `JdbcEventDedupeStore`가 `PreparedStatement.setTimestamp(i, ts, UTC_CALENDAR)`에 정적 `Calendar` 하나를 넘긴다. `Calendar`는 스레드 안전하지 않고, 드라이버가 넘겨받은 `Calendar`를 바꾸면 컨슈머와 청소 스케줄러가 동시에 바인딩할 때 시각이 섞일 수 있다(MySQL Connector/J의 실제 동작은 미확인). KOTLIN-PILOT-PRODUCT 이관은 지금 동작을 그대로 옮겼다. 바인딩마다 새로 만들지 정한다 |
| KOTLIN-LINT-SUMMARY | CI PR 요약 코멘트(lint 건수)에 product-service의 ktlint·detekt 건수가 없다 | GitHub Actions | `_service-ci.yml` "Generate lint summary artifact"가 Checkstyle·SpotBugs 건수만 모은다. ktlint·detekt 위반은 lint 게이트와 reviewdog 인라인에는 나오지만 요약 코멘트 수치에는 빠진다(KOTLIN-PILOT-PRODUCT T7에서 범위 밖으로 둠) |
| SPOTBUGS-REVIEWDOG-KOTLIN-PATH | SpotBugs reviewdog 변환이 소스 경로를 `src/main/java`로 고정한다 | GitHub Actions | `.github/scripts/spotbugs-to-rdjsonl.py`가 지적 위치를 `src/main/java/...`로 만든다. product-service 코틀린 코드의 SpotBugs 지적은 실제 파일(`src/main/kotlin`)과 경로가 맞지 않아 `filter-mode=file`에서 PR 인라인 코멘트가 버려진다. 게이트 판정은 단계 결과로 하므로 차단은 그대로다 |
| INTEGRATION-SHARD-KOTLIN | 통합 테스트 샤딩 스크립트가 테스트 클래스 위치를 자바 출력 경로로 고정한다 | 없음 | `scripts/ci-integration-shard.py`가 `build/classes/java/test`만 본다. product-service에 `integration-shard-count`를 2 이상으로 주면 코틀린 테스트 클래스를 못 찾아 실패한다(조용히 빠지지는 않는다). 지금 product job은 샤드 1개다 |
| LOGBACK-MASK-WIRING-TEST | 로그 마스킹 패턴이 logback 설정 파일로 실제 연결되는지 확인하는 테스트가 없다 | 없음 | `MaskingPatternLayoutTest`는 레이아웃을 코드로 조립해 `logback-spring.xml`의 `<maskPattern>` → `addMaskPattern` 연결을 지나지 않는다. 이관 전에도 같은 빈틈이다(KOTLIN-PILOT-PRODUCT 마무리 리뷰 FS-15 제안). INV-7 관련 |
| CONFIRM-TERMINAL-REJECT | 종결·격리된 결제에 늦은 confirm 재요청이 오면 재고 차감이 먼저 일어난다 | 없음 | `PaymentEvent.validateConfirmRequest`는 사용자·금액·주문번호·paymentKey만 검사하고 상태를 보지 않는다. 진입에 종결·격리 상태 조기 거부 가드를 둔다. 지금은 차감이 선차감 기록 회수 작업(기본 60초 주기)으로 되돌려지지만 그 사이 게이트가 빡빡하다 |
| TQ-1 | DLQ 조건부 자동 재시도 | 없음 | 관리자 수동 재주입은 있다(`payment.events.confirmed.dlq`). 벤더 5xx 같은 일시 실패를 자동으로 재발행하는 상시 컨슈머는 없다. 상세: `docs/archive/dlq-quarantine-recovery/COMPLETION-BRIEFING.md` |
| TQ-2 | 승인으로 확인된 격리 결제를 `DONE`으로 되살리는 경로 | 없음 | 격리 결제는 관리자 안전 실패 종결만 있다. 되살리려면 payment→pg 상태 조회, 재고 원장 재기록(stock-committed 재발행, Redis 재정렬), 동시성 처리가 먼저 필요하다 |
| TQ-3 | Redis 재고 캐시 장애 정책 | 장애 주입 | [아래](#tq-3--redis-재고-캐시-장애-정책) |
| TQ-4 | 벤더 동적 라우팅 | 없음 | `gatewayType`은 클라이언트가 고른다. 벤더 장애 시 자동 전환과 헬스 체크 기반 라우팅이 없다 |
| TQ-5 | Kafka broker 다중화 | 멀티 broker | 지금은 broker 1대, replication-factor 1. HA 환경 검증이 필요하다 |
| TQ-6 | 취소·환불 | 없음 | pg-service에 벤더 취소·환불 포트가 없다. 운영 취소 정책, 부분 환불, 감사 기록이 필요하다 |
| TC-3 | 재고 캐시 재동기화의 남은 일 | 없음 | [아래](#tc-3--재고-캐시-재동기화의-남은-일) |
| TC-6 | 가상 스레드 명시적 동시 실행 제한 | 부하 측정 | [아래](#tc-6--가상-스레드-명시적-동시-실행-제한) |
| TC-7 | `payment_outbox` 재시도 정책과 쓰이지 않는 스키마·지표 | 부하 측정 | [아래](#tc-7--payment_outbox-재시도-정책) |
| TC-12 | pg-service 워커 종료 시 채널 drain (보류) | 없음 | [아래](#tc-12--pg-service-워커-종료-시-채널-drain-보류) |
| PG-STALE-ROW-GUARD | 늦게 도착한 재시도 명령이 폴링 회수와 겹쳐 벤더를 두 번 부르는 갈래 | 없음 | `PgInboxImmediateWorker`는 큐 대기 시간만 보고, IN_PROGRESS 행은 얼마나 지났는지 보지 않고 정체 회수로 들어간다. self-loop 재시도 명령이 backoff(최대 22.5초) 뒤 발행되고 `payment.commands.confirm` 소비 지연이 37.5초를 넘으면, 폴링이 `updated_at + 60초`에 회수해 벤더를 부르는 사이 늦게 받은 명령이 새로 적재돼 두 번째 호출이 나간다. 결과 반영은 벤더 멱등 응답과 반영 행 수 확인으로 지켜진다. 처방 후보: IN_PROGRESS 분기에서 이미 읽은 행의 `updated_at`이 정체 기준을 넘었으면 건너뛴다(조회 증가 없음, 폴링이 회수). 2026-11-15 #166 재검토에서 확인 재시도 명령 행은 2026-11-16(ship 리뷰)부터 즉시 발행 경로 없이 outbox 폴링(2초마다 10건, created_at 순)으로만 나간다. 부하 중 벤더 일시 오류가 몰려 재시도 행이 초당 5건 넘게 쌓이거나 outbox 미발행 행이 밀리면 재시도 명령이 그만큼 늦게 나가 이 갈래의 조건(발행 지연 37.5초 초과)에 닿기 쉬워진다. #166 전에도 같았다 |
| PG-CHANNEL-OVERFLOW-DRAIN | pg inbox·outbox 채널이 넘친 작업은 폴링으로만 회수돼 적체가 오래 남는다 | 부하 측정 | 채널(용량 1,024)이 가득 차면 넘친 행은 즉시 처리를 놓치고 폴링으로만 빠진다. inbox는 `pending-timeout-ms` 60초 뒤 5초마다 10건, outbox는 2초마다 10건이라 분당 약 120·300건이 상한이다. capacity 160/s(2026-11-16, #166)에서 inbox 워커 32일 때 924행, outbox 워커 1일 때 4,757행이 10분 넘게 남았다. 워커 수가 유입을 따라가면 넘치지 않지만, 순간 폭주나 벤더 지연이 길어지면 다시 생긴다. 폴링 배치·주기를 바꾸면 PG-STALE-ROW-GUARD의 중복 호출 갈래와 함께 봐야 한다. 또 벤더 평균 지연이 약 3.75초 이상(1024 × 지연 / 64 ≥ 60초)으로 오래 이어지면 큐에 쌓인 작업이 모두 정체 판정돼 같은 느린 폴링 경로로만 빠지고, 회복 뒤에도 워커는 놀면서 수 분이 걸린다. 읽은 시점에 PENDING인 행은 CAS로 안전하므로 정체여도 처리하도록 좁히는 방법이 있다 |
| THROUGHPUT-FOLLOWUP-MEASURE | 개선 뒤 사용자 품질 상한과 10분 지속 확인 | 부하 측정 | PAYMENT-THROUGHPUT은 최종 코드로 처리 용량 경계(180~200/s, 3분 탐색)와 사용자 품질 100/s 통과까지 확인했다. 사용자 품질의 첫 미달 부하(100/s 위)와 후보 한계의 10분 지속 시험, 같은 조건 반복으로 회차 편차 확인은 하지 않았다. 메모리 범위 판정 때문에 도구의 지속 처리 판정은 계속 INCONCLUSIVE다 |
| STOCK-COMMIT-CONSUMER-CONCURRENCY | product 재고 확정 소비가 동시성 1이라 약 180/s에서 막힌다 | 부하 측정 | `StockCommitConsumer`(`payment.events.stock-committed`)가 Spring Boot 기본 컨테이너라 소비 스레드가 1개다. capacity 180·200/s(2026-11-16)에서 스레드 사용률 약 99%, 메시지당 약 5.5ms라 상한이 약 180/s다. 결제 완료(DONE)는 재고 확정을 기다리지 않아 결제 처리량에는 영향이 없고, 재고 확정이 늦게 따라온다(측정 도구의 안정성 판정은 재고 확정까지 본다). 동시성을 올릴 때는 상품번호 메시지 키로 같은 상품을 한 스레드가 순서대로 처리한다는 전제(`StockCommitUseCase.commitToRdb` 주석, 잠금 없는 조회 후 감산)를 재배정 중에도 지키는지 확인해야 한다 |
| PAYMENT-200TPS-PRESSURE | 200/s에서 payment 결과 처리 쪽 압력 | 부하 측정 | capacity 200/s(2026-11-16, 최종 코드)에서 결제 잔량은 부하 중 느리게만 줄었다(최대 5,692 → 180초 2,726, 부하 중 DONE 184/s). payment DB 연결 대기 최대 449, 결과 토픽 소비 지연 최대 5,481, confirm 접수 p95 1,279ms(목표 초과). 결제 완료 처리량을 더 올리려면 이쪽을 먼저 본다. 원인(연결 풀 크기, 결과 소비 동시성 3의 포화, 같은 호스트의 CPU 경합)은 확인하지 않았다 |
| LOAD-START-BURST | 부하 시작 직후 약 20~100초의 일시 적체 | 부하 측정 | capacity 160~200/s와 user-quality 100/s에서 부하 시작 직후 잔량·DB 연결 대기·토픽 소비 지연이 함께 올랐다가 풀린다(160/s 최대 잔량 1,653~3,186). 같은 조건에서도 회차마다 크기가 달라 DONE 기록 p95와 사용자 완료 p95(1.06·2.06초)를 흔든다. 원인 후보(JVM 예열, 연결 풀 확장, 초기 파티션 배정)는 확인하지 않았다 |
| TC-15 | pg 리스너 분리의 기준값 정밀화와 멀티 인스턴스 검증 | 부하 측정, 멀티 인스턴스 | [아래](#tc-15--pg-리스너-분리의-기준값-정밀화) |

---

### RETRY-WINDOW — 재시도 창 축소로 커진 격리 복구의 무게

- **현황**: 재시도 백오프 회차를 바로잡으며 총 재시도 창이 78초에서 26초로 줄었다(`PgVendorCallService`의 재시도 발행 행 삽입). 벤더 장애가 그 사이 길이로 이어지면 예전에는 재시도로 회복했을 결제가 격리로 남는다.
- **이미 줄인 것**: 소진 시점에 벤더 상태를 확인하는 관문이 있어 승인·확정 실패로 갈리는 결제는 격리에 들어오지 않는다. 격리에 남는 것은 조회 실패, 벤더 미결론, 부분 취소, 금액 불일치 넷이다. 안전 실패 종결 전에는 벤더 상태를 조회해 승인이면 거부한다.
- **남은 일**: 승인으로 확인된 격리 결제는 되살릴 경로가 없어 그대로 남는다(TQ-2). 벤더 취소·환불 포트도 없다(TQ-6). 종결을 동시에 두 번 제출하면 상태 조건만으로 먼저 통과한 쪽이 이긴다. 격리 복구와 환불의 우선순위를 이 사실에 맞춰 다시 정한다.

### OUTBOX-STALE-PUBLISH — 결과를 기다리는 결제에 확정 명령이 뒤늦게 나가는 경로

- **현황**: broker 장애로 발행이 밀리면 리컨실러가 결제를 결과 대기(`AWAITING_RESULT`)로 되돌린다. 그 사이 `payment_outbox` 행은 따로 재시도를 이어가고, broker가 돌아오면 확정 명령을 발행한다. 벤더가 승인하면 되돌릴 수 없는 과금이 남고 payment는 이미 종결된 상태로 보고 넘어간다.
- **가드**: `OutboxRelayService`에 발행 직전 결제 상태 가드가 있지만, 결과 대기는 확정 결과를 받을 수 있는 상태라 이 창에서는 걸리지 않는다. 2차 임계(기본 900초)를 넘으면 격리로 올라가고, 그 뒤에는 가드가 걸린다. 창에 상한은 있다.
- **처방**: 세 위험을 함께 따져야 한다. 종결시키면 재주입이 막히고, 늦은 확정 명령은 벤더 과금을 남기고, 재고 보상 없이 만료하면 선차감분이 잠긴다. 정리 작업이 주문까지 되돌리는 단순한 방법은 첫 번째 위험 때문에 이미 기각됐다. 재고 보상 설계를 포함한 별도 토픽이 필요하다.
- **되돌릴 수 없는 이유**: 벤더 취소·환불 포트가 없어(TQ-6) 늦게 나간 확정 명령이 승인되면 되돌릴 방법이 없다. 가드가 실제로 막는 상태(DONE/FAILED/CANCELED/PARTIAL_CANCELED/QUARANTINED)는 확정 명령이 최소 한 번 발행된 뒤에야 도달하므로, "아직 한 번도 발행 못 한 행"과는 동시에 성립하지 않는다(`OutboxRelayService.relay`).

### QUARANTINE-TRACE-EXPIRY — 선차감 흔적 만료 임박 알람

- `decrement:done` 흔적은 8일(P8D) 동안 남는다. 부분 취소 격리는 즉시 보상을 건너뛰므로 이 흔적이 재고를 되돌릴 유일한 근거다. 8일 안에 관리자가 종결하지 않으면 흔적이 만료돼 재고가 돌아오지 않는다. 재고가 덜 풀리는 쪽이라 과매도로 번지지는 않지만 사람이 맞춰야 한다.
- 선차감 기록이 상품별로 남아 미회수 건수는 지표로 볼 수 있다. 다만 되돌리기는 여전히 캐시 흔적이 있어야 하므로 만료 임박 알람이 필요하다. 격리 나이 지표와 만료 임박 알람을 만든다.

### KAFKA-PARTITION-DEFAULT — 파티션·컨슈머 동시성 기본값 결정

- **현황**: 토픽 파티션은 3이다. 같은 값이 네 곳에 따로 적혀 있다: `scripts/smoke/create-topics.sh`(`PARTITIONS=3`), payment·pg의 `KafkaTopicConfig`(`PARTITIONS = 3`), `docker/docker-compose.infra.yml`(`KAFKA_NUM_PARTITIONS`). pg-service는 결제 명령 리스너만 동시성 3(2026-11-15, #166)이고 DLQ 리스너는 Spring 기본 1이다. payment의 결과 소비 동시성은 2026-11-15에 파티션 수와 같은 3으로 올렸다(#165).
- **측정**: 파티션·동시성을 9로 올리면 부하 중 종결이 10.2/s에서 18.9/s(1.86배)로 늘었다. 거기서 파티션 18에 인스턴스 2대씩 붙이면 1.09배에 그쳤다. 상세: `docs/archive/shared-resource-scaleout/COMPLETION-BRIEFING.md`. 처리량 측정 토픽(PAYMENT-THROUGHPUT)에서는 파티션 3을 그대로 두고 결과 소비 동시성만 1→3으로 올려 부하 중 처리가 140건/초에서 106.7→139.7/s로 늘었다.
- **되돌릴 수 없다**: 파티션은 줄일 수 없고, 기존 토픽에서 늘리면 키 해시가 재배치돼 같은 주문의 진행 중 메시지가 다른 파티션으로 갈라진다. Spring `KafkaAdmin`은 선언값이 실제보다 크면 기동할 때 자동으로 늘리므로, 상수만 바꾸면 배포와 동시에 이 일이 일어난다.
- **처방**: (1) 파티션 안 순서에 실제로 기대는지 확인한다(접수대장·멱등 계층이 흡수하는지). (2) 기대면 빈 토픽 재생성이나 무중단 전환 절차가 필요하다. (3) 동시성은 파티션과 함께 올린다. 승격한다면 네 곳의 값을 한 곳으로 모으는 일이 먼저다. 측정용 환경 변수 `KAFKA_TOPIC_PARTITIONS`, `PG_CONSUMER_CONCURRENCY`, `CONFIRMED_CONSUMER_CONCURRENCY`는 이미 있다.

### KAFKA-PG-ERROR-HANDLER — pg-service 컨슈머의 실패 처리 정책 부재

- **현황**: payment·product는 `DefaultErrorHandler`를 1초 간격 5회 재시도와 DLQ 복구기로 빈 등록했다(`KafkaErrorHandlerConfig`). pg-service에는 `CommonErrorHandler` 빈이 없다. 그러면 spring-kafka 3.3.4 리스너 컨테이너가 `new DefaultErrorHandler()`를 쓴다(라이브러리 소스의 determineCommonErrorHandler 메서드로 확인). 이 기본값은 `FixedBackOff(0, 9)`에 복구기가 없어, 대기 없이 10번 시도한 뒤 ERROR 로그만 남기고 그 메시지를 건너뛰며 오프셋을 커밋한다. `PaymentConfirmConsumer`, `PaymentConfirmDlqConsumer` 둘 다 해당한다.
- **영향**: pg DB 장애나 커넥션 풀(30) 고갈로 inbox 저장(`PgInboxPendingService`, 예외를 다시 던짐)이 계속 실패하면 결제 명령이 pg에 기록되지 않은 채 사라진다. 시도마다 커넥션 대기가 최대 30초(hikari `connection-timeout`)라 DB가 수 분 이상 돌아오지 않을 때 해당한다. PG를 부르지 않아 과금은 없다. 대신 payment Reconciler가 결제를 결과 대기 → 격리로 넘겨 사람이 처리해야 한다. 코드로 확인했고 재현은 하지 않았다.
- **기존 DLQ로는 안 된다**: `payment.commands.confirm.dlq` 컨슈머(`PgDlqService`)는 inbox 행이 없으면 `PG_DLQ_NO_INBOX` 경고만 남기고 끝낸다. 기본 핸들러를 DLQ 복구기로 바꾸는 것만으로는 명령이 살아나지 않는다.
- **정할 것**: 일시 오류를 회복까지 지수 백오프로 재시도할지(그동안 해당 파티션 정지), 유한 재시도 뒤 별도 보관 토픽으로 보낼지, DLQ 컨슈머가 inbox 없는 건을 처리하게 할지. `docs/context/conventions/kafka.md`의 에러 핸들링 절은 payment만 다루므로 함께 고친다.
- **관련**: pg 워커에 동시 처리 상한이 없던 동안에는 커넥션 풀 고갈로 리스너의 inbox 저장이 이 경로로 빠질 수 있었다(추정, 미재현). 2026-11-15(#166)에 워커 수가 상한이 되도록 고쳤다. 결제 명령 리스너도 동시성 3이 돼 inbox 저장 실패가 동시에 세 파티션에서 날 수 있다.

### REPLICA-ROUTING — 읽기 복제본 상시 운영 전 확인

- `payment.datasource.replica.enabled` 기본값은 `false`다. 벤치마크(`docker/docker-compose.scaleout.yml`)에서만 켠다.
- 켜면 복제가 비동기라, checkout 커밋 직후 클라이언트가 바로 상태를 조회하면 복제본에 행이 아직 없어 404(`PAYMENT_EVENT_NOT_FOUND`)가 날 수 있다. 원본으로 다시 조회하지 않는 것은 의도한 선택이다.
- 복제본은 상태 조회 표시에만 쓰고(`PaymentController`), 확정·멱등·종결 판정은 기본 데이터소스를 쓴다. `ReplicaDataSourceIsolationTest`가 빈 의존 관계로 이를 고정한다.
- 상시 운영으로 올릴 때 클라이언트 조회에 짧은 재시도가 있어 이 창을 흡수하는지 확인한다. 없으면 첫 조회만 원본으로 보내야 한다.

### STOCK-GATE-NODE-BATCHING — 캐시 왕복을 노드 단위로 묶기

- 재고 게이트가 상품 단위로 나뉘면서 캐시 왕복이 주문당 1회에서 선점 1 + 상품 N + 해제 1회로 늘었다. 라이브 실측(2026-08-18)에서 확정 요청 중앙값이 상품 1개 25.6ms, 2개 32.3ms, 3개 36.3ms로, 왕복 하나에 약 5ms씩 늘었다.
- 키가 상품 기준 해시태그라 같은 노드에 떨어진 상품은 스크립트 하나로 묶을 수 있다. 그러면 왕복이 노드 수에 비례한다.
- 원자성이 노드 그룹 안에서만 성립하는 구조가 더해지므로, 왕복이 실제 병목으로 드러날 때 도입한다.

### STOCK-CACHE-SYNC-VERIFY — 캐시-DB 재고 동기화 방식 및 검증 방법

- **현재 상태**: 부팅 직후 1회 시드(`scripts/seed-stock.sh`)와 트래픽 유휴 시점 전제의 관리자 단건 덮어쓰기(`StockResyncUseCase`, `POST /admin/stock/resync/{productId}`)만 있다. `StockResyncUseCase`는 `StockHoldRecordRepository`로 `NOISE` 건수를 사전·사후 확인만 할 뿐 진행 중 선차감이나 미반영 확정 이벤트를 반영한 안전한 동기화 경로가 없고, 운영 중 캐시(`redis-stock`)와 product DB(`stock`)의 발산을 주기적·상시적으로 검증하는 수단도 없다(`scripts/quality/settlement.py`는 부하 측정 종료 후 유휴 상태 대조 전용).
- **할 일**:
  - **동기화 방식**: 진행 중 선차감(`NOISE`)과 미확정(`payment.events.stock-committed` 미소비) 구간을 고려해 트래픽 중에도 과매도·오염 없이 재정렬할 수 있는 동기화 방식(예: product RDB 변동 이벤트 발행 또는 안전한 차등/보정 동기화)을 검토·구현한다(`TC-3`, `TQ-3`와 연계).
  - **검증 방법**: 운영 중 캐시 잔여 수량, 진행 중 선차감 건수, DB 확정 수량을 대조해 불일치·발산 여부를 검증하는 방법(정기 대조 잡, 관측 지표·알람, 검증 API/스크립트 등)을 정하고 구현한다.

### STOCK-DECREMENT-PARALLEL — 재고 차감 병렬 처리로 변경

- **현재 상태**:
  - `PaymentTransactionCoordinator.decrementEachProduct`: `paymentOrderList`를 순차 `for` 루프로 돌며 상품마다 `findSnapshot` → `openHold` → `decrementAtomic`을 직렬 호출한다(`rejectDecrementedProducts` 되돌리기도 순차 루프). 다상품 주문일수록 상품 수에 비례해 확정 지연이 늘어난다(Redis 노드 단위 스크립트 묶기는 `STOCK-GATE-NODE-BATCHING` 참고).
  - `StockCommandUseCase.decreaseForOrders`(`POST /api/v1/products/stock/decrease`): 역시 `commands`를 순차 `for` 루프로 처리한다(현재 저장소 내 호출처 없음).
  - 비동기 RDB 재고 확정(`StockCommitConsumer`)의 컨슈머 동시성 1 문제는 `STOCK-COMMIT-CONSUMER-CONCURRENCY`에서 별도로 다룬다.
- **할 일**:
  - 다상품 주문의 선차감 처리(`PaymentTransactionCoordinator.decrementEachProduct`)를 병렬 처리(가상 스레드/`CompletableFuture` 등)로 전환할 때의 정합성·오류 처리 설계를 정하고 구현한다.
  - 일부 상품이 `INSUFFICIENT`이거나 캐시/기록 저장소 예외가 날 때 동시 실행 중인 다른 상품 작업의 취소·완료 대기, `decrementedThisCall` 수집의 스레드 안전성, 실패 시 직접 차감분만 되돌리는 보상 정합성, 동시성 증가에 따른 DB 커넥션 풀·Redis 부하를 함께 검증한다.

### T4-A — Toxiproxy 장애 주입 시나리오

Kafka producer·consumer 지연, DB 지연·연결 끊김, payment·pg 프로세스 종료 후 재시작, 보상 TX 중복 진입 방지, FCG(격리 전 최종 확인)의 PG 타임아웃, Redis 중복 판정·재고 캐시 다운, 재고 캐시 발산, DLQ 소진.
이미 있는 것: 지연 주입 드릴 프로파일(`docker/docker-compose.drill.yml`, `docker/toxiproxy.json`)과 이를 확인하는 알람 규칙(`ServiceDown`, `DependencyDown`, `KafkaBrokerUnavailable`, `DlqTopicOffsetRising`). 남은 것은 아래 시나리오 전수와 k6 부하 결합이다.
시나리오마다 `payment_outbox_pending_age_seconds` p95 10초 이상 같은 관측 기준과 결제·재고 정합성 교차 검증을 둔다.
지금 Toxiproxy 드릴은 broker 1대라 지연이 발행·소비에 대칭으로 걸려 consumer만의 지연을 만들 수 없다.

### T4-B — 알람 정밀화

- guard-skip 알람의 `status` 라벨은 결제의 현재 상태만 담아, 위험한 경우(격리된 결제에 늦게 온 승인)와 무해한 경우(실패·격리 결과의 재전송)를 구분하지 못한다. 멀티 broker 실측 때 수신 메시지의 상태를 라벨로 더한다. 그때까지는 잘못된 호출을 피하려고 warning을 유지한다.
- `KafkaCoordinatorLagHigh` 임계 1000은 broker 1대 드릴에서 도달할 수 없어(실측 최고 약 150) 검증되지 않았다. 멀티 broker 실측 뒤 다시 정한다. 그때까지는 트랜잭션 abort가 1차 신호다.

### T4-D — CircuitBreaker와 타임아웃 튜닝

- `ProductHttpAdapter`, `UserHttpAdapter`에 Resilience4j CircuitBreaker와 상태 지표를 붙인다. 같이 어댑터의 `feign.RetryableException` 처리를 Feign fallbackFactory로 옮긴다.
- Feign 타임아웃(`spring.cloud.openfeign.client.config.default`의 connect 2000ms, read 5000ms)과 pg-service 외부 PG 타임아웃(`pg.http.connect-timeout-millis` 3000, `pg.http.read-timeout-millis` 10000)은 측정 없이 정한 값이다. 부하·장애 주입 측정으로 다시 정한다. `max.poll.records` 기본값(500) 검증도 함께 한다.

### T4-E — scale-out 후속

- payment 무중단 재시작과 gateway 재시도: 인스턴스 재시작·증설 때 내려간 인스턴스로 라우팅된 확정 요청이 실패해 가용성 공백이 16% 생겼다.
- 재시작 시 재고 갭: 재시작 순간 Redis 재고가 DB보다 미세하게(0.1%대) 작아지는 갭이 생긴다. 재전송으로 저절로 맞춰지는지, DLQ로 간 뒤 리컨실러가 회수하는지 오래 관찰한다.
- 상세: `docs/archive/capacity-and-scaleout/`, `docs/archive/shared-resource-scaleout/COMPLETION-BRIEFING.md`. DB 쓰기 샤딩은 서버 커밋 능력이 충분하다는 측정으로 필요 없다고 결론 났다.

### TQ-3 — Redis 재고 캐시 장애 정책

- `redis-stock`이 다운되면 지금은 격리 + 보상 대기로 간다.
- Redis 데이터를 잃으면 부팅 재시드(`scripts/seed-stock.sh`) 말고 회복 경로가 없다. 결제가 진행 중이면 키가 없어 차감이 음수가 될 수 있다.
- Redis HA, 대체 경로, AOF 운영 기준을 정해야 한다.

### TC-3 — 재고 캐시 재동기화의 남은 일

관리자 단건 재동기화(`POST /admin/stock/resync/{productId}`)는 product DB 재고로 Redis 재고를 덮어쓴다. 진행 중 선차감을 덮어써 과매도가 날 수 있어
트래픽이 조용한 때 특정 상품에만 쓰는 것이 전제다. 전체 일괄 재동기화와 발산 자동 감지는 외부 DB 직접 변경을 잡지 못하는 한계와 서비스 간 복잡도 때문에
채택하지 않았다. 주기 재시드는 진행 중 선차감을 덮어써 기각했다.

### TC-6 — 가상 스레드 명시적 동시 실행 제한

- 지금 백프레셔는 다운스트림 자원(Hikari 30, Kafka in-flight 5, Redis 단일 연결, 스케줄러 배치 50)에서 자연히 생긴다. `Semaphore`나 Resilience4j `Bulkhead` 같은 명시적 제한은 없다.
- 외부 PG의 요청 한도를 넘거나, 다운스트림이 죽었을 때 타임아웃까지 가상 스레드가 쌓여 메모리를 누를 수 있다.
- T4-D와 함께 Bulkhead를 넣거나 외부 PG 어댑터에 Semaphore를 둔다. 측정값으로 정한다.
- pg inbox·outbox 워커는 2026-11-15(#166)부터 꺼낸 작업을 직접 처리해 worker-count가 동시 실행 상한이다. 그전에는 작업마다 새 가상 스레드를 만들어 상한이 없었다. outbox 워커 기본값은 같은 변경에서 1 → 8로 올렸다(1개는 160/s에서 약 145/s로 막힘). inbox 워커 기본값은 측정으로 64로 정했다.
- 벤더 HTTP 클라이언트(`HttpOperatorImpl`, `SimpleClientHttpRequestFactory`)는 연결 수 상한이 없고 유휴 연결을 호스트당 5개(JDK 기본 `http.maxConnections`)만 재사용한다. 실 PG(HTTPS)에 동시 64건이 가면 대부분 연결·TLS 수립을 새로 한다. 실 PG 동시 요청 한도를 정할 때 HTTP 클라이언트 연결 풀과 상한을 함께 정한다. 측정은 모의 PG(HTTP 호출 없음)라 이 비용이 빠져 있다.

### TC-7 — `payment_outbox` 재시도 정책

- `RetryPolicy`(최대 5회, 고정 5초)와 `RetryPolicyProperties`가 있지만 프로덕션에서 소진 판정을 부르는 곳이 없다. 실제 발행 실패는 `OutboxRelayService`의 단일 트랜잭션 롤백으로 처리돼 재시도 횟수 증가나 `FAILED` 종결 없이 5초마다 백오프 없이 재시도된다.
- 타임아웃 회수 경로도 실행되지 않는다. 발행이 한 트랜잭션 안에서 PENDING → IN_FLIGHT → DONE을 모두 처리해, 커밋된 상태는 DONE이나 PENDING뿐이다. 그래서 IN_FLIGHT 행을 찾는 회수 조회에 걸리는 행이 없다.
- 그 결과 실행되지 않는 정책을 가리키는 스키마와 지표가 남았다. 쓰이지 않던 `available_at`은 payment V6 마이그레이션에서 이미 지웠다.

  | 대상 | 실제 값 | 쓰는 곳 |
  |---|---|---|
  | `payment_outbox.retry_count` | 항상 0 | `attempt_count_histogram` 지표 |
  | `payment_outbox.next_retry_at` | 항상 null | 선점·배치 조회 조건 2곳, `future_pending_count` 지표 |
  | `payment_outbox.in_flight_at` | DONE 행에 값이 있음 | 타임아웃 회수 조회(걸리는 행 없음) |

- 결정할 것: (1) 별도 트랜잭션 선점 경로를 되살려 정책을 실제로 연결할지, 지금의 단일 트랜잭션 재시도에 백오프를 옮길지. 5회·5초가 적절한지 측정으로 확인한다. (2) 정책을 두지 않기로 하면 위 컬럼 3개, 지표 2개, 도달하지 않는 상태(`IN_FLIGHT` 커밋, `FAILED`)를 함께 걷는다. `next_retry_at`은 조회 3곳과 인덱스에 엮여 있어 결제 핵심 테이블의 파괴적 마이그레이션이 되므로 별도 토픽이 필요하다. (1)이 먼저다.
- 관련 코드: `PaymentOutbox`, `RetryPolicy`, `RetryPolicyProperties`, `PaymentOutboxMetrics`, `payment-service/src/main/resources/db/migration/V1__payment_schema.sql`

### TC-12 — pg-service 워커 종료 시 채널 drain (보류)

- **보류 이유 (2026-06-14)**: 채널에 남은 작업은 DB(`pg_outbox`, `pg_inbox`)와 폴링 회수로 유실 없이 처리된다. drain이 주는 이득은 재기동 뒤 폴링 지연을 줄이는 것뿐인데, 새 유입 차단을 위한 종료 순서 맞추기, outbox·inbox 대칭 처리, drain 타임아웃과 폴백 같은 복잡도를 정당화하지 못한다. 운영에서 종료 지연이 실제 문제로 측정되면 다시 본다.
- **다시 볼 때 출발점**: 종료 로직은 `AbstractImmediateWorker`에 공통화돼 있다(실행 중지 → 처리 중 작업을 최대 10초 대기 → 남은 워커만 인터럽트, #166). 채널(`PgOutboxChannel`, `PgInboxChannel`)은 단순 큐 빈이라 생명주기 순서에 들어 있지 않다. `AbstractImmediateWorker`의 phase 주석에 적힌 "채널을 나중에 멈춰 비운다"는 의도는 실현되지 않았다.

### TC-15 — pg 리스너 분리의 기준값 정밀화

- 채널 용량 1024, PENDING·IN_PROGRESS 정체 판정 60초는 측정 없이 정한 값이다. 워커 수는 2026-11-15(#166)부터 실제 동시 처리 상한이고, PAYMENT-THROUGHPUT 측정(2026-11-16)으로 inbox 64·outbox 8로 정했다(모의 PG 지연 100~300ms 기준). 부하 측정으로 벤더 지연 p95를 확인해 정체 판정을 정하고(실제 벤더 타임아웃의 2배 안팎), 최고 TPS에서 채널이 넘치는 빈도를 잰다.
  설정 키(`pg.inbox.channel.capacity`, `pg.inbox.channel.worker-count`, `pg.scheduler.inbox-polling-worker`)로 코드 변경 없이 바꿀 수 있다.
- 지금 구현은 인스턴스 1대를 가정한다. 같은 DB와 consumer group을 쓰는 pg-service 2~3대에서 `FOR UPDATE SKIP LOCKED`가 중복 처리 없이 동작하는지 검증한다.
