`backend/src/main/resources/schema.sql` 기준 전체 ERD다.

<img alt="schema" src="https://github.com/user-attachments/assets/feaa7e80-16a9-47b3-9c75-b96b57c60727" />

도메인별 테이블 상세, ID 타입 정책, Redis 프로젝션 연동 컬럼은 [8.1 MySQL Schema](8.1-Database-Data-MySQL-Schema) 참고. 도메인 경계를 넘는 참조가 FK인지 아닌지(예: `notification`은 FK 없이 정수 컬럼만, `wishlists`/`auctions`는 `card_metadata`에 FK)는 [8.2 주요 도메인 모델](8.2-Database-Data-주요-도메인-모델) 참고.
