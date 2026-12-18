---
title: FTL Metadata Recovery and Bad Block Handling
aliases:
  - Bad Block Recovery MVP
  - PBBT Recovery
  - VALID Data Failure Recovery
  - Page Mirroring Recovery
tags:
  - experiment
  - validation
  - ssd
  - ftl
  - recovery
  - bad-block
  - portfolio
type: experiment-report
status: completed
domain: SSD FTL Validation
created: 2026-07-28
updated: 2026-12-18
source: C:\Users\nei11\venv\venv\GC\docs\persistent_bad_block_recovery_mvp.md
source_type: local-report
reliability: deterministic-simulator
related_projects:
  - ftl-gc-whitebox-lab
related_roles:
  - ssd-validation
  - firmware-validation
  - test-engineering
---

# FTL Metadata Recovery and Bad Block Handling

## 한 줄 결론

- 이 축은 runtime erase failure, bad-block metadata, sudden VALID-data failure, page mirroring을 bounded simulator에서 검증한 recovery chain이다.
- 핵심 교훈은 spare promotion은 용량을 복구할 뿐이고, 사용자 데이터는 surviving copy나 durable relocation evidence가 있을 때만 복구된다는 점이다.

## 검증 질문

- erase failure나 bad block retirement가 controller restart 뒤에도 안전하게 보존되는가.
- bad-block table, NAND page state, forward/reverse mapping, relocation marker가 commit boundary에 따라 rollback/roll-forward 되는가.
- VALID data를 가진 block이 갑자기 실패했을 때 어떤 LPN은 복구되고 어떤 LPN은 명시적으로 lost 처리되어야 하는가.
- mirror copy를 두면 recoverability가 얼마나 좋아지고, WAF/capacity cost는 어떻게 드러나는가.

## 포함한 MVP

| MVP | 원본 문서 | 결과 | 핵심 의미 |
|---|---|---|---|
| Persistent Bad-Block Recovery | `persistent_bad_block_recovery_mvp.md` | 6/6 PASS | PBBT generation, retired set, promoted spare가 restart 후 보존됨 |
| Two-copy PBBT Torn Write | `pbbt_two_copy_torn_write_mvp.md` | 8/8 PASS | A/B generation/checksum/commit flag로 torn metadata selection 검증 |
| Sudden VALID-data Failure | `valid_data_failure_recovery_mvp.md` | 6/6 PASS | spare는 capacity만 복구하고, data는 surviving evidence가 있어야 복구됨 |
| Bounded Page Mirroring | `page_mirroring_mvp.md` | 6/6 PASS | mirror copy가 recoverability를 높이지만 write/capacity cost를 만든다 |
| Primary+Mirror Atomicity | `mirror_write_atomicity_mvp.md` | 6/6 PASS | mirror PREPARE/COMMIT cut에서 old/old 또는 new/new convergence 검증 |

## Persistent Bad-Block Recovery

`SSD.retire_block()`의 runtime path는 다음 순서로 단순화됐다.

```text
select exact replacement spare
  -> persist PBBT intent
  -> commit next full PBBT generation
  -> apply RETIRED health and exact spare promotion
  -> clear pending transition
```

Power-cut checkpoint별 recovery rule:

| Cut point | Durable state | Recovery |
|---|---|---|
| after PBBT prepare | uncommitted intent + physical failure | media scan commits and rolls forward retirement/promotion |
| after PBBT commit | committed table, old controller health | committed generation replay |
| after health apply | committed table and new health, pending not cleared | idempotent replay and clear pending |

핵심은 uncommitted software intent와 irreversible physical failure를 구분하는 것이다.

## Sudden VALID-data Failure

VALID page를 가진 block이 갑자기 실패하면 affected LPN이 모두 복구되는 것이 아니다.

| Case | Affected | Recovered | Unrecoverable | 의미 |
|---|---:|---:|---:|---|
| single-copy baseline | 4 | 0 | 4 | 단일 copy는 손실을 명시해야 함 |
| programmed uncommitted destination | 4 | 1 | 3 | surviving destination + marker가 있으면 salvage |
| committed destination | 4 | 1 | 3 | committed relocation destination 사용 |
| failed destination source fallback | 1 | 1 | 0 | surviving old source로 fallback |
| one shadow partial recovery | 4 | 1 | 3 | 일부 LPN만 복구 가능 |
| no replacement spare | 4 | 0 | 4 | data loss와 capacity loss 분리 |

해석 기준:

- spare promotion은 failed block을 대체할 capacity를 제공한다.
- spare promotion만으로 lost payload가 복구되지는 않는다.
- durable relocation marker와 surviving programmed page가 있어야 복구 evidence가 된다.
- evidence가 없으면 mapping을 failed media에 남기지 않고 `unrecoverable`로 명시한다.

## Page Mirroring

Bounded page mirror model은 protected LPN에 second copy를 둔다.

| Case | Recovered / affected | Mirror writes | Write amplification |
|---|---:|---:|---:|
| no mirror | 0 / 4 | 0 | 1.000 |
| selective mirror | 2 / 4 | 2 | 1.250 |
| full mirror | 4 / 4 | 8 | 2.000 |
| primary + mirror-domain failure | 0 / 4 | 8 | 2.000 |
| exhausted mirror pool | 0 / 1 | 8 | 1.889 |

- full mirroring은 single-domain failure를 단순하게 복구하지만 protected write마다 추가 program cost가 든다.
- selective mirroring은 recoverability와 WAF 사이의 직접적인 knob가 된다.
- mirror domain 자체도 실패하면 복구 evidence가 사라진다.

