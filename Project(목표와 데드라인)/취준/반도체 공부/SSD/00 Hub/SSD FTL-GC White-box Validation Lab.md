---
title: SSD FTL-GC White-box Validation Lab
aliases:
  - GC Lab
  - FTL GC White-box Lab
  - SSD GC Simulator Project
  - White-box SSD Validation Lab
tags:
  - hub
  - project
  - ssd
  - ftl
  - garbage-collection
  - ssd-validation
  - recovery
  - portfolio
type: project
status: growing
domain: SSD FTL Validation
created: 2026-07-15
updated: 2026-12-18
source: C:\Users\nei11\venv\venv\GC
source_type: local-project
reliability: deterministic-simulator
related_projects:
  - ftl-gc-whitebox-lab
related_roles:
  - ssd-validation
  - firmware-validation
  - test-engineering
---

# SSD FTL-GC White-box Validation Lab

## 한 줄 요약

- SSD controller 내부의 FTL, GC, TRIM, metadata durability, request durability, failure recovery, controller ownership을 Python simulator로 단순화해 관찰하는 white-box validation 프로젝트.

## 이 프로젝트의 목적

- 실제 SSD firmware라고 주장하는 것이 아니라, 내부 상태 전이와 실패 경계를 관찰 가능한 모델로 만들어 검증 관점을 훈련한다.
- 핵심은 새 GC policy 하나가 아니라, 같은 workload와 seed에서 policy, metadata model, recovery protocol이 어떤 비용과 한계를 만드는지 trace와 invariant로 설명하는 것이다.
- [[SSD Mini Lab 프로젝트 허브]]와 병렬로 두되, 이 프로젝트는 내부 white-box model track으로 유지한다.

## 현재 정체성

