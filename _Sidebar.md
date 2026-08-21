# 2gether Wiki

## 📌 1. Project

- [1.1 서비스 소개](1.1-Project-서비스-소개)
- [1.2 서비스 기획 배경](1.2-Project-서비스-기획-배경)
- [1.3 기획서](1.3-Project-기획서)
- [1.4 주요 기능](1.4-Project-주요-기능)
- [1.5 팀원 및 역할](1.5-Project-팀원-및-역할)
- [1.6 기술 스택](1.6-Project-기술-스택)

## 📐 2. Architecture

- [2.1 전체 시스템 아키텍처](Architecture-전체-시스템-아키텍처)
- [2.2 Backend Architecture](Architecture-Backend-Architecture)
- [2.3 Database ERD](2.5-Architecture-Database-ERD)
- [2.4 주요 데이터 흐름](2.6-Architecture-주요-데이터-흐름)

## ⚡ 3. 실시간 경매 시스템

- [3.1 경매 및 입찰 정책](실시간-경매-시스템-경매-및-입찰-정책)
- [3.2 입찰 동시성 처리](실시간-경매-시스템-입찰-동시성-처리)
- [3.3 Redis Lua 기반 원자적 입찰](실시간-경매-시스템-Redis-Lua-기반-원자적-입찰)
- [3.4 Wallet / Wallet Hold 처리](실시간-경매-시스템-Wallet-Wallet-Hold-처리)
- [3.5 Redis Stream 기반 데이터 영속화 및 Projection](실시간-경매-시스템-Redis-Stream-기반-데이터-영속화)
- [3.6 Projection 장애 및 복구](실시간-경매-시스템-Projection-장애-및-복구)
- [3.7 경매 종료 및 마감 임박 처리](실시간-경매-시스템-경매-종료-및-마감-임박-처리)

## 📡 4. 실시간 통신

- [4.1 SSE 도입 이유](4.1-실시간-통신-SSE-도입-이유)
- [4.2 Auction SSE](4.2-실시간-통신-Auction-SSE)
- [4.3 Notification / Wallet SSE](4.3-실시간-통신-Notification-Wallet-SSE)
- [4.4 SSE 이벤트 계약](4.4-실시간-통신-SSE-이벤트-계약)
- [4.5 SSE 재연결 및 Backoff](4.5-실시간-통신-SSE-재연결-및-Backoff)
- [4.6 SSE Executor 구조](4.6-실시간-통신-SSE-Executor-구조)
- [4.7 Virtual Thread와 동시성 제한](4.7-실시간-통신-Virtual-Thread와-동시성-제한)
- [4.8 SSE 이벤트 순서·중복·유실처리·느린 구독자](4.8-실시간-통신-SSE-이벤트-순서·중복·유실처리·느린-구독자)
- [4.9 멀티 인스턴스 릴레이 - Redis Pub/Sub](4.9-실시간-통신-멀티-인스턴스-릴레이-Redis-Pub-Sub)

## 🧠 5. Redis Architecture

- [5.1 Redis 도입 배경 - 실시간 상태 원장으로 사용한 이유](5.1-Redis-도입-배경-실시간-상태-원장으로-사용한-이유)
- [5.2 Redis Key 설계](5.2-Redis-Key-설계)
- [5.3 Hash, ZSET, Stream 사용 전략](5.3-Hash-ZSET-Stream-사용-전략)
- [5.4 Redis 상태 초기화](5.4-Redis-상태-초기화)
- [5.5 Redis 비어 있을 때 상태 복원 & Redis 상태 사전 적재](5.5-Redis-비어-있을-때-상태-복원-&-Redis-상태-사전-적재)
- [5.6 Redis Stream → DB 반영과 누락 복구](5.6-Redis-Stream-DB-반영과-누락-복구)
- [5.7 TTL 정책](5.7-TTL-정책)
- [5.8 Redis 장애 및 복구 전략](5.8-Redis-장애-및-복구-전략)
- [5.9 Redis Data Structure](5.9-Redis-Data-Structure)

## 🚀 6. Performance

- [6.1 부하 테스트 전략](6.1-부하-테스트-전략)
- [6.2 초기 부하 테스트와 Baseline 수립](6.2-초기-부하-테스트와-Baseline-수립)
- [6.3 병목 분리 — SSE / DB Lock / Connection Pool](6.3-병목-분리-SSE-DB-Lock-Connection-Pool)
- [6.4 SSE Fan-out 병목과 개선](6.4-SSE-Fan-out-병목과-개선)
- [6.5 JVM Memory / Swap / GC 병목](6.5-JVM-Memory-Swap-GC-병목)
- [6.6 Redis 기반 입찰 처리 전환](6.6-Redis-기반-입찰-처리-전환)
- [6.7 Redis Read Path 최적화](6.7-Redis-Read-Path-최적화)
- [6.8 9차 최종 부하 테스트](6.8-9차-최종-부하-테스트)
- [6.9 성능 개선 결과 (9~12차)](6.9-최종-성능-개선-결과)
- [6.10 10차 — SSE 병합 검증과 프로젝션 컨슈머 병목 발견](6.10-10차-알림·지갑-SSE-병합-검증과-프로젝션-컨슈머-병목-발견)
- [6.11 11차 — 프로젝션 컨슈머 병목 재현, bid-context 503 해소](6.11-11차-프로젝션-컨슈머-병목-재현과-bid-context-503-스톰-해소)
- [6.12 12차 — 클라이언트 측 스테이지별 breakdown](6.12-12차-클라이언트-측-스테이지별-breakdown)

