# 2gether Wiki

## 📌 1. Project

- [1.1 서비스 소개](Project-서비스-소개)
- [1.2 서비스 기획 배경](Project-서비스-기획-배경)
- [1.3 주요 기능](Project-주요-기능)
- [1.4 팀원 및 역할](Project-팀원-및-역할)
- [1.5 기술 스택](Project-기술-스택)

## 📐 2. Architecture

- [2.1 전체 시스템 아키텍처](Architecture-전체-시스템-아키텍처)
- [2.2 Backend Architecture](Architecture-Backend-Architecture)
- [2.5 Database ERD](Architecture-Database-ERD)
- [2.6 주요 데이터 흐름](Architecture-주요-데이터-흐름)

## ⚡ 3. 실시간 경매 시스템

- [3.1 경매 및 입찰 정책](실시간-경매-시스템-경매-및-입찰-정책)
- [3.2 입찰 동시성 처리](실시간-경매-시스템-입찰-동시성-처리)
- [3.3 Redis Lua 기반 원자적 입찰](실시간-경매-시스템-Redis-Lua-기반-원자적-입찰)
- [3.4 Wallet / Wallet Hold 처리](실시간-경매-시스템-Wallet-Wallet-Hold-처리)
- [3.5 Redis Stream 기반 데이터 영속화](실시간-경매-시스템-Redis-Stream-기반-데이터-영속화)
- [3.6 Redis → MySQL Projection](실시간-경매-시스템-Redis-MySQL-Projection)
- [3.7 Projection 장애 및 복구](실시간-경매-시스템-Projection-장애-및-복구)
- [3.8 경매 종료 및 마감 임박 처리](실시간-경매-시스템-경매-종료-및-마감-임박-처리)

## 📡 4. 실시간 통신

- [4.1 SSE 도입 이유](실시간-통신-SSE-도입-이유)
- [4.2 Auction SSE](실시간-통신-Auction-SSE)
- [4.3 Notification / Wallet SSE](실시간-통신-Notification-Wallet-SSE)
- [4.4 SSE 이벤트 계약](실시간-통신-SSE-이벤트-계약)
- [4.5 SSE 재연결 및 Backoff](실시간-통신-SSE-재연결-및-Backoff)
- [4.6 SSE Executor 구조](실시간-통신-SSE-Executor-구조)
- [4.7 Virtual Thread와 동시성 제한](실시간-통신-Virtual-Thread와-동시성-제한)

## 🧠 5. Redis Architecture

- [5.1 Redis 도입 배경](Redis-Architecture-Redis-도입-배경)
- [5.2 Redis를 실시간 상태 원장으로 사용한 이유](Redis-Architecture-실시간-상태-원장)
- [5.3 Redis Key 설계](Redis-Architecture-Redis-Key-설계)
- [5.4 Hash / ZSET / Stream 사용 전략](Redis-Architecture-자료구조-사용-전략)
- [5.5 State Seeding](Redis-Architecture-State-Seeding)
- [5.6 Cold Seed & Warm-up](Redis-Architecture-Cold-Seed-Warm-up)
- [5.7 Projection Catch-up 검증](Redis-Architecture-Projection-Catch-up-검증)
- [5.8 TTL 정책](Redis-Architecture-TTL-정책)
- [5.9 Redis 장애 및 복구 전략](Redis-Architecture-Redis-장애-및-복구-전략)
- [5.10 Redis Persistence / AOF](Redis-Architecture-Redis-Persistence-AOF)

## 🚀 6. Performance

- [6.1 부하 테스트 전략](Performance-부하-테스트-전략)
- [6.2 Redis 도입 전 Baseline](Performance-Redis-도입-전-Baseline)
- [6.3 DB Lock / Connection Pool 병목](Performance-DB-Lock-Connection-Pool-병목)
- [6.4 Bid Query Index 최적화](Performance-Bid-Query-Index-최적화)
- [6.5 Redis Cold Seed N+1 개선](Performance-Redis-Cold-Seed-N-1-개선)
- [6.6 Auction 목록 ZSET 최적화](Performance-Auction-목록-ZSET-최적화)
- [6.7 SSE 병목 분석](Performance-SSE-병목-분석)
- [6.8 Virtual Thread 성능 실험](Performance-Virtual-Thread-성능-실험)
- [6.9 최종 성능 개선 결과](Performance-최종-성능-개선-결과)

## 🔐 7. Authentication & Security

- [7.1 인증 구조 변화](Authentication-Security-인증-구조-변화)
- [7.2 JWT vs Session 비교](Authentication-Security-JWT-vs-Session)
- [7.3 Redis Session 채택](Authentication-Security-Redis-Session-채택)
- [7.4 CSRF 처리](Authentication-Security-CSRF-처리)
- [7.5 세션 절대 수명](Authentication-Security-세션-절대-수명)
- [7.6 단일 로그인](Authentication-Security-단일-로그인)
- [7.7 Multi-instance Session / SSE 종료 전파](Authentication-Security-Multi-instance-Session-SSE-종료-전파)