| 구분 | 내용 |
|---|---|
| 프로젝트 유형 | bounded deterministic simulator |
| 핵심 대상 | page-mapped FTL, GC, TRIM, metadata durability, request protocol, recovery boundary |
| 주요 evidence | deterministic probe, manifest, summary CSV, trace, strict invariant, pytest |
| 테스트 근거 | [프로젝트 README](file:///C:/Users/nei11/venv/venv/GC/readme.md)의 기록과 개별 테스트를 구분한다. 아래 3개 시나리오는 저장 결과 기준이다. |
| 하지 않는 주장 | 실제 SSD firmware, NVMe 성능 예측, physical NAND reliability proof |

## 주요 branch

| Branch | 노트 | 역할 |
|---|---|---|
| GC policy / timing | [[Request Timing MVP]], [[Request Timing Policy Findings]] | WAF, wear, p99/p99.9 latency proxy, GC pause trade-off |
| Resource contention | [[Resource Contention MVP]], [[Resource Contention Quality Experiment]] | serial vs PAL-lite, resource wait, GC-resource wait |
| Temperature / PVB | [[Temperature-Aware GC Core Findings]], [[PVB Metadata Model]] | data temperature, stale PVB metadata, correction cost |
| Recovery / bad block | [[FTL Metadata Recovery and Bad Block Handling]] | PBBT, valid-data failure, page mirroring, spare/data recovery 분리 |
| Request durability | [[Durable Request Replay]] | stable request ID, replay ledger, checkpoint floor, selective ACK |
| Controller ownership | [[Controller Lease and External Fencing]] | lease/epoch, bounded expiry, external anti-rollback authority |

## 핵심 검증 질문

- GC victim selection policy가 WAF, wear, TRIM reclaim, metadata IO 사이에서 어떤 trade-off를 만드는가?
- stale metadata와 correction 비용이 victim 품질에 어떤 영향을 주는가?
- PAL-lite resource model에서 GC migration/erase와 host I/O의 resource 충돌이 tail latency proxy에 어떻게 나타나는가?
- bad block, torn metadata, sudden VALID-data failure 뒤 어떤 state는 rollback되고 어떤 state는 roll-forward되는가?
- spare promotion과 data recovery를 구분해서 설명할 수 있는가?
- host retry, lost completion, replay ledger eviction이 중복 write 없이 처리되는가?
- multi-controller ownership에서 stale owner나 old controller image가 mutation authority를 되찾지 못하게 막을 수 있는가?

## 내부 모델 범위

- 포함:
  - 선택적 페이지 바이트 저장, 두 슬롯 체크포인트와 재시작, 병렬 NAND 가상 시간 모델
  - page-mapped out-of-place write
  - `LPN -> PPN` mapping과 reverse mapping
  - overwrite, TRIM, GC, valid-page migration, block erase
  - wear leveling proxy
  - Lazy Gecko-lite / PVB metadata model
  - request timing, PAL-lite resource contention
  - deterministic program/erase fault, block retirement, hidden spare promotion
  - persistent bad-block table, two-copy metadata, relocation marker
  - page mirroring, primary+mirror acknowledgement atomicity
  - request replay, checkpoint eviction, selective ACK, session rollover
  - multi-controller lease/epoch, bounded expiry, external fencing authority
- 제외:
  - 실제 SSD firmware 구현 주장
  - 실제 NVMe/PCIe command path, OS/filesystem, vendor firmware scheduler
  - 실제 NAND cell degradation, ECC, retention, read disturb 물리 정확도
  - hardware monotonic counter, network quorum/consensus, storage-fabric reservation semantics
  - 실제 SSD latency 예측

## 저장 결과에서 시작하는 펌웨어 공부

[[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#FTL과 복구|FTL과 복구 15편 목차]] · [저장된 실행 요약](file:///C:/Users/nei11/venv/venv/GC/results/recovery_scenarios_mvp/report.md) · [시나리오 해설](file:///C:/Users/nei11/venv/venv/GC/docs/recovery_scenarios_review.md)

세 사례는 10블록 × 4페이지, 논리 페이지 16개, 페이지당 시험 패턴 16바이트, seed 17로 기록됐다. 원본은 총 45단계이며 45개의 독립 실험이라는 뜻은 아니다. 오른쪽 질문에 먼저 답하고 파일의 해당 단계를 확인한다.

| 저장된 사례 | 확인할 단계 | 설명할 내용 |
|---|---|---|
| [overwrite_restart](file:///C:/Users/nei11/venv/venv/GC/results/recovery_scenarios_mvp/overwrite_restart/scenario.json) | 4, 8, 12 | AA → AA → CC. BB 이미지는 왜 선택되지 않았나? |
| [gc_restart](file:///C:/Users/nei11/venv/venv/GC/results/recovery_scenarios_mvp/gc_restart/scenario.json) | 10, 13~20 | 블록 6에서 3개를 옮겼는데 8개를 읽는 이유는? |
| [trim_restart](file:///C:/Users/nei11/venv/venv/GC/results/recovery_scenarios_mvp/trim_restart/scenario.json) | 6~8, 12~13 | 0이 사라지는 순간과 옛 저장 위치가 지워지는 순간은 같은가? |

각각 [[10 Payload Checkpoint와 재시작|저장 슬롯 선택]], [[06 GC 희생 블록과 복사 비용|고정 victim과 greedy의 차이]], [[04 TRIM과 무효화 이후의 복구|해제 후 재사용]]에서 해설한다. 이 결과는 명시적인 체크포인트와 재시작을 사용한다. 물리 전원 차단, 실제 NAND 지연, 제품 성능을 입증하지 않는다.

### 한 테스트가 증명하는 범위

- **구조**: [[01 L2P와 P2L 매핑 불변식|L2P/P2L 왕복]]이 맞아도 두 표가 함께 오래된 위치를 가리킬 수 있다.
- **내용**: `write_page/read_page`로 재시작 전후의 실제 패턴을 비교한다. 관찰용 이벤트 목록은 영속적인 복구 로그가 아니다.
- **요청**: [[13 요청 재시도와 중복 실행 방지|중복 실행 검사]]에서는 `request_id`와 장치 쓰기 수를 본다. 현재 payload 모드와 합쳐 한 번에 검증한 결과가 아니다.
- **권한**: [[15 컨트롤러 소유권과 외부 펜싱|외부 펜싱]]은 이미지 내용이 정상이어도 이전 소유자의 변경을 차단하는 별도 조건이다.

## 디버깅 실습으로 다시 읽기

[[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#디버깅|디버깅 12편 목차]] · 프로젝트를 다시 실행하지 않아도 아래 파일에서 관찰 사실과 코드의 판정을 대조할 수 있다.

| 저장 기록 또는 테스트 | 먼저 볼 값 | 따라갈 노트 |
|---|---|---|
| [program_mapping_boundary](file:///C:/Users/nei11/venv/venv/GC/results/parallel_nand_mvp/program_mapping_boundary.json) | middle과 final의 clock_us, mapping, bytes | [[12 가상 시간 Trace로 매핑 지연 디버깅\|425 µs에 옛 값이 보이는 이유]] |
| [capacity_fail_closed](file:///C:/Users/nei11/venv/venv/GC/results/parallel_nand_mvp/capacity_fail_closed.json) | error.request_id, requests, 마지막 request_complete | [[10 Core Dump와 장애 사후 분석\|완료한 2번과 대기 중인 3번]] |
| [Metadata Ordering Fault Probe](file:///C:/Users/nei11/venv/venv/GC/results/metadata_ordering_fault_probe/metadata_ordering_fault_probe.md) | Clean, Detected, Pass를 별도 열로 읽기 | [[09 Fault Injection과 음성 대조군\|정상 4건과 주입 11건]] |
| [Observation 테스트](file:///C:/Users/nei11/venv/venv/GC/tests/test_observation.py) | last_sequence, dropped_events, request_count | [[07 로그와 이벤트 Trace 및 유실 판독\|기록이 없어도 실행된 경우]] |

**같은 BB라도 질문이 다르다.** 병렬 모델의 `map_commit`은 실행 중의 매핑 권한이 바뀌는 사건이다. `overwrite_restart`의 `commit.json`은 재시작할 때 채택할 이미지의 근거다. 전자의 정상 완료를 후자의 영속성 증거로 사용하지 않는다.

한 사례를 설명할 때는 “어디서 무엇을 봤는가 → 어떤 가설이 가능한가 → 어떤 필드나 검사로 하나를 기각했는가 → 아직 모르는 것은 무엇인가” 순으로 적는다.

## 공부 순서

1. [[SSD Garbage Collection]]
2. [[Write Amplification Factor]]
3. [[Request Timing MVP]]
4. [[Request Timing Policy Findings]]
5. [[Resource Contention MVP]]
6. [[Resource Contention Quality Experiment]]
7. [[Temperature-Aware GC Core Findings]]
8. [[PVB Metadata Model]]
9. [[FTL Metadata Recovery and Bad Block Handling]]
10. [[Durable Request Replay]]
11. [[Controller Lease and External Fencing]]

## 최신 완료 축 요약

### Recovery / Bad Block

- Persistent PBBT recovery는 erase failure retirement, PBBT generation, promoted spare, restart recovery를 6/6 deterministic probe로 검증했다.
- Sudden VALID-data failure는 spare promotion이 capacity만 복구하고, user data는 surviving relocation evidence나 mirror가 있을 때만 복구된다는 점을 분리했다.
- Page mirroring은 full mirror 4/4 recovery at WAF 2.0, selective mirror 2/4 recovery at WAF 1.25를 보여줬다.

### Request Durability

- Durable request replay는 completion lost/reset 뒤 same request retry가 duplicate storage effect를 만들지 않는지 확인했다.
- checkpoint eviction은 floor commit을 entry deletion보다 먼저 수행해 delayed retry가 allocator에 들어가지 못하게 했다.
- selective ACK와 session fence는 out-of-order completion과 session rollover에서 stale mutation을 막는다.

### Controller Ownership

- Lease/epoch authority는 두 controller front end가 같은 SSD state를 공유할 때 stale owner mutation을 막는다.
- bounded lease expiry는 suspicion과 authority를 분리한다. suspicion은 진단일 뿐 takeover 권한이 아니다.
- external fencing은 controller image 밖의 high-water epoch로 old whole-controller image rollback을 fail closed한다.

## 포트폴리오 문장

> SSD FTL/GC simulator에서 GC policy와 tail latency trade-off를 비교하는 단계에서 더 나아가, bad-block retirement, metadata recovery, page mirroring, request replay, controller lease/fencing 같은 failure boundary를 deterministic probe로 검증했습니다. 실제 SSD firmware라고 주장하지 않고, PREPARE/COMMIT ordering, rollback/roll-forward, fail-closed invariant를 명시해 내부 상태 전이가 왜 안전한지 설명하는 white-box validation lab으로 정리했습니다.

## 면접에서 강조할 점

- 실제 firmware가 아니라 bounded deterministic simulator임을 먼저 말한다.
- WAF 같은 efficiency metric과 recovery/fencing 같은 correctness boundary를 분리한다.
- spare promotion은 data recovery가 아니라 capacity recovery라고 설명한다.
- request replay는 exactly-once completion이 아니라 effectively-once storage effect라고 설명한다.
- external fencing은 controller image 밖의 monotonic authority가 있어야 anti-rollback claim이 가능하다고 말한다.
- [[SSD Mini Lab 프로젝트 허브]]와 연결해 black-box 측정과 white-box 내부 모델을 섞지 않는다.

## 관련 노트

- [[SSD 허브]]
- [[SSD Mini Lab 프로젝트 허브]]
- [[FTL]]
- [[SSD Garbage Collection]]
- [[Write Amplification Factor]]
- [[FTL Metadata Recovery and Bad Block Handling]]
- [[Durable Request Replay]]
- [[Controller Lease and External Fencing]]

## 업데이트 로그

- 2026-07-28:
  - 최신 `C:\Users\nei11\venv\venv\GC` 상태를 반영해 recovery, request durability, controller fencing branch를 추가.
  - [[FTL Metadata Recovery and Bad Block Handling]], [[Durable Request Replay]], [[Controller Lease and External Fencing]] 연결.
  - 프로젝트 정체성을 GC policy 비교에서 white-box FTL/GC + failure/recovery/protocol validation lab으로 확장.
- 2026-07-20:
  - [[Request Timing Policy Findings]], [[Resource Contention MVP]], [[Resource Contention Quality Experiment]]를 white-box branch에 추가.
- 2026-07-15:
  - `C:\Users\nei11\venv\venv\GC` 스윕 결과를 바탕으로 프로젝트 허브 생성.
  - 내부 white-box FTL/GC validation track으로 정리.
