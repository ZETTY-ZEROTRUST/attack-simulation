# 공개 사고 사례와 ZETTY 관측 신호

공개 조사 자료는 방어 관측 항목을 고르는 근거로 사용했다. 실제 기관의 원본 이벤트와 ZETTY의 개발 로그 및 합성 자료를 구분한다.

| 시나리오 | 공식 조사 또는 기술 보고에서 확인한 내용 | ZETTY에 반영한 관측 |
| --- | --- | --- |
| [S1](../scenarios/s1/README.md) | 개인정보보호위원회는 워크넷과 한국장학재단에서 대규모 로그인 시도와 일부 성공을 확인했다. | 로그인 실패율과 성공 후 세션의 조회 집중을 구분해 본다. 기관별 규모나 성공률을 ZETTY의 탐지 임계값으로 사용하지 않는다. |
| [S2](../scenarios/s2/README.md) | 개인정보보호위원회의 전북대·이화여대 조사에서는 학사정보 접근 통제 문제가 확인됐다. 이화여대에서는 세션 주체와 다른 대상 정보의 조회가 가능했다. | ZETTY는 소유권 검사와 404 거부, 반복 상세 요청과 가명 대상의 다양성을 관측한다. 로그만으로 대상의 존재 여부나 소유권을 추정하기 어렵다. |
| [S3](../scenarios/s3/README.md) | 개인정보보호위원회는 공무원연금공단의 접근권한 관리와 접속기록 점검이 미흡했다고 판단했다. 신한은행의 유출 고객 지원 안내는 개인·신용정보를 보호해야 하는 업무 배경을 보여준다. | ADMIN 인가가 성공한 뒤에도 보호정보의 집중 조회를 관제한다. 신한은행 공지에서 접근 경로나 내부자 여부를 확정할 수는 없다. |
| [S4](../scenarios/s4/README.md) | Microsoft는 금융 분야의 실제 사고에서 취득된 세션 정보의 재사용을 보고했다. | 세션 단위 네트워크 관측의 필요성을 참고했다. ZETTY는 주소 종류 수의 합성 입력을 평가했으며, 사고에서 사용된 세션 재사용이나 주소 변경 방식의 재현과는 구분한다. |

## 출처

- S1 · [개인정보보호위원회, 한국고용정보원·한국장학재단 조사](https://pipc.go.kr/np/cop/bbs/selectBoardArticle.do?bbsId=BS074&nttId=9874)
- S2 · [개인정보보호위원회, 전북대·이화여대 개인정보 유출 조사](https://pipc.go.kr/np/cop/bbs/selectBoardArticle.do?bbsId=BS074&nttId=11273)
- S3 · [개인정보보호위원회, 공무원연금공단 등 조사](https://pipc.go.kr/np/cop/bbs/selectBoardArticle.do?bbsId=BS074&nttId=11923) · [신한은행, 개인·신용정보 유출 피해 고객 지원 안내](https://www.shinhan.com/hpe/index.jsp?NOTC_SEQ=12367&cr=902301000000)
- S4 · [Microsoft Security, 세션 재사용이 관측된 금융 분야 사고](https://www.microsoft.com/en-us/security/blog/2023/06/08/detecting-and-mitigating-a-multi-stage-aitm-phishing-and-bec-campaign/)
