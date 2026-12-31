---
name: zetty-ai-evaluation
description: "ZETTY의 고정 집계 입력으로 Jev 판정, 오탐·미탐·보류를 구분해 평가하거나 검토한다."
---

# Jev 행동 평가

[현재 시나리오](../../../README.md), [사고 근거](../../../docs/incident-references.md), [UBA 평가 보고서](https://github.com/ZETTY-ZEROTRUST/uba-analyzer/blob/develop/docs/prompt-sensitivity-evaluation.md)를 기준으로 비교 범위를 확인한다.

- 같은 고정 입력을 프롬프트별로 비교하고 모델 버전, 입력 출처, 판정, 보류를 기록한다.
- 개발 로그에서 재구성한 집계와 합성 입력을 구분한다. S4는 전달 주장값 다양성의 합성 평가다.
- 정답 라벨과 원본 인증정보 및 식별자는 판정 모형에 전달하지 않는다.
- 오탐, 의심을 정상으로 판정한 명시적 미탐, 근거 부족을 각각 집계한다. 실제 경보 조건을 판정에 적용한 결과와 Grafana의 실측을 별도로 정리한다.
- 표본 단위, 호출 횟수, 실제 모델 여부와 관측 누락을 명시한다. 승인된 예산과 범위에서만 별도의 유료 평가를 실행한다.
