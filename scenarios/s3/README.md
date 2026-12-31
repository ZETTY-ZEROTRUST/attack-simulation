# S3 · ADMIN의 보호정보 조회 집중

![S3 관측 흐름](../../docs/architecture/s3-privileged-access-observation.png)

[공무원연금공단에 관한 개인정보보호위원회 조사](https://pipc.go.kr/np/cop/bbs/selectBoardArticle.do?bbsId=BS074&nttId=11923)의 접근권한·접속기록 관리 지적과 [신한은행의 고객 지원 안내](https://www.shinhan.com/hpe/index.jsp?NOTC_SEQ=12367&cr=902301000000)를 보호정보 관측의 참고 자료로 사용한다.

- **관측 신호**는 역할이 ADMIN인 세션의 보호정보 경로 조회 횟수, 성공 응답 수, 서로 다른 가명 대상 수다.
- **정상 대조**에는 단건 보호정보 확인과 정상적인 연속 심사를 둔다. 고빈도의 정상 업무는 추후 비교 자료가 더 필요하다.
- **평가 범위**는 개발 로그에서 재구성한 집중 조회 구간이다. 인가된 성공 응답도 반환 필드의 양이나 개인의 의도, 유출 건수를 입증하지 않는다.

[사고와 관측 근거](../../docs/incident-references.md) · [Backend 보호정보 계약](https://github.com/ZETTY-ZEROTRUST/backend/blob/develop/docs/policy-finance-domain.md)
