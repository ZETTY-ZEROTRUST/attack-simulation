# ZETTY 시나리오와 관측 경계

이 저장소의 현재 사안은 서버 세션을 사용하는 Java Backend와 별도 Java UBA Worker의 방어 관측이다. [README](../../README.md), [공개 사고 근거](../../docs/incident-references.md), [PlantUML 관측 흐름](../../docs/architecture/README.md)을 기준으로 시나리오와 평가 범위를 확인한다.

## 네 가지 시나리오

| ID | 관측 항목 | 정상 대조 |
| --- | --- | --- |
| S1 | 로그인 실패 문맥과 성공 세션의 집중 조회 | 오입력 후 로그인과 본인 신청서 재확인 |
| S2 | 반복 상세 404와 가명 대상 다양성 | 오래된 링크의 단발 조회 |
| S3 | ADMIN의 보호정보 접근 집중 | 단건과 정당한 연속 심사 |
| S4 | 한 세션 안에서 본 주소 종류 수 | 일정한 주소나 정상 네트워크 전환 |

기관이 확인한 사고 사실, ZETTY의 합성 대조, 개발 로그에서 확인된 집계값을 나눠 기록한다. 404로 대상의 존재나 소유권을 추정하기 어렵고, 200은 유출 건수와 직접 대응하지 않는다. 직접 연결 주소와 전달 헤더의 주장값은 각각 기록한다.

## 현재 데이터 흐름

Backend는 인증·인가와 업무 PostgreSQL·Redis 세션을 소유한다. Nginx 접근 로그와 Backend 보안 로그를 Alloy가 Loki에 적재한다. Backend의 응답 요청 ID는 두 로그를 비교하는 데 사용한다. UBA는 Backend `security` 스트림을 WebSocket으로 구독하고 별도 PostgreSQL에 작업·입력 참조·판정 이력을 저장한다. 의심 판정은 커밋 후 WARN을 기록하며 Grafana에서 검토한다.

요청 수는 `HTTP_ACCESS`로 세고 `eventId`와 `auditSessionKey`를 요청 ID와 구분한다. 모델에는 가명 대상 수 등 최소 집계값과 판정 질문을 사용한다. 원본 인증정보·개인 식별정보·정답 라벨은 평가 쪽에 보관한다.

## 검증과 작업 범위

고정 입력 재평가, 정상 요청의 관측 경로, Grafana 알림, 실제 공격 재현은 서로 다른 증거를 요구한다. 관측 문서 수정은 링크·렌더링·현재 설정의 대조로 검증한다. 소스, Compose, DB, 원본 로그와 로컬 계정을 보존하고, 서비스·외부 API 실행과 Git 작업은 요청 범위에 맞춘다.

실행 책임은 [Backend](https://github.com/ZETTY-ZEROTRUST/backend/tree/develop), [UBA Analyzer](https://github.com/ZETTY-ZEROTRUST/uba-analyzer/tree/develop), [인프라](https://github.com/ZETTY-ZEROTRUST/zero-trust-architecture/tree/develop)의 실제 체크아웃과 문서를 기준으로 한다.
