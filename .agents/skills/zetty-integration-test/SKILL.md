---
name: zetty-integration-test
description: "ZETTY의 승인된 로컬 방어 통합 검증을 준비하고 실행 결과를 보고한다."
---

# 로컬 방어 통합 검증

[시나리오 README](../../../README.md)와 [현재 구조 기준](../../references/system-design.md)을 읽는다. 단일 정상 요청의 Nginx·Backend·Loki 연결을 확인할 때 [인프라의 Compose 검증 절차](https://github.com/ZETTY-ZEROTRUST/zero-trust-architecture/blob/develop/compose/README.md)를 따른다. 인가 및 PostgreSQL 검증은 Backend, 수집·판정 계약은 UBA의 실제 테스트를 사용한다.

1. 실제 검증 대상, 로컬 주소와 의존 서비스, 예상 결과를 현재 파일에서 확인한다.
2. 해당 테스트를 위한 승인된 환경만 준비한다. 업무 DB와 기존 볼륨을 보존한다.
3. 정상 요청의 응답 ID와 Loki의 기록, 분석 작업의 판정, Grafana 알림을 별개 검증으로 보고한다.
4. 실행 명령, 결과, 미확인 사항을 적는다. 디버그 결과에는 쿠키·키·응답 원문을 넣지 않는다.
5. 실패한 범위만 [테스트 실패 정리](../zetty-fix-test-failure/SKILL.md)의 절차에 연결한다.
