`backend/src/main/resources/schema.sql` 기준 전체 ERD다.

<img alt="schema" src="https://github.com/user-attachments/assets/feaa7e80-16a9-47b3-9c75-b96b57c60727" />

아래는 각 테이블이 어떤 정보를 담는지에 대한 기본 설명이다. 동시성 제어, 인덱스 설계, Redis 프로젝션 연동 같은 기술적인 내용은 [8. Database & Data](8.1-Database-Data-MySQL-Schema) 각 절 참고.

## 계정

### users — 회원

| 컬럼 | 설명 |
|---|---|
| id | 회원 고유 번호 |
| email | 로그인에 쓰는 이메일 |
| nickname | 화면에 표시되는 닉네임 |
| created_at | 가입 시각 |
| role | 권한(일반 회원/관리자 등) |
| status | 계정 상태(활성/정지 등) |
| encrypted_password | 암호화된 비밀번호 |
| salt | 비밀번호 암호화에 쓰인 salt 값 |

### authentication — 로그인 세션 갱신용 토큰

| 컬럼 | 설명 |
|---|---|
| id | 고유 번호 |
| user_id | 어느 회원의 토큰인지 |
| refresh_token | 로그인 연장에 쓰는 refresh token |

### addresses — 배송지

| 컬럼 | 설명 |
|---|---|
| id | 고유 번호 |
| user_id | 어느 회원의 배송지인지 |
| address_name | 배송지 별칭(예: "집", "회사") |
| address | 기본 주소 |
| detailed_address | 상세 주소 |
| postal_code | 우편번호 |
| is_default | 기본 배송지 여부 |

## 카드 / 시세

### card_sets — 카드 세트(발매 시리즈)

| 컬럼 | 설명 |
|---|---|
| id | 고유 번호 |
| name | 세트 이름 |
| code | 세트 코드 |

### card_metadata — 카드 카탈로그

| 컬럼 | 설명 |
|---|---|
| id | 카드 고유 번호(경매/찜/시세가 참조하는 기준 ID) |
| card_set_id | 소속 카드 세트 |
| name | 카드 이름 |
| language | 카드 언어 |
| psa_grade | PSA 인증 등급 |
| rarity | 희귀도 |
| image_path | 카드 이미지 경로 |
| issued_year | 발행 연도 |
| card_number | 카드 번호 |

### psa_certification_fixtures — PSA 인증번호 자동완성용 더미 데이터

| 컬럼 | 설명 |
|---|---|
| id | 고유 번호 |
| certification_number | PSA 인증번호 |
| item_id | 어떤 카드에 대한 인증번호인지(`card_metadata` 참조) |

### item_statistics — 카드별 30일 시세 요약(카드 목록/상세에 바로 노출)

| 컬럼 | 설명 |
|---|---|
| item_id | 카드(`card_metadata`) |
| as_of_date | 이 요약이 기준으로 삼은 날짜 |
| latest_price | 최근 낙찰가 |
| average_price_30d | 최근 30일 평균가 |
| lowest_price_30d | 최근 30일 최저가 |
| highest_price_30d | 최근 30일 최고가 |
| bid_count_30d | 최근 30일 입찰 수 |
| ended_auction_count_30d | 최근 30일 종료 경매 수 |
| wishlist_count | 찜한 유저 수 |
| daily_change_rate | 전일 대비 가격 변동률 |
| weekly_change_rate | 전주 대비 가격 변동률 |
| monthly_change_rate | 전월 대비 가격 변동률 |
| updated_at | 마지막 갱신 시각 |

### item_daily_statistics — 카드별 하루 단위 시세 기록(가격 그래프용)

| 컬럼 | 설명 |
|---|---|
| id | 고유 번호 |
| item_id | 카드(`card_metadata`) |
| statistics_date | 집계 대상 날짜 |
| latest_price | 그날 최근 낙찰가 |
| average_price | 그날 평균가 |
| lowest_price | 그날 최저가 |
| highest_price | 그날 최고가 |
| bid_count | 그날 입찰 수 |
| ended_auction_count | 그날 종료 경매 수 |
| created_at | 행 생성 시각 |
| updated_at | 마지막 갱신 시각 |

### market_daily_statistics — 전체 시장 하루 단위 요약(홈 화면 위젯용)

| 컬럼 | 설명 |
|---|---|
| statistics_date | 집계 대상 날짜(기본키) |
| average_price | 그날 전체 평균가 |
| lowest_price | 그날 전체 최저가 |
| highest_price | 그날 전체 최고가 |
| winning_price_total_30d | 최근 30일 낙찰가 합계 |
| highest_price_30d | 최근 30일 최고가 |
| bid_count_30d | 최근 30일 전체 입찰 수 |
| ended_auction_count_30d | 최근 30일 전체 종료 경매 수 |
| bid_count | 그날 전체 입찰 수 |
| ended_auction_count | 그날 전체 종료 경매 수 |
| created_at | 행 생성 시각 |
| updated_at | 마지막 갱신 시각 |

## 경매 / 입찰

### auctions — 경매