## 🔐 7. Authentication & Security

- [7.1 인증 구조 변화](7.1-인증-구조-변화)
- [7.2 JWT vs Session 비교](7.2-JWT-vs-Session)
- [7.3 Redis Session 채택](7.3-Redis-Session-채택)
- [7.4 CSRF 처리](7.4-CSRF-처리)
- [7.5 세션 절대 수명](7.5-세션-절대-수명)
- [7.6 단일 로그인](7.6-단일-로그인)
- [7.7 Multi-instance Session / SSE 종료 전파](7.7-Multi-instance-Session-SSE-종료-전파)

## 💾 8. Database & Data

- [8.1 MySQL Schema](8.1-Database-Data-MySQL-Schema)
- [8.2 주요 도메인 모델](8.2-Database-Data-주요-도메인-모델)
- [8.3 Auction / Bid](8.3-Database-Data-Auction-Bid)
- [8.4 Wallet / Wallet Hold](8.4-Database-Data-Wallet-Wallet-Hold)
- [8.5 Order](8.5-Database-Data-Order)
- [8.6 Card / Statistics](8.6-Database-Data-Card-Statistics)
- [8.7 Notification](8.7-Database-Data-Notification)
- [8.8 Index 설계](8.8-Database-Data-Index-설계)
- [8.9 Redis ↔ MySQL 정합성](8.9-Database-Data-Redis-MySQL-정합성)

## ☁️ 9. Infrastructure & Deployment

- [9.1 AWS Infrastructure](9.1-AWS-Infrastructure)
- [9.2 Public EC2 - Docker, Nginx, Backend](9.2-Public-EC2-Docker-Nginx-Backend)
- [9.3 Public EC2 - NAT](9.3-Public-EC2-NAT)
- [9.4 Private EC2 - MySQL](9.4-Private-EC2-MySQL)
- [9.5 Private EC2 - Redis](9.5-Private-EC2-Redis)
- [9.6 Public EC2 - Monitoring](9.6-Public-EC2-Monitoring)
- [9.7 S3 / CloudFront](9.7-S3-CloudFront)
- [9.8 CI/CD](9.8-CI-CD)

## 🔥 10. Trouble Shooting

- [10.1 입찰 누적에 따른 MySQL filesort 병목](10.1-Trouble-Shooting-MySQL-filesort-병목)
- [10.2 HikariCP Connection Pool 고갈](10.2-Trouble-Shooting-HikariCP-Connection-Pool-고갈)
- [10.3 Redis Cold Seed N+1](10.3-Trouble-Shooting-Redis-Cold-Seed-N-1)
- [10.4 Redis TTL로 인한 stale state 위험](10.4-Trouble-Shooting-Redis-TTL-stale-state)
- [10.5 Redis 경매 종료 Scheduler 무한루프](10.5-Trouble-Shooting-Redis-경매-종료-Scheduler-무한루프)
- [10.6 Redis / MySQL 시간 정밀도 불일치](10.6-Trouble-Shooting-Redis-MySQL-시간-정밀도-불일치)
- [10.7 Projection 전체 정지 문제](10.7-Trouble-Shooting-Projection-전체-정지)
- [10.8 Notification Recovery Deadlock](10.8-Trouble-Shooting-Notification-Recovery-Deadlock)
- [10.9 SSE 무한 재연결](10.9-Trouble-Shooting-SSE-무한-재연결)
- [10.10 SSE CPU 병목](10.10-Trouble-Shooting-SSE-CPU-병목)
- [10.11 Redis 큰 정수 / Lua IEEE-754 문제](10.11-Trouble-Shooting-Redis-Lua-IEEE-754)
- [10.12 SSE 느린 구독자로 인한 가상 스레드 캡 잠식](10.12-Trouble-Shooting-SSE-느린-구독자로-인한-가상-스레드-캡-잠식)

## 📊 11. Monitoring & Operations

- [11.1 Prometheus Metrics](Monitoring-Operations-Prometheus-Metrics)
- [11.2 Grafana Dashboard](Monitoring-Operations-Grafana-Dashboard)
- [11.3 SSE Connection Metrics](Monitoring-Operations-SSE-Connection-Metrics)
- [11.4 Redis Metrics](Monitoring-Operations-Redis-Metrics)
- [11.5 Projection Monitoring](Monitoring-Operations-Projection-Monitoring)
- [11.6 Admin Recovery 기능](Monitoring-Operations-Admin-Recovery)

## 📚 12. Development

- [12.1 Git Branch 전략](12.1-Git-Branch-전략)
- [12.2 Issue / PR Convention](12.2-Issue-PR-Convention)
- [12.3 Backend 개발 환경](12.3-Backend-개발-환경)
- [12.4 Frontend 개발 환경](12.4-Frontend-개발-환경)
- [12.5 Local 실행 방법](12.5-Local-실행-방법)

