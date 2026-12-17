# ASH Dream Branch · DB-CF5 / DB-CF6

[DB-CF3/4](ASH_DREAM_BRANCH_DB_CF3_CF4_SPEC.md)의 학습 헤드와 패킷을 같은 숙주의 실험용 제안기로 연결한다. 기본값은 OFF다. 기존 선택기만 행동과 공개 바이트를 확정한다.

| 구간 | 계약 |
|---|---|
| DB-CF5 입력 | 명시적 단일 bank Diffusion·Greedy에서만 `refinement.dream = "synapse"`와 `synapse = {bundle, seal, kind}`를 함께 받는다. `kind`는 `fp32`, `h16`, `child`다. native 대상은 `gemma-layer-0`이다. 폭 4, incremental, QWave 잎 예산 1~4를 요구하며 Medusa 동시 사용을 거부한다. |
| GPU 분기 | 마지막 Jacobi 명령에 동일 창의 첫 Greedy와 128비트 규칙 입력을 연결한다. 64스레드 3개 그룹이 위치별 258개 행동에서 최고점을 찾는다. 동률은 작은 ID가 이긴다. 기존 매핑에 ID 3개와 상태 1개, 총 16 B를 추가한다. |
| 소비 | 부모별 마스크와 Stop으로 슬롯 1의 길이를 제한한다. FuturePool이 중복을 합치고 기존 ΔK·QWave 경로가 최대 13개 노드를 처리한다. 창별 제안기 seal과 실제 행 사용을 기록한다. 시간 초과·손상·숙주 불일치 시 요청을 실패 처리한다. |
| DB-CF6 탐색 | `db_cf34 search`가 보정과 분리한 선택 입력으로 위치 3개 × 블록 3개 × 열 쌍 120개를 평가한다. 블록별 z를 캐시하고 U의 원래 열 순서로 재합산해 세 블록의 승자를 비교한다. 중복·무효 후보를 빼고 연속 적중 길이 합, 정답 수, 손실 수, 역전 수, 열거 순서로 결정한다. |
| 자식 평가 | 같은 블록의 V 두 열만 교환한다. U·스케일·행동 순서는 보존한다. 선택 집계가 실제 자식 패킷 재실행과 일치한 뒤 별도 평가 입력을 적용한다. 새 디렉터리에 발행하며 자동 설치하지 않는다. `run-dream-synapse-r1.mjs --dream`이 재현 진입점이다. |

**[확인 · RUN/PASS]** 합성 BF16과 SwiftShader Vulkan CPU 장치의 격리 실행에서 같은 숙주 16쌍의 행동·expert 경로·공개가 일치했다. 학습 분기 33개 창의 ID 99개와 유효 교환 956개의 선택 집계가 각각 CPU 기준과 일치했다. 4스텝 연속 학습과 1·2스텝 재개도 일치했다.

**[확인 · RUN]** 평가 프롬프트 2개의 관측 정답 14개 중 부모와 자식 모두 0개를 맞혔다. 자식이 프롬프트마다 계산한 행은 관측군 21개에서 26개로 늘었다. 별도 진단에서 잎 재사용 1회를 확인했다. 기본 경로 승격은 보류한다.

**[확인 · CMP/BLOCKED]** Linux Cargo 통합 검사는 `ash_core` 컴파일 중 SIGKILL로 중단됐다. Windows native_host·실물 Gemma·RTX의 정합과 성능은 미검증이다.

| 대상 | SHA-256 |
|---|---|
| DB-CF34 부모 ZIP | `569ac5af922b9264fbb22fcf8f82d234ed46e1f463eef85753148134da76a114` |
| DB-CF56 전체 ZIP | `c2f637e816a533c7622887442ec31179f3354b6891213d4bd5733ed2b667e553` |
| 실행 소스 | `e70a1261c40bbdc0b54e3340203c6b9fc41a1f1e80b8e000273c82ad0fefb4ec` |
