# 관측 아키텍처와 시나리오별 PlantUML

| 뷰 | 내용 | 소스 및 이미지 |
| --- | --- | --- |
| 관측 구조 | 공개 사고를 참고한 평가와 Nginx·Backend·Loki·UBA·Grafana 관측 경로 | [PlantUML](observation-flow.puml) · [PNG](observation-flow.png) · [SVG](observation-flow.svg) |
| S1 | 로그인 실패 문맥과 성공 세션의 집중 조회 | [PlantUML](s1-login-observation.puml) · [PNG](s1-login-observation.png) · [SVG](s1-login-observation.svg) |
| S2 | 소유권 검사, 봐야 할 상세 404와 대상 다양성 | [PlantUML](s2-object-access-observation.puml) · [PNG](s2-object-access-observation.png) · [SVG](s2-object-access-observation.svg) |
| S3 | 인가된 ADMIN 보호정보 열람과 정상 업무 대비 집중도 | [PlantUML](s3-privileged-access-observation.puml) · [PNG](s3-privileged-access-observation.png) · [SVG](s3-privileged-access-observation.svg) |
| S4 | 직접 연결 주소와 전달 주소 주장값을 구분한 합성 집계 평가 | [PlantUML](s4-network-claim-observation.puml) · [PNG](s4-network-claim-observation.png) · [SVG](s4-network-claim-observation.svg) |

그림의 시작점은 개발 로그나 합성 평가 입력이며, 방어 시스템이 확인할 조건과 관제 검토 과정을 보여준다. [사고별 근거와 적용 범위](../incident-references.md)

## 재렌더링

PlantUML 1.2025.10, UTF-8, `Malgun Gothic`을 사용했다. 관측 구조는 PlantUML 내장 C4 라이브러리, 시나리오별 그림은 활동 다이어그램을 사용한다.

```bash
java -jar /path/to/plantuml.jar -charset UTF-8 -failfast2 -tpng docs/architecture/*.puml
java -jar /path/to/plantuml.jar -charset UTF-8 -failfast2 -tsvg docs/architecture/*.puml
```
