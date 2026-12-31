# S2 · 객체 인가와 상세 조회의 반복 404

![S2 관측 흐름](../../docs/architecture/s2-object-access-observation.png)

[전북대·이화여대에 대한 개인정보보호위원회 조사](https://pipc.go.kr/np/cop/bbs/selectBoardArticle.do?bbsId=BS074&nttId=11273)를 참고해, 인증된 세션의 소유권 검사와 반복 접근 거부가 관측되는지 확인한다.

- **관측 신호**는 세션별 상세 `HTTP_ACCESS`의 404 수와 서로 다른 `resourceKey`의 개수다.
- **정상 대조**는 계정 전환 후 이전 탭이나 오래된 링크에서 단발성 404가 발생하는 경우다.
- **평가 범위**는 개발 로그의 반복 상세 404 집계다. Backend는 타인 소유와 미존재를 모두 404로 응답하므로 로그만으로 어느 경우인지 확정할 수 없다.

[사고와 관측 근거](../../docs/incident-references.md) · [Backend 조회 계약](https://github.com/ZETTY-ZEROTRUST/backend/blob/develop/docs/policy-finance-domain.md)
