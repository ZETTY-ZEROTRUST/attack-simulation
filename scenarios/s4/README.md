# S4 · 동일 분석 세션의 주소 주장값 변화

![S4 관측 흐름](../../docs/architecture/s4-network-claim-observation.png)

[Microsoft의 세션 재사용 사고 보고](https://www.microsoft.com/en-us/security/blog/2023/06/08/detecting-and-mitigating-a-multi-stage-aitm-phishing-and-bec-campaign/)는 인증 후에도 세션 단위 관측이 필요한 배경이다.

- **관측 신호**는 세션 안의 서로 다른 `observedPeerKey`와 `forwardedClaimKey` 수다. Nginx의 `peer_ip`는 직접 연결 상대 주소이고, `forwarded_claim`은 클라이언트의 주장이다. UBA는 별도 Nginx 스트림을 조인하지 않고 Backend 보안 로그의 두 가명 키를 집계한다.
- **정상 대조**는 주소가 일정한 이용이다. 모바일 접속 변경 같은 정상 상황에서도 네트워크 관측값은 달라질 수 있다.
- **평가 범위**는 주소 주장값 종류 수를 채운 합성 입력에 대한 Jev 판정이다. 실제 연결 출발지 전환과 탈취 세션 재사용의 탐지 성능은 후속 검증 대상이다.

[사고와 관측 근거](../../docs/incident-references.md) · [UBA 입력과 평가 범위](https://github.com/ZETTY-ZEROTRUST/uba-analyzer/blob/develop/docs/prompt-sensitivity-evaluation.md)
