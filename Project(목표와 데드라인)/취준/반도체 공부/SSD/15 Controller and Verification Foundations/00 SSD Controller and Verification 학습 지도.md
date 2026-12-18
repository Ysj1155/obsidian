---
title: SSD Controller and Verification 학습 지도
aliases:
  - Controller and Verification Foundations
  - SSD Controller 검증 기초
  - SSD Controller 학습 허브
tags:
  - hub
  - ssd
  - controller
  - digital-design
  - verification
type: index
status: growing
domain: SSD Controller Validation
created: 2026-08-04
updated: 2026-12-18
source_type: official-spec-and-vendor-guide
reliability: source-checked-learning-note
related_projects:
  - ssd-mini-lab
  - ftl-gc-whitebox-lab
related_roles:
  - ssd-validation
  - firmware-validation
  - rtl-verification
  - test-engineering
---

# SSD Controller and Verification 학습 지도

> [!tip] 펌웨어부터 공부한다면
> [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기]]를 먼저 읽자. DMA가 끝난 순간과 호스트가 성공을 확인한 순간 사이에 어떤 일이 남아 있는지 생각하며 아래 지도를 따라간다.

## 이 branch의 목적

이 branch는 일반 CS 전체를 다시 공부하는 과정이 아니다. SSD controller 안에서 요청이 **이동하고, 대기하고, 경쟁하고, 실패하고, 복구되는 과정**을 이해하기 위해 필요한 디지털 시스템과 verification 기초를 모은다.

항상 다음 네 질문으로 개념을 읽는다.

1. SSD controller의 어느 경계에 존재하는가?
2. 정상 동작에서는 어떤 상태와 신호가 변하는가?
3. 잘못되면 어떤 데이터 오류나 latency 증상이 생기는가?
4. 어떤 assertion, test, trace, metric으로 확인할 수 있는가?

## 전체 위치

```text
Host software / driver
  -> NVMe Submission Queue와 doorbell
  -> PCIe transport와 controller command fetch
  -> command decode / validation
  -> internal queue / buffer / DMA
  -> FTL address translation
  -> arbitration / NAND scheduler
  -> channel / die / plane
  -> NAND operation
  -> Completion Queue와 interrupt
```

이 그림은 학습용 기능 분해다. 실제 controller의 내부 module 경계, pipeline, SRAM/DRAM 사용법, scheduler 정책은 제품마다 다르다.

NVMe over PCIe에서 host가 memory의 Submission Queue에 command를 쓰고 doorbell을 갱신하면 controller가 command를 가져와 실행하며, 완료 후 Completion Queue entry를 host memory에 기록한다. 따라서 **NVMe SQ/CQ**와 controller 내부의 **RTL FIFO**를 같은 것으로 취급하지 않는다. 둘은 연결되지만 서로 다른 abstraction layer다.

## 학습 순서

### SSD 펌웨어와 C 언어

