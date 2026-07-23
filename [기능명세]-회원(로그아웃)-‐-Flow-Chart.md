```mermaid
flowchart TD
    A([로그인 상태]) --> B[로그아웃 요청]
    B --> C[세션 만료 처리]
    C --> D([로그아웃 완료])
```