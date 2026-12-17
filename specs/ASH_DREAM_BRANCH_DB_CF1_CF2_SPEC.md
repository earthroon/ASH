# ASH Dream Branch · DB-CF1 / DB-CF2

Gemma 단일 bank의 ByteJoint 생성에서 추가 분기가 실제 점수 행 계산을 줄이는지 검증한다. 숙주의 마스크 적용 Greedy 선택기와 UTF-8 공개 경로가 최종 행동을 결정한다.

| 항목 | 계약 |
|---|---|
| 실행 | `model.generate`의 `ash_generation.execution = "diffusion"`과 기존 converted WGPU owner를 사용한다. `refinement.dream`을 생략하면 기존 경로가 유지된다. |
| DB-CF1 | `"observe"`는 병합 전후 분기, 출처, 문맥과 점수 행의 owner·epoch·slot, QWave 순위와 실제 선인출, 소비 시점, expert 혼합값, 강제 End, 공개·보류·폐기 및 종료를 기록한다. |
| DB-CF2 | `"anchor_jacobi"`는 첫 Greedy에 Jacobi 후속 행동 최대 3개를 붙인다. 128비트 규칙과 부모별 허용 길이를 Rust·WGSL에서 대조하고 유효한 앞부분만 FuturePool에 넣는다. Medusa와 같은 슬롯을 중복 점유할 수 없다. |
| 경계 | 실험당 최대 64바이트, 점수 행 상한 8,192개, 추가 호스트 예산 32 MiB. 후속 정답은 성공한 생성이 끝난 뒤 연결한다. 강제 End는 위치만 유지한다. 오류·취소 시 성공 기록을 발행하지 않는다. |
| 검증 | `ash_output.futures.dream`을 `db_cf12`로 재생한다. 같은 출처·정책·입력에서 실제 행동·라우팅·공개·종료가 일치해야 한다. 절감 행 수는 관측군 계산 행 수에서 대조군 계산 행 수를 뺀 값이다. 실측 시간과 구분한다. |

## 검증 범위

- [확인 · RUN] 격리한 Rust/WGPU 경로와 SwiftShader Vulkan에서 합성 BF16 입력 8종의 OFF·관측·대조 출력과 공개 단위가 일치했다. 2종은 각 4행 감소, 2종은 각 1행 증가, 4종은 동일했다. 전체 점수 readback은 0회였다.
- [미상 · BLOCKED] Cargo 검사는 `ash_core` 처리 중 종료 코드 137로 중단됐다. Windows native_host, 실제 Gemma, RTX 처리 시간은 미검증이다. 자동 채택과 학습은 이번 범위에서 제외했다.
- 재현에는 `run-dream-branch-r1.mjs`와 새 어댑터를 사용한다. 이전 실행 소스의 체크포인트를 재표기하지 않는다.

## 소스 식별자

| 대상 | SHA-256 |
|---|---|
| CF56 부모 ZIP | `386b7777397b4353f39292953d8b840ac87ac0e055e63c1ce3ba40e3b775c45f` |
| DB-CF12 소스 ZIP | `b260f1f55e6d39f4a065fde4ff78d8d1b90cf7c823597f6fa8d3651ecf0dd829` |
| DB-CF12 execution_source | `a18352c4a43aced8b2ec7ed3c0e9738c292a1ccb58d6ccbf9ebf18c388c99c93` |
