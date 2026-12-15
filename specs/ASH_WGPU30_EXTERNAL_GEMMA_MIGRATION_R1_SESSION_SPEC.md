# ASH WGPU30 · External Gemma Migration R1 — Session Spec

- 날짜: 2026-12-15 (KST)
- 범위: R3F 계열 → WGPU 30.0.2 단일 authority → 외부 SafeTensors/ByteJoint 경로 → QC-CF36 및 LUT-CF4 → Windows native compile repair.
- 상태: 소스 구현 및 일부 컴포넌트 검증. 전체 Windows 빌드·실물 GPU·Gemma 실행/승격은 미완료. 이 문서는 구현/검증 인계 명세이며 소스 코드 배포 또는 실행 증거가 아니다.

## 1. WGPU backend migration

- 이전 R3F Cargo.lock의 WGPU 26.0.1 계열을 WGPU/core/hal/types 및 Naga **30.0.2**로 전환한다. 기존 `ash-wgpu26-api` 패키지명과 `wgpu26` alias는 유지하되, facade는 upstream type을 그대로 re-export한다. Burn 0.20.1·CubeCL 0.9.0의 경로에서 같은 타입 authority를 공유하며 CubeCL WGPU는 workspace path fork를 사용한다.
- `crates/ash_wgpu26_api/src/lib.rs`: feature mask는 2×u64를 손실 없이 보존; sync poll은 120초 상한을 둔다. Timeout은 실패이며 submission 완료·lease 회수·commit으로 간주하지 않는다.
- `crates/base_train/src/wgpu_backend_migration_r1.rs`: `--wgpu-backend-migration-request`로 명시적 이관. 입력은 발행된 exact R3F/R8A retained root, 원본 active checkpoint SHA-256, 새 target root 및 복사 한도. 원본 W/M·optimizer step·cursor·scheduler·recovery head와 numeric layout을 보존한다.
- `wgpu_backend_migration.r1.json`은 source/target suite, parent checkpoint/archive, converter digest, numeric layout revision, 파일 길이·SHA-256을 결속한다. staging 검증 후 발행하고, 중첩 root·변조·다른 계보의 target 덮어쓰기를 거부한다. 실제 학습 successor는 별도 working root에 발행한다.
- Legacy source admission은 정확한 source identity와 pinned component 검사가 필요하다. 이관 증거는 새 backend에서의 numerical parity 또는 물리 실행 승격과 별개다. 다른 backend/driver에서 다음 step의 bit-exact 동등성은 아직 증명하지 않았다.

## 2. 외부 Gemma / QC 제품 경로

| 구간 | 구현 계약 |
|---|---|
| External R3 | SafeTensors index/shard의 immutable source를 `external_tensor_binding_r3`로 명시 binding. tensor 이름·shape·dtype·axis·역할을 검사하고 임의 역할 추측 금지. 원천 본문은 수정하지 않는다. |
| ByteJoint | 외부 FFN/adapter expert·문맥·byte head를 기존 GPU 실행/생성에 연결. 원본 Gemma 체크포인트의 전체 네트워크·출력 동일성은 이 경로만으로 보장하지 않는다. |
| CF33 | GPU bank top-K와 anchor base/LUT + 가중 expert residual 합성, 같은 loss에서 P/Q/router VJP, 선택 bank만 업데이트. bank별 W/M과 local step 뒤에 전역 완료 세대 발행; 실패·재시작 시 기존 완료 세대를 보존. |
| CF34 | `binding_contract` 헤더 검사/확정 단계에서 원천 본문 read 0B. 선택 expert / base·LUT / 다른 expert의 NLL·실제 출력 비교. 미확인 activation/의미를 shape만으로 승인하지 않는다. |
| CF35 | 동일 학습 이미지를 고정한 dense / binary factor / frozen FFN atlas 추론 A/B. 학습 0 step, `inference_default`와 `qc_default` 분리. 실물 Windows DX12·VRAM·품질·paired 비용 기준 통과 전 기본값 채택 금지. |
| CF36 | R8A segmented momentum authority 및 기존 MCU 완료 수명에서 packed M의 fixed/adaptive/warm 처리. 제한된 chunk decode→기존 R7A1/16×16 NS→W/update→packet. `ASHPKM01` typed payload, manifest/anchor/seal 결속. 기존 FP32 compatibility 이미지 퇴역은 미완료. |

실제 제품 진입: `model.external_expert` 및 `model.generate`, native host의 `byte-joint-live,external-converted-wgpu` feature. `tools/run_external_product_r1.ps1`은 명시 binding·별도 train/holdout·3개 이상 distinct expert·SSD cache·새 output root를 요구하고, `tools/run_external_inference_r1.ps1`은 발행된 product manifest/state와 평가 입력으로 비교한다. 설치된 모델 root는 `-SourceRoot`로 지정한다.

## 3. HiMuon LUT-CF1~CF4