## 💾 8. Database & Data

- [8.1 MySQL Schema](Database-Data-MySQL-Schema)
- [8.2 주요 도메인 모델](Database-Data-주요-도메인-모델)
- [8.3 Auction / Bid](Database-Data-Auction-Bid)
- [8.4 Wallet / Wallet Hold](Database-Data-Wallet-Wallet-Hold)
- [8.5 Order](Database-Data-Order)
- [8.6 Card / Statistics](Database-Data-Card-Statistics)
- [8.7 Notification](Database-Data-Notification)
- [8.8 Index 설계](Database-Data-Index-설계)
- [8.9 Redis ↔ MySQL 정합성](Database-Data-Redis-MySQL-정합성)

## ☁️ 10. Infrastructure & Deployment

- [10.1 AWS Infrastructure](Infrastructure-Deployment-AWS-Infrastructure)
- [10.2 Public EC2 - Docker, Nginx, Backend](Infrastructure-Deployment-EC2)
- [10.3 Public EC2 - NAT](Infrastructure-Deployment-NAT)
- [10.4 Private EC2 - MySQL](Infrastructure-Deployment-Nginx)
- [10.5 Private EC2 - Redis](Infrastructure-Deployment-Nginx)
- [10.6 Public EC2 - Monitoring](Infrastructure-Deployment-Monitoring)
- [10.7 S3 / CloudFront](Infrastructure-Deployment-S3-CloudFront)
- [10.8 CI/CD](Infrastructure-Deployment-CI-CD)

## 🔥 11. Trouble Shooting

- [11.1 입찰 누적에 따른 MySQL filesort 병목](Trouble-Shooting-MySQL-filesort-병목)
- [11.2 HikariCP Connection Pool 고갈](Trouble-Shooting-HikariCP-Connection-Pool-고갈)
- [11.3 Redis Cold Seed N+1](Trouble-Shooting-Redis-Cold-Seed-N-1)
- [11.4 Redis TTL로 인한 stale state 위험](Trouble-Shooting-Redis-TTL-stale-state)
- [11.5 Redis 경매 종료 Scheduler 무한루프](Trouble-Shooting-Redis-경매-종료-Scheduler-무한루프)
- [11.6 Redis / MySQL 시간 정밀도 불일치](Trouble-Shooting-Redis-MySQL-시간-정밀도-불일치)
- [11.7 Projection 전체 정지 문제](Trouble-Shooting-Projection-전체-정지)
- [11.8 Notification Recovery Deadlock](Trouble-Shooting-Notification-Recovery-Deadlock)
- [11.9 SSE 무한 재연결](Trouble-Shooting-SSE-무한-재연결)
- [11.10 SSE CPU 병목](Trouble-Shooting-SSE-CPU-병목)
- [11.11 Redis 큰 정수 / Lua IEEE-754 문제](Trouble-Shooting-Redis-Lua-IEEE-754)

## 📊 12. Monitoring & Operations

- [12.1 Prometheus Metrics](Monitoring-Operations-Prometheus-Metrics)
- [12.2 Grafana Dashboard](Monitoring-Operations-Grafana-Dashboard)
- [12.3 SSE Connection Metrics](Monitoring-Operations-SSE-Connection-Metrics)
- [12.4 Redis Metrics](Monitoring-Operations-Redis-Metrics)
- [12.5 Projection Monitoring](Monitoring-Operations-Projection-Monitoring)
- [12.6 Admin Recovery 기능](Monitoring-Operations-Admin-Recovery)

## 📚 13. Development

- [13.1 Git Branch 전략](Development-Git-Branch-전략)
- [13.2 Issue / PR Convention](Development-Issue-PR-Convention)
- [13.4 Backend 개발 환경](Development-Backend-개발-환경)
- [13.5 Frontend 개발 환경](Development-Frontend-개발-환경)
- [13.6 Local 실행 방법](Development-Local-실행-방법)

## 📝 14. 데일리스크럼 & 회고

- [14.1 기술 선택의 변화](데일리스크럼-회고-기술-선택의-변화)
- [14.2 데일리스크럼](데일리스크럼-회고-데일리스크럼)
- [14.3 잘한 점](데일리스크럼-회고-잘한-점)
- [14.4 아쉬운 점](데일리스크럼-회고-아쉬운-점)
- [14.5 추가 개선 사항](데일리스크럼-회고-추가-개선-사항)
- [14.6 팀 회고](데일리스크럼-회고-팀-회고)

## 📝 15. 회의록

- [회의록 1](회의록-1)
- [회의록 2](회의록-2)
- [회의록 3](회의록-3)