## 재시작 시 복구 근거를 고르는 순서

복구 로그에 rollback이라는 단어만 남기면 어느 대상을 되돌린 것인지 알 수 없다. 왼쪽을 먼저 고르고 해당 테스트의 실패 조건까지 읽는다.

| 대상 | 결정 근거 | 하면 안 되는 처리 |
|---|---|---|
| 페이지 이동 | [마커와 원본 및 목적지 상태](file:///C:/Users/nei11/venv/venv/GC/tests/test_controller_recovery_atomicity.py) | 프로그램된 미확정 목적지를 곧바로 FREE 처리 |
| 사용자 바이트 | [COMMIT, 슬롯, 세대, digest](file:///C:/Users/nei11/venv/venv/GC/tests/test_payload_checkpoint.py) | 최신 손상을 숨기려고 이전 내용을 성공으로 반환 |
| 불량 블록 표 | [유효 사본과 매체 스캔](file:///C:/Users/nei11/venv/venv/GC/tests/test_pbbt_two_copy.py) | 옛 표에 없다는 이유로 퇴역 블록 재사용 |
| 유효 데이터 손실 | [최신 내용의 생존 근거](file:///C:/Users/nei11/venv/venv/GC/tests/test_valid_data_failure_recovery.py) | 대체 여유 공간 확보를 데이터 복구로 계산 |

예를 들어 "두 슬롯 중 최신이 깨졌다"는 조건만으로 답을 정할 수 없다. 불량 표는 이전 사본을 근거로 삼고 누락된 퇴역 정보를 다시 찾는 경로가 있다. 반면 사용자 바이트를 이전 세대로 되돌리면 이미 확정된 쓰기를 없앨 수 있다. **미확정 이미지가 남은 경우**와 **확정 이미지가 손상된 경우**도 다르다. 전자는 옛 커밋이 여전히 유효할 수 있지만 후자는 최신 약속을 지킬 수 있는지부터 따져야 한다.

[[08 Checkpoint와 Journaling|저널과 기준점]] → [[09 페이지 이동과 커밋 마커|페이지 단위]] → [[10 Payload Checkpoint와 재시작|이미지 단위]] → [[11 PBBT 두 사본과 Torn Write|PBBT 사본]] → [[12 유효 페이지 손실과 미러 복구|미러와 데이터 손실]].

## 해석

- 결과가 보여주는 것:
  - metadata recovery와 data recovery는 다르다.
  - PBBT/spare는 device geometry와 capacity safety를 복구한다.
  - 사용자 data는 marker-backed surviving copy나 mirror가 있어야 복구할 수 있다.
- 결과가 보여주지 못하는 것:
  - 실제 NAND payload byte, ECC, retention, read retry, physical program atomicity를 증명하지 않는다.
  - 실제 SSD의 RAID/parity/firmware recovery와 동일하다고 말할 수 없다.
- 가장 중요한 trade-off:
  - recovery guarantee를 높이려면 write amplification, capacity overhead, mirror/persistence ordering complexity가 증가한다.

## 실제 NAND 펌웨어와 대조하기

아래는 위 실험 결과를 해석하기 위한 공개 구현 비교다. 프로젝트에 새로운 장애 시험을 실행한 결과가 아니다.

| 복구할 대상 | Cosmos+에서 찾을 근거 | 재시작 뒤 확인할 조건 |
|---|---|---|
| 불량 위치 | [RecoverBadBlockTable과 SaveBadBlockTable](https://freshliver.github.io/ocp-fw/address__translation_8c_source.html) | 손상된 블록이 다시 할당 후보에 들어가지 않는다. |
| 새로 발견한 불량 | [UpdatePhyBlockMapForGrownBadBlock 호출](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html) | 런타임 격리와 재부팅 후 격리가 일치한다. |
| 저장 시점 | [정상 종료 중 BBT 갱신](https://freshliver.github.io/ocp-fw/nvme__main_8c_source.html) | 정상 종료 없이 끊어졌을 때도 최신 상태를 고르는 근거가 있다. |
| 사용자 데이터 | 살아 있는 최신 사본과 해당 매핑의 검증 | 대체 블록을 배정해도 원래 값을 찾지 못하면 데이터 복구 성공으로 세지 않는다. |

예를 들어 BBT에는 새 불량이 기록됐지만 매핑 복구가 이전 위치를 가리킨다면, 할당기가 안전한 것과 읽기가 올바른 것은 별개다. 반대로 정상 사본이 있어도 재시작 뒤 어느 세대가 최신인지 결정할 수 없다면 정합성을 보장할 수 없다. [[13 Bad Block과 BBT 및 대체 블록|세 페이지 중 한 페이지가 사라진 예제]]에서 먼저 판정해 본다.

## 포트폴리오 / 면접 포인트

> FTL simulator에서 bad-block retirement와 restart recovery를 모델링하고, PBBT generation, promoted spare, relocation marker, page mirroring이 어떤 failure boundary에서 rollback 또는 roll-forward되는지 deterministic probe로 검증했습니다. 특히 spare promotion은 capacity recovery이지 data recovery가 아니라는 점을 분리했고, mirror copy를 추가할 때 recoverability와 WAF가 어떻게 교환되는지 정리했습니다.

## 관련 노트

- [[SSD FTL-GC White-box Validation Lab]]
- [[SSD Garbage Collection]]
- [[Write Amplification Factor]]
- [[SSD Wear Leveling]]
- [[Durable Request Replay]]
- [[Controller Lease and External Fencing]]