- LUT-CF1/2: GPU producer가 Profile(400 u32) + Probe(784 u32)를 생성하고 같은 queue의 외부/본체 codec이 직접 UNIFORM 소비. 논리 상주 4,736B; Step(64B)/Chunk(128B) 분리. 기존 cache·pending owner·lease 재사용; hot step에서 CPU LUT 재계산/readback 없음. GPU f32 table ABI R2는 이전 CPU f64 생성과 bit-identical이라고 가정하지 않는다.
- LUT-CF3/4: `ash.himuon.table.image.r2.lut_cf4`로 실제 u32 1,184개와 profile/backend/digest를 저장. 최초 완료 세대 캡처 4,736B, 이후 같은 image 재사용. 정확 재개는 저장 bits 직접 업로드(table 제작 0회). 외부 fixed/pool/wave 및 본체 fixed/packed, recovery anchor에 결속.
- `ash.himuon.body.packets.r1.lut_cf4`는 image를 header seal에 포함한다. image 누락, profile/source/backend mismatch 및 live reader 자산 교체는 거부. 명시 weights-only migration은 새 optimizer/table 계보이며 암묵적 exact-resume이 아니다. 기존 NS/EMA/W 갱신 수식 및 commit ownership 유지.

## 4. Windows native compile repair

기준은 LUT-CF4 전체 ZIP. 후속 수리는 원본 archive에 포함되지 않은 별도 local delta다.

| crate / 파일 | 국소 수리 |
|---|---|
| model_core: `aof_r1_decode_delta_k.rs`, `aof_r1_runtime.rs`, `decode_state.rs` | source snapshot String, GPU proposal writer, `q_position_base` 실제 ABI에 정합. |
| model_core: `reference_checkpoint.rs`, `native_wgpu.rs` | `CheckpointF32SourceR1` range visitor 기반 bit 비교·LM head hash, contiguous borrow 조건 유지, embedding 실패를 Result로 전달. 기존 infallible 진단 경계는 명시 오류 유지. |
| lora_train: `runtime_delta_verify.rs`, `training.rs` | LM head를 range source로 소비, chunk 경계를 넘는 row에서도 기존 F32 곱셈/가산 순서·shape/coverage 검사 보존. |
| base_train: calibration, scheduler | non-QWave isolated replay에만 빈 adaptive recipe 상태/None digest. 기존 projection/AdamW/Muon submission epoch 생산자와 연결; completion 증거를 제출 카운터로 대체하지 않는다. 로그는 submission epoch로 표기. |
| base_train: `lib.rs`, explicit activation, `manifest_digest_gate.rs` | 기존 migration origin/startup의 crate alias 재노출, 누락 gate는 기존 R3F 원본 그대로 복원. |
| base_train: `pipeline.rs` | `ffn_product_consumer_ff_cf4: None`; resume은 저장 선택을 보존하고 fresh/import는 기존 StreamedWindowedXR1 기본 선택. |

수리 스크립트: `ASH_LUT_CF4_MODEL_CORE_REPAIR.ps1`, `ASH_LUT_CF4_LORA_TRAIN_REPAIR.ps1`, `ASH_LUT_CF4_BASE_TRAIN_REPAIR.ps1` 및 pipeline 1-line repair. 앞 세 스크립트는 기준 revision/context를 검사한다. DX12 의존성 관련 로컬 조치의 정확한 최종 diff는 미확인. deprecated `fetch_update`는 경고로 유지한다.

## 5. 기준본·검증·종료 조건

| 아카이브 | SHA-256 |
|---|---|
| ASH_WGPU30_R3_QC_CF1_CF36_FULL_CODE_ONLY.zip | `1d16094f73383bf576149e8f0cefe418c991f030157640a1ff13df84df84e242` |
| ASH_WGPU30_R3_QC_CF1_CF36_LUT_CF1_CF2_FULL_CODE_ONLY.zip | `1d0b89bd01228ad15b4434ee9173b804e8e67586a7cfde12e5f49e9788b69346` |
| ASH_WGPU30_R3_QC_CF1_CF36_LUT_CF1_CF4_FULL_CODE_ONLY.zip | `8a6b6fea030c7c4a4c2d43433bc09a9be47a49fea347acf018b5af1f89950fb8` |

- PASS · SRC/STATIC: archive lineage/해시, WGPU lock/type facade, CF4 수리 diff·module 계약. post-repair 전체 제품 타입/실행 증거와 구분.
- PASS · 제한 CMP/RUN: CF33~36 및 LUT 실제 계산 모듈의 분리 host, WGPU 30.0.2 llvmpipe software Vulkan, 작은 SafeTensors fixture. LUT-CF4 최종 36개 검사(고정/압축/병렬·typed image 재개 포함) 통과. 이 결과는 후속 compile repair 이전 revision의 증거다.
- BLOCKED/FAIL · CMP: Linux 전체 native 시도는 ash_core rustc SIGKILL, 사용자 Windows build는 순차 compiler error 보고 후 국소 수리. 최신 pipeline 수리 후 전체 build 성공 로그는 없음.
- NOT_RUN · PHYSICAL/PERF: 실제 Gemma binding/품질, Windows DX12/RTX 3080, VRAM·I/O·tokens/sec, 전체 desktop·정확 재개 및 기본값 승격. FP32 compatibility 퇴역도 미완료.

Windows `ash_pass3` 루트에서 기존 Cargo.lock 유지:

```powershell
cargo fetch --locked
cargo build -p native_host --release --locked --features "byte-joint-live,external-converted-wgpu" -j 1
.\tools\verify_himuon_lut_cf12.ps1 -ProductCheckpoint -FullCodecRegression
```

종료: 실제 build exit 0 → 정확 tensor binding 계약 → 동일 backend cold resume/취소·회수/commit 검증 → 실제 Gemma 생성/holdout 및 dense·packed 성능 비교. 실패한 gate는 유지하며, 별도 물리 증거 없이는 채택·승격하지 않는다.