| 컬럼 | 설명 |
|---|---|
| id | 경매 고유 번호 |
| user_id | 판매자 |
| item_id | 판매 중인 카드(`card_metadata`) |
| auction_name | 경매 제목 |
| description | 경매 설명 |
| start_price | 시작가 |
| current_price | 현재가(최고 입찰가) |
| buy_now_price | 즉시구매가 |
| seller_memo | 판매자 메모 |
| psa_certification | 판매자가 입력한 PSA 인증번호 |
| self_grade | 판매자가 직접 매긴 등급(자가등급) |
| psa_verified | PSA 인증 확인 여부 |
| delivery_fee | 배송비 |
| status | 경매 상태(진행중/마감임박/종료/취소/유찰) |
| open_time | 경매 시작 시각 |
| estimated_close_time | 원래 예정된 마감 시각 |
| close_time | 실제 마감 시각(연장 반영) |
| bid_count | 누적 입찰 수 |
| bid_price_unit | 입찰 단위(호가) |
| last_bid_event_version | 마지막으로 반영된 입찰 이벤트 버전 |
| is_hyped | 인기 경매 여부 |
| idempotency_key | 중복 등록 방지용 요청 키 |
| idempotency_request_hash | 위 요청 키에 대응하는 요청 내용 해시 |

### images — 경매 상품 이미지

| 컬럼 | 설명 |
|---|---|
| id | 고유 번호 |
| auction_id | 어느 경매의 이미지인지 |
| image_path | 이미지 경로 |

### bids — 입찰

| 컬럼 | 설명 |
|---|---|
| id | 입찰 고유 번호 |
| user_id | 입찰자 |
| auction_id | 어느 경매에 대한 입찰인지 |
| bid_price | 입찰가 |
| created_at | 입찰 시각 |
| status | 입찰 상태(최고가/상회입찰당함/낙찰/취소) |
| idempotency_key | 중복 입찰 방지용 요청 키 |
| idempotency_request_hash | 위 요청 키에 대응하는 요청 내용 해시 |

### timeline_events — 경매/지갑/주문 이벤트 처리 기록

| 컬럼 | 설명 |
|---|---|
| id | 고유 번호 |
| stream_id | 원본 이벤트 식별자 |
| auction_id | 관련 경매 |
| auction_version | 그 경매 기준 이벤트 버전 |
| event_type | 이벤트 종류(입찰/마감/지갑변경 등) |
| schema_version | 이벤트 데이터 형식 버전 |
| payload | 이벤트 원본 데이터 |
| occurred_at | 이벤트 발생 시각 |
| projection_status | 처리 상태(대기/완료/실패) |
| failure_message | 실패 사유 |
| processed_at | 처리 완료 시각 |
| attempt_count | 처리 시도 횟수 |
| last_attempt_at | 마지막 시도 시각 |

### auto_bid_contracts — 자동입찰 설정(미구현, 스키마만 존재)

| 컬럼 | 설명 |
|---|---|
| id | 고유 번호 |
| user_id | 설정한 유저 |
| auction_id | 대상 경매 |
| max_price | 최대 입찰 한도 |
| bid_unit | 자동 입찰 단위 |
| created_at | 설정 시각 |
| finish_time | 자동입찰 종료 시각 |

## 지갑

### wallets — 지갑(잔액)

| 컬럼 | 설명 |
|---|---|
| id | 고유 번호 |
| user_id | 지갑 소유자 |
| point | 보유 포인트(총액) |
| projection_version | 마지막으로 반영된 지갑 상태 버전 |

### wallet_holds — 입찰로 묶여있는(홀드된) 금액

| 컬럼 | 설명 |
|---|---|
| id | 고유 번호 |
| wallet_id | 어느 지갑의 홀드인지 |
| auction_id | 어느 경매 때문에 묶였는지 |
| amount | 묶인 금액 |
| status | 홀드 상태(묶임/해제/차감완료) |
| projection_version | 마지막으로 반영된 홀드 상태 버전 |
| event_id | 원본 이벤트 식별자 |
| created_at | 홀드 생성 시각 |
| released_at | 홀드 해제/차감 시각 |

### point_records — 포인트 변동 이력

| 컬럼 | 설명 |
|---|---|
| id | 고유 번호 |
| wallet_id | 어느 지갑의 변동인지 |
| auction_id | 관련 경매(있는 경우) |
| amount | 변동 금액(양수/음수) |
| created_at | 변동 시각 |
| balance | 변동 이후 잔액 |
| transaction_type | 변동 사유(충전/환불/낙찰차감/정산/취소환불) |
| idempotency_key | 중복 반영 방지용 요청 키 |
| event_id | 원본 이벤트 식별자 |

## 위시리스트

### wishlists — 찜

| 컬럼 | 설명 |
|---|---|
| id | 고유 번호 |
| user_id | 찜한 유저 |
| item_id | 찜한 카드(`card_metadata`) |

## 알림

### notification — 알림

| 컬럼 | 설명 |
|---|---|
| id | 고유 번호 |
| user_id | 알림을 받는 유저 |
| auction_id | 관련 경매 |
| type | 알림 종류(경매등록/상회입찰/낙찰/유찰/주문완료/주문취소) |
| bid_id | 관련 입찰(상회입찰 알림일 때만 의미 있음) |
| message | 알림 문구 |
| is_read | 읽음 여부 |
| created_at | 알림 생성 시각 |

## 주문

### orders — 낙찰 후 거래

| 컬럼 | 설명 |
|---|---|
| id | 고유 번호 |
| auction_id | 낙찰된 경매 |
| buyer_id | 구매자 |
| seller_id | 판매자 |
| card_name | 거래 시점 카드 이름(스냅샷) |
| price | 거래 금액 |
| status | 거래 상태(구매확정대기/완료/취소) |
| created_at | 거래 생성 시각 |

## 인프라

### shedlock — 스케줄러 중복 실행 방지용 락

| 컬럼 | 설명 |
|---|---|
| name | 락 이름(스케줄러 식별자) |
| lock_until | 락 만료 시각 |
| locked_at | 락 획득 시각 |
| locked_by | 락을 잡은 인스턴스 |

> 이 문서는 claude의 도움을 받아 작성되었습니다.