## 📝 13. 데일리스크럼 & 회고

<details>
<summary>13.1 데일리스크럼</summary>

- [2026.07.21](%5B데일리스크럼%5D-2026%E2%80%9007%E2%80%9021)
- [2026.07.22](%5B데일리스크럼%5D-2026%E2%80%9007%E2%80%9022)
- [2026.07.23](%5B데일리스크럼%5D-2026%E2%80%9007%E2%80%9023)
- [2026.07.24](%5B데일리스크럼%5D-2026%E2%80%9007%E2%80%9024)
- [2026.07.27](%5B데일리스크럼%5D-2026%E2%80%9007%E2%80%9027)
- [2026.07.28](%5B데일리스크럼%5D-2026%E2%80%9007%E2%80%9028)
- [2026.07.29](%5B데일리스크럼%5D-2026%E2%80%9007%E2%80%9029)
- [2026.07.30](%5B데일리스크럼%5D-2026%E2%80%9007%E2%80%9030)
- [2026.07.31](%5B데일리스크럼%5D-2026%E2%80%9007%E2%80%9031)
- [2026.08.03](%5B데일리스크럼%5D-2026%E2%80%9008%E2%80%9003)
- [2026.08.04](%5B데일리스크럼%5D-2026%E2%80%9008%E2%80%9004)
- [2026.08.05](%5B데일리스크럼%5D-2026%E2%80%9008%E2%80%9005)
- [2026.08.06](%5B데일리스크럼%5D-2026%E2%80%9008%E2%80%9006)
- [2026.08.07](%5B데일리스크럼%5D-2026%E2%80%9008%E2%80%9007)
- [2026.08.10](%5B데일리스크럼%5D-2026%E2%80%9008%E2%80%9010)
- [2026.08.11](%5B데일리스크럼%5D-2026%E2%80%9008%E2%80%9011)
- [2026.08.12](%5B데일리스크럼%5D-2026%E2%80%9008%E2%80%9012)
- [2026.08.13](%5B데일리스크럼%5D-2026%E2%80%9008%E2%80%9013)
- [2026.08.14](%5B데일리스크럼%5D-2026%E2%80%9008%E2%80%9014)

</details>

<details>
<summary>13.2 데일리 회고</summary>

- [2026.07.20](%5B26.07.20%5D-%E2%80%90-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%ED%9A%8C%EA%B3%A0)
- [2026.07.21](%5B26.07.21%5D-%E2%80%90-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%ED%9A%8C%EA%B3%A0)
- [2026.07.22](%5B26.07.22%5D-%E2%80%90-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%ED%9A%8C%EA%B3%A0)
- [2026.07.23](%5B26.07.23%5D-%E2%80%90-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%ED%9A%8C%EA%B3%A0)
- [2026.07.24](%5B26.07.24%5D-%E2%80%90-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%ED%9A%8C%EA%B3%A0)
- [2026.07.27](%5B26.07.27%5D-%E2%80%90-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%ED%9A%8C%EA%B3%A0)
- [2026.07.28](%5B26.07.28%5D-%E2%80%90-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%ED%9A%8C%EA%B3%A0)
- [2026.07.29](%5B26.07.29%5D-%E2%80%90-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%ED%9A%8C%EA%B3%A0)
- [2026.07.30](%5B26.07.30%5D-%E2%80%90-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%ED%9A%8C%EA%B3%A0)
- [2026.07.31](%5B26.07.31%5D-%E2%80%90-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%ED%9A%8C%EA%B3%A0)
- [2026.08.03](%5B26.08.03%5D-%E2%80%90-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%ED%9A%8C%EA%B3%A0)
- [2026.08.04](%5B26.08.04%5D-%E2%80%90-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%ED%9A%8C%EA%B3%A0)
- [2026.08.05](%5B26.08.05%5D-%E2%80%90-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%ED%9A%8C%EA%B3%A0)
- [2026.08.06](%5B26.08.06%5D-%E2%80%90-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%ED%9A%8C%EA%B3%A0)
- [2026.08.07](%5B26.08.07%5D-%E2%80%90-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%ED%9A%8C%EA%B3%A0)
- [2026.08.10](%5B26.08.10%5D-%E2%80%90-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%ED%9A%8C%EA%B3%A0)
- [2026.08.11](%5B26.08.11%5D-%E2%80%90-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%ED%9A%8C%EA%B3%A0)
- [2026.08.12](%5B26.08.12%5D-%E2%80%90-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%ED%9A%8C%EA%B3%A0)
- [2026.08.13](%5B26.08.13%5D-%E2%80%90-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%ED%9A%8C%EA%B3%A0)
- [2026.08.14](%5B26.08.14%5D-%E2%80%90-%EB%8D%B0%EC%9D%BC%EB%A6%AC-%ED%9A%8C%EA%B3%A0)

</details>

## 📝 14. 회의록

- [회의록 1](회의록-1)
- [회의록 2](회의록-2)
- [회의록 3](회의록-3)
