# S1 · 로그인 이상 신호와 성공 세션의 집중 조회

![S1 관측 흐름](../../docs/architecture/s1-login-observation.png)

[워크넷·한국장학재단에 대한 개인정보보호위원회 조사](https://pipc.go.kr/np/cop/bbs/selectBoardArticle.do?bbsId=BS074&nttId=9874)를 참고해 인증 실패와 로그인 이후 조회를 각각 관측한다.

- **관측 신호**는 로그인 성공·실패, `loginKey`로 연결할 수 있는 선행 실패 문맥, 성공 시 발급된 `auditSessionKey`에 속하는 조회 횟수다.
- **정상 대조**는 비밀번호 오입력 후 정상 로그인하거나 동일 신청서를 다시 확인하는 경우다.
- **평가 범위**는 사전 실패와 동일 계정의 연결을 확인하지 못한 기존 로그의 5초 집중 조회 집계다. 성공 응답이나 가명 키 일치만으로 계정 탈취 또는 동일 행위자를 확정할 수는 없다.

[사고와 관측 근거](../../docs/incident-references.md) · [프롬프트 평가 보고서](https://github.com/ZETTY-ZEROTRUST/uba-analyzer/blob/develop/docs/prompt-sensitivity-evaluation.md)