- [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#C 언어|C 언어 심화 8편 목차]]에서 주제별로 찾아본다.
- 처음에는 [[01 Pointer와 요청 객체의 수명]]에서 요청 한 건을 따라간다. 마지막 [[08 Memory Pool과 요청 슬롯 관리]]에서 뒤늦게 온 완료가 새 요청을 건드리지 못하게 하는 방법을 확인한다.

### SSD 펌웨어와 컴퓨터 구조

- [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#컴퓨터 구조|컴퓨터 구조 9편 목차]]에서 [[01 Arm과 SSD 컨트롤러의 역할 분담|Arm 코어]]부터 시작한다.
- 4 KiB 쓰기 한 건을 [[03 MMIO와 장치 주소 공간|명령 읽기]]에서 [[05 DMA와 4 KiB 데이터 이동|데이터 전송]]까지 추적한다. 완료 뒤 옛값이 보인다면 [[08 Memory Barrier와 명령 공개 순서|관찰 순서]]와 [[09 Cache Coherency와 DMA 버퍼 소유권|캐시 사본]]을 구분해 본다.

### SSD 펌웨어와 운영체제 및 RTOS

- [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#운영체제와 RTOS|운영체제와 RTOS 12편 목차]]에서 [[01 OS와 RTOS의 시간 제약|응답 기한]]부터 시작한다.
- 쓰기와 GC가 엇갈리는 문제는 [[06 Race Condition과 GC의 오래된 매핑|오래된 매핑]]에서 재현하고 [[07 Mutex와 매핑 보호|뮤텍스]]와 [[10 Atomic Operation과 큐 위치 예약|원자 연산]]을 비교한다.
- 슬롯이 부족하면 [[08 Semaphore와 요청 슬롯 수|여유 개수와 반납]]을, 특정 작업이 끝나지 않으면 [[12 Deadlock과 펌웨어 진행 보장|교착과 기아]]를 확인한다.

### SSD 펌웨어와 NVMe 및 PCIe

- [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NVMe와 PCIe|NVMe와 PCIe 17편 목차]]에서 부팅부터 따라가거나 [[NVMe]]와 [[PCIe]]의 4 KiB 사례를 나란히 읽는다.
- 펌웨어 경로는 [[06 NVMe SQE와 Read Write 명령 해독|명령 해독]] → [[08 PRP와 페이지 경계 및 PRP List|버퍼 찾기]] → [[10 PCIe TLP와 Memory Read Write 및 Completion|트랜잭션]] → [[13 NVMe CQE와 Phase Tag 및 Status|완료 해독]] 순서다.
- 검증 경로는 [[11 PCIe MPS와 MRRS 및 전송 분할|패킷 수 계산]], [[15 Flush와 FUA 및 쓰기 영속성|영속성 판정]], [[16 PCIe AER와 NVMe Timeout 및 Reset|시간 초과 복구]], [[17 PCIe ASPM과 NVMe APST|유휴 후 지연]]에서 증상을 골라 본다.

### SSD 펌웨어와 NAND Flash

- [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NAND Flash|NAND Flash 13편 목차]] · [[NAND Flash와 NOR Flash의 차이]]에서 셀을, [[SSD 기본 원리와 구조]]에서 4 KiB 쓰기를 본다.
- FTL-GC의 물리 제약을 확인하려면 [[04 NAND Page와 Block 및 OOB|Page와 Block 및 OOB]] → [[07 NAND Program과 ISPP 및 기록 순서|Program과 ISPP]] → [[08 NAND Erase와 PE Cycle 및 블록 회수|Erase와 P/E Cycle]] → [[13 Bad Block과 BBT 및 대체 블록|Bad Block과 BBT]] 순서로 읽는다.
- 느린 읽기의 원인을 검토하려면 [[06 NAND Read와 감지 및 데이터 전송|NAND Read]] → [[09 NAND Retention과 데이터 보존|Retention]] → [[10 Read Disturb와 Program Interference|Read Disturb와 Program Interference]] → [[ECC]] → [[12 Read Retry와 NAND 지연 꼬리|Read Retry]] 순서로 본다.

### SSD 펌웨어와 FTL 및 복구

[[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#FTL과 복구|FTL과 복구 15편 목차]] · [[SSD FTL-GC White-box Validation Lab|프로젝트 결과로 출발]]

- **주소 추적**: [[01 L2P와 P2L 매핑 불변식|매핑 왕복]] → [[02 Out-of-place Update와 덮어쓰기|덮어쓰기]] → [[03 DFTL과 주소 변환 캐시|주소 캐시]] → [[04 TRIM과 무효화 이후의 복구|TRIM]]. 마지막에는 표에서 사라진 주소와 NAND에서 지운 위치를 구별한다.
- **회수 비용**: [[05 OP와 GC 예비 공간|예비 공간]] → [[06 GC 희생 블록과 복사 비용|복사 비용]] → [[07 PVB와 지연 보정의 판단 경계|PVB 보정]]. 선택 비용과 옮긴 페이지 수를 따로 센다.
- **장애 분석**: [[08 Checkpoint와 Journaling|기준점]] → [[09 페이지 이동과 커밋 마커|이동 마커]] → [[10 Payload Checkpoint와 재시작|내용 복원]] → [[11 PBBT 두 사본과 Torn Write|불량 표]] → [[12 유효 페이지 손실과 미러 복구|미러]]. 복원한 바이트를 읽어도 되는 근거를 말해 본다.
- **프로젝트 확장**: [[13 요청 재시도와 중복 실행 방지|재시도]] → [[14 ACK와 요청 기록 회수|기록 회수]] → [[15 컨트롤러 소유권과 외부 펜싱|소유권]]. 중복 실행과 권한 없는 쓰기는 서로 다른 오류다.

### SSD 펌웨어 디버깅

[[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#디버깅|디버깅 12편 목차]] · [[SSD FTL-GC White-box Validation Lab|White-box 결과로 돌아가기]]

1. **한 건을 재현한다**: [[01 최소 재현과 실패 판정 기준|최소 입력과 정답]] → [[02 ELF와 디버그 심볼 및 최적화|ELF와 심볼]] → [[03 GDB 조건부 Breakpoint|조건부 중단점]] → [[04 Watchpoint와 매핑 변경 추적|변경 감시]].
2. **한 요청의 경로를 복원한다**: [[05 Call Stack과 비동기 요청 추적|호출 스택]] → [[06 JTAG와 레지스터 및 메모리 관찰|JTAG와 레지스터]] → [[07 로그와 이벤트 Trace 및 유실 판독|이벤트 연결과 유실]].
3. **판정이 맞는지 검증한다**: [[08 Assert와 FTL 불변식|불변식]] → [[09 Fault Injection과 음성 대조군|결함 주입]] → [[10 Core Dump와 장애 사후 분석|사후 분석]] → [[11 Watchdog과 진행 정지 진단|진행 정지]].
4. **결과를 설명한다**: [[12 가상 시간 Trace로 매핑 지연 디버깅|425 µs와 430 µs의 차이]]를 읽은 뒤 [[10 Payload Checkpoint와 재시작]]과 비교한다. 지금 보이는 값과 다시 켰을 때 살아남는 값에 각각 어떤 증거가 필요한지 정리한다.

### Phase 1: 상태와 흐름 제어

1. [[01 FSM과 SSD 상태 전이]]
2. [[02 Valid Ready Handshake와 Backpressure]]
3. `03 FIFO Buffer Queue와 Backpressure` (예정)

목표: 한 요청이 어느 상태에 있고, producer와 consumer 속도가 다를 때 왜 stall이 필요한지 설명한다.

### Phase 2: 요청 이동과 자원 선택

4. `04 Bus와 Interface Transaction` (예정)
5. `05 DMA와 Descriptor` (예정)
6. `06 Arbitration과 Scheduling` (예정)

목표: host memory의 command/data가 controller로 이동하고, 여러 요청 중 누가 내부 자원을 먼저 쓰는지 설명한다.

### Phase 3: 동시성과 진행 보장

7. `07 Concurrency Parallelism과 Event-driven Model` (예정)
8. `08 Deadlock Starvation Livelock` (예정)

목표: queueing, pipelining, 실제 병렬 자원과 단순 Python thread를 구분하고 starvation이 tail latency와 free-block shortage로 이어지는 과정을 설명한다.

### Phase 4: 검증 구조

9. `09 Testbench Reference Model Scoreboard` (예정)
10. `10 Assertion과 Invariant` (예정)
11. `11 Coverage와 Corner Case` (예정)
12. `12 Reset Timeout Fault Recovery` (예정)

목표: 테스트 개수와 coverage, invariant와 assertion, expected result와 scoreboard를 구분한다.

### Phase 5: SSD 통합

13. `13 SSD Controller Request Pipeline` (예정)
14. `14 Queue and GC Interference Practice` (예정)

목표: 새 simulator를 크게 만드는 것이 아니라 기존 [[Request Timing MVP]]와 [[Resource Contention MVP]]를 다시 읽고, 배운 구조가 현재 model에서 어디까지 구현되었는지 설명한다.

## 기존 Vault와의 연결

| 이번 학습 개념 | 먼저 연결할 기존 노트 | 연결 질문 |
| --- | --- | --- |
| FSM / commit / recovery | [[FTL]], [[Durable Request Replay]] | 언제 state가 durable해지고 ACK 가능한가? |
| FIFO / queue / QD | [[Queue Depth]], [[Request Timing MVP]] | outstanding request와 내부 FIFO depth는 어떻게 다른가? |
| Arbitration / contention | [[Resource Contention MVP]] | host I/O와 GC가 같은 resource를 원하면 누가 기다리는가? |
| Scheduling / tail | [[p99 latency]], [[SSD QoS]] | 평균 처리량이 같아도 어떤 요청이 오래 기다리는가? |
| Invariant / recovery | [[FTL Metadata Recovery and Bad Block Handling]] | restart 뒤에도 반드시 참이어야 하는 조건은 무엇인가? |
| Protocol / host path | [[SSD 통신 프로토콜]], [[SSD Host Device Path]] | host queue부터 NAND까지 어느 층을 관찰하고 있는가? |

## 노트를 공부하는 방법

각 노트는 다음 순서로 사용한다.

1. 한 문장 정의와 쉬운 비유를 읽는다.
2. signal/state 표를 손으로 다시 그린다.
3. SSD 예시에서 정상 흐름을 말로 설명한다.
4. 실패 사례에서 어떤 invariant가 깨지는지 찾는다.
5. 확인 문제의 `내 답변`을 먼저 작성한다.
6. 기존 프로젝트 trace나 test에서 실제 예를 찾는다.

## 출처를 읽는 기준

- **표준/공식 문서 사실:** NVMe queue 동작, AXI VALID/READY 규칙처럼 문서가 직접 정의한 내용이다.
- **vendor 구현 지침:** FPGA synthesis, reset, safe-state 같은 설계 권고다. 모든 ASIC/SSD 구현의 유일한 방식은 아니다.
- **SSD 학습용 적용:** 공개되지 않은 실제 controller 구현을 주장하지 않고, 개념을 이해하기 위해 만든 bounded model이다.
- **내 프로젝트 evidence:** Python simulator와 fio 결과에서 직접 관찰한 범위만 주장한다.

## 현재 진행 상태

- [x] 전체 학습 지도
- [x] [[01 FSM과 SSD 상태 전이]]
- [x] [[02 Valid Ready Handshake와 Backpressure]]
- [ ] FIFO / Buffer / Queue
- [ ] Bus transaction
- [ ] DMA
- [ ] Arbitration / Scheduling
- [ ] Concurrency / event-driven model
- [ ] Deadlock / starvation / livelock
- [ ] Verification basics
- [ ] Assertion / invariant
- [ ] Coverage
- [ ] Reset / timeout / fault recovery
- [ ] SSD controller pipeline 통합
- [ ] 기존 FTL-GC model 적용 실습

## 공식 출처

- [NVM Express Specifications](https://nvmexpress.org/specifications/)
- [NVM Express Base Specification 2.1](https://nvmexpress.org/wp-content/uploads/NVM-Express-Base-Specification-Revision-2.1-2024.08.05-Ratified.pdf)
- [NVMe over PCIe Transport Specification](https://nvmexpress.org/specification/nvme-over-pcie-transport-specification/)
- [Arm AMBA AXI and ACE Protocol Specification](https://developer.arm.com/-/media/Arm%20Developer%20Community/PDF/IHI0022H_amba_axi_protocol_spec.pdf)
- [AMD Vivado Synthesis UG901 - FSM Description](https://docs.amd.com/r/2022.2-English/ug901-vivado-synthesis/FSM-Description)
- [Intel Quartus Design Recommendations - State Machine HDL Guidelines](https://www.intel.com/content/www/us/en/docs/programmable/683082/25-1/state-machine-hdl-guidelines.html)

## 관련 노트

- [[SSD 허브]]
- [[10 Concepts]]
- [[SSD FTL-GC White-box Validation Lab]]
- [[SSD Mini Lab 프로젝트 허브]]
- [[SSD 통신 프로토콜]]
- [[SSD Host Device Path]]
