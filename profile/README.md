# ZETTY — 정책금융 신청정보 접근 통제·AI 행동 분석

합성 정책 주택대출 신청정보의 서버 세션 인증과 객체 인가를 집행하고, 감사 기록을 TypeSafe Jev 기반 행동 분석과 초동보고서로 연결하는 프로젝트다. 기본·금융·우대자격 정보 조회로 범위를 제한한다.

> 2026-11-29 목표 설계. backend 실행·Clock·파일 로그 기초와 User 작성 단계이며 정책금융 업무·인증·감사·PostgreSQL·UBA 연동은 구현 전이다.

```text
브라우저 → Nginx → backend 하나
                   ├─ Redis 세션
                   ├─ PostgreSQL 업무·감사 기록
                   ├─ 일반 로그 파일
                   └─ HTTP 전달 → uba-analyzer → Jev → 보고서
```

## 두 시나리오

- 유효 계정 악용 후 신청정보 수집 의심: MITRE T1078, T1213/DET0413 관측 참고. 상담 전 집중 확인·본인 신청 비교·탭 새로고침과 비교한다.
- 타인 신청서 반복 접근 시도: OWASP API1:2023/A01:2025/WSTG-ATHZ-04. 소유권 검사를 유지하고 계정 전환 후 오래된 탭·탭 복원·링크 재시도와 비교한다.

정상 대조군은 업무에 맞춘 로컬 설계다. 빠른 정상/느린 공격과 유사 요청량·거부 횟수를 포함한다. 실제 개인정보 대신 합성 데이터를 사용하고 소득·장애 여부·식별값 원문은 로그/AI 입력에서 제외한다. 차단된 시도는 유출 성공이 아니다.

[MITRE T1078](https://attack.mitre.org/techniques/T1078/) · [T1213/DET0413](https://attack.mitre.org/detectionstrategies/DET0413/) · [OWASP API1](https://api-security.owasp.org/editions/2023/en/0xa1-broken-object-level-authorization/) · [A01](https://top10.owasp.org/2025/A01_2025-Broken_Access_Control/) · [WSTG-ATHZ-04](https://github.com/OWASP/wstg/blob/v4.2/document/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References.md)

관측이 실제 신원이나 유출을 증명하는 범위를 넘어서 해석하지 않는다. 필수 기록 누락·모델 호출 실패는 미평가로 기록한다. 모델을 직접 학습하지 않는다.

## 저장소와 역할

| 저장소 | 목표 책임 |
|---|---|
| [backend](https://github.com/ZETTY-ZEROTRUST/backend) | 하나의 Spring Boot 앱: 세션 인증·인가·업무·감사 저장·전달 |
| [attack-simulation](https://github.com/ZETTY-ZEROTRUST/attack-simulation) | 합성 계정·신청서를 사용하는 두 시나리오와 정상 대조군 |
| [zero-trust-architecture](https://github.com/ZETTY-ZEROTRUST/zero-trust-architecture) | Nginx·앱·PostgreSQL·Redis의 로컬 통신·저장·권한 설계 |
| [log-pipeline](https://github.com/ZETTY-ZEROTRUST/log-pipeline) | 독립 런타임 역할 종료. 전달은 backend, 집계는 UBA가 담당 |

uba-analyzer는 현재 로컬 설계 디렉토리이며 별도 Git 저장소가 아직 없다. 원격 주소를 임의로 만들지 않는다. 보고서는 UBA 전용 PostgreSQL에 저장하고 우선 로컬 열람을 제안한다. Slack 자동화와 자동 계정 차단은 최소 구현 범위에 포함하지 않는다.

모듈 구성·세션 로그인·신청서 인가·감사 저장·UBA 전달·AI 보고서를 단계별로 함께 구현하고 실제 동작을 확인할 예정이다. 기존 구성의 실측을 새 구조의 성능으로 제시하지 않는다.
