# ZETTY 정책금융 보안 관측 시나리오

정책 주택대출 신청정보 조회 환경에서 로그인 이상, 객체 인가, 특권 접근, 세션 주소 신호를 관측한다. 공개 사고 조사와 기술 보고서를 참고해 비교할 행동, 로그 필드, 정상 대조군을 설계했다. 평가에는 개발 로그의 집계와 합성 입력을 사용한다.

![ZETTY 시나리오 관측 흐름](docs/architecture/observation-flow.png)

## 네 가지 관측 시나리오

| 시나리오 | 관측하는 행동 | 비교할 정상 상황 |
| --- | --- | --- |
| [S1 · 로그인과 조회 집중](scenarios/s1/README.md) | 로그인 실패 문맥과 성공 세션에 이어지는 짧은 시간의 조회 집중 | 비밀번호 오입력 후 로그인, 본인 신청서 재확인 |
| [S2 · 객체 인가와 반복 404](scenarios/s2/README.md) | 같은 세션의 반복 상세 404와 서로 다른 가명 대상 수 | 계정 전환 뒤 오래된 링크 또는 이전 탭 접근 |
| [S3 · ADMIN 보호정보 조회 집중](scenarios/s3/README.md) | 인가된 ADMIN의 보호정보 조회 횟수와 대상 다양성 | 단건 검토, 합성 신청서의 정상적인 연속 심사 |
| [S4 · 동일 세션의 주소 주장값 변화](scenarios/s4/README.md) | 세션 안의 관측 상대 주소와 클라이언트 주장값 종류 수 | 주소가 일정한 이용이나 정상적인 네트워크 전환 가능성 |

[공개 사고와 관측 설계의 연결](docs/incident-references.md)에 각 사례에서 확인된 사실과 ZETTY에서 검증할 수 있는 범위를 정리했다. [PlantUML 목차](docs/architecture/README.md)에서 개별 시나리오의 판정 흐름을 볼 수 있다.

## 로그가 연결되는 방식

Nginx 접근 로그와 Spring 보안 로그는 Backend가 응답에 발급한 `request_id`로 대조한다. 하나의 요청에서 `HTTP_ACCESS`와 `LOGIN` 또는 `ACCESS_DENIED`가 모두 기록될 수 있다. 요청 횟수는 `HTTP_ACCESS`만 센다.

| 필드 | 의미 |
| --- | --- |
| `request_id`, `edge_request_id` | Backend 요청 ID와 Nginx 자체 요청 ID. Backend 응답 ID가 없는 접근에서는 Nginx ID로 추적한다. |
| `eventId`, `auditSessionKey` | 개별 보안 이벤트 ID와 로그인마다 생성한 분석용 세션 키. 분석 단위는 인증 쿠키와 분리한다. |
| `loginKey`, `actorRole` | 시도한 이메일의 가명 키와 인증 주체의 역할. 가명 키가 일치해도 동일한 사람이 행동했다는 사실까지 확인할 수는 없다. |
| `resourceKey`, `uriPattern`, `status` | 가명 대상, 경로 템플릿, 서버 응답. 경로 템플릿은 대상 UUID가 바뀌어도 같을 수 있다. |
| `peer_ip`, `forwarded_claim` | Nginx가 본 직접 연결 상대와 클라이언트의 주소 주장값. Docker 경유 주소는 원래 브라우저 주소와 다를 수 있다. |

Alloy가 보안 로그를 Loki에 적재하면 UBA는 Backend `security` 스트림을 WebSocket으로 구독한다. 주소 관련 값은 Backend가 남긴 `observedPeerIp`와 `forwardedClaim`의 가명 키에서 종류 수를 계산한다. Nginx의 별도 접근 스트림을 UBA가 직접 조인하는 기능은 현재 경로에 포함되지 않는다.

## 평가 결과의 범위

프롬프트 비교에서는 개발 로그를 재집계한 **7개 입력**과 **S4 합성 집계 1개**를 네 가지 프롬프트에 적용해 Jev 응답 32건을 기록했다. S1은 선행 로그인 실패 전체가 아닌 집중 조회 신호만 평가했다. S4 결과는 합성 주장값에 대한 판정이며, 실제 세션 재사용이나 출발지 변경의 탐지 성능은 별도로 검증해야 한다.

인가 검증, 로그 수집 확인, 모델 판정 정확도는 각각 다른 증거를 필요로 한다. 조회 404는 잘못된 링크에서도 발생할 수 있고, HTTP 200은 서버가 성공 응답을 보냈다는 관측값이다. 모델에는 가명 대상의 개수, 역할, 요청 횟수 등 필요한 집계만 전달하고 정답 라벨과 사용자 식별값은 평가 쪽에 보관한다.

[Backend 로그 규격](https://github.com/ZETTY-ZEROTRUST/backend/blob/develop/docs/audit-event-design.md) · [인프라 로그 수집](https://github.com/ZETTY-ZEROTRUST/zero-trust-architecture/blob/develop/docs/local-runtime-design.md) · [UBA 프롬프트 평가](https://github.com/ZETTY-ZEROTRUST/uba-analyzer/blob/develop/docs/prompt-sensitivity-evaluation.md)
