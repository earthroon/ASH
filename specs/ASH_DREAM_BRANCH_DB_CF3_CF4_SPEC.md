# ASH Dream Branch · DB-CF3 / DB-CF4

[DB-CF1/2](ASH_DREAM_BRANCH_DB_CF1_CF2_SPEC.md)의 `observe` 기록에서 첫 선택 뒤 세 위치를 예측한다. `db_cf34`는 독립 학습·측정 도구다. 숙주의 선택기, 공개 경로, 기존 체크포인트와 제품 기본값은 유지한다.

| 구간 | 구현 계약 |
|---|---|
| 입력 | `DreamReceiptR1::verify`를 거친 128비트 규칙 입력을 쓴다. 프롬프트가 겹치는 학습·보정·평가 집합, 다른 숙주·정책을 거부한다. Gemma는 layer 0의 BF16 gate_up·down 이름, 축, 모양, 바인딩 키와 준비 티켓을 검사한다. |
| DB-CF3 | 위치별 258개 행동에 대해 관측된 비강제 정답의 평균 교차 엔트로피를 구한다. WGPU가 gradient를 만들고 기존 HiMuon 16×16 커널이 408타일의 FP32 W·M을 갱신한다. 표본이 없는 헤드는 유지한다. |
| 재개 | `state.json`과 `wm.f32le` 835,584 B를 완료 세대로 발행한다. 장치·커널·숙주·학습 자료·프로필·seed·커서·손실 비트와 W·M 해시를 검증한다. 새 출력 경로에만 재개한다. 진단 시 다음 gradient·정규화·update 해시도 비교한다. |
| DB-CF4 | [NanoQuant §3.2–3.3](https://arxiv.org/html/2602.06694v3)을 소형 헤드에 맞춰 CPU에서 보정한다. 입력 2차 모멘트와 범주형 Fisher 대각, LB-ADMM 20회, STE 12회를 쓴다. 각 블록에서 실제 패킷으로 복원한 보정 오차가 최소인 단계를 남긴다. |
| 판정 | rank 16 부호와 FP16 채널 스케일을 H16 9개에 담는다. 패킷 합계 8,448 B에 manifest와 임시 메모리는 제외한다. WGSL이 258개 유효 행에서 실수·H16 1위, 점수 격차, 정답 손실·회복을 대조한다. 역전 결과로 자동 설치하지 않는다. |

## 검증 범위

- [확인 · RUN] 합성 BF16 관측 8개와 SwiftShader Vulkan의 격리 실행에서 1·2·4스텝 재개 구간이 연속 학습과 비트 단위로 일치했다. 7스텝까지 epoch 경계를 확인했다. 손상·혼입 25건을 거부했다.
- [확인 · RUN] 평가 16개 위치에서 1스텝은 3건 역전, 정답 1건 손실이었다. 4스텝은 역전 0건, 양쪽 정답 1건이었다. 두 실험 모두 WGSL 점수와 각 CPU 기준이 일치했다. 일반화 성능은 판단불가다.
- [미상 · CMP/BLOCKED] `cargo check`는 `ash_core` 컴파일 중 SIGKILL로 중단됐다. Windows native_host·실물 Gemma·RTX와 온라인 분기 적용은 미검증이다. 재현 진입점은 `apps/desktop/scripts/run-dream-synapse-r1.mjs`다.

| 대상 | SHA-256 |
|---|---|
| DB-CF12 부모 ZIP | `b260f1f55e6d39f4a065fde4ff78d8d1b90cf7c823597f6fa8d3651ecf0dd829` |
| DB-CF34 전체 ZIP | `569ac5af922b9264fbb22fcf8f82d234ed46e1f463eef85753148134da76a114` |
| 숙주 execution_source | `a18352c4a43aced8b2ec7ed3c0e9738c292a1ccb58d6ccbf9ebf18c388c99c93` |
