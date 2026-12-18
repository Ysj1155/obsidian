---
title: SSD 기본 원리와 구조
tags:
  - concept
  - ssd
  - nand
  - firmware
type: concept
status: growing
domain: SSD
updated: 2026-12-18
---

# SSD 기본 원리와 구조

## SSD?

PC에서는 같은 주소에 4 KiB를 쓰고 나중에 다시 덮어쓸 수 있다. NAND에서는 이미 기록한 페이지를 같은 방식으로 자유롭게 바꿀 수 없다. **SSD 컨트롤러는 호스트가 보는 논리 주소를 유지하면서 그 아래 물리 위치와 데이터 이동을 관리한다.** 이 노트는 NAND 기반 SSD의 요청 한 건을 따라간다.

> [!tip] 학습 경로
> [[NAND Flash와 NOR Flash의 차이|NAND와 NOR 비교]] · [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NAND Flash|NAND Flash 심화 13편 목차]] · [[10 Concepts/FTL|FTL 주소 변환]]

## SSD 구조

![[Pasted image 20260305164445.png]]

```text
호스트 명령 → 호스트 인터페이스 → 명령 해석 → 주소 변환과 요청 스케줄링
호스트 버퍼 ↔ DMA ↔ 컨트롤러 데이터 버퍼 ↔ ECC 경로 ↔ NAND 채널 ↔ 배열
```

윗줄은 어디에 무엇을 할지 정하는 제어 흐름, 아랫줄은 실제 바이트가 움직이는 경로다. 제품에 따라 버퍼 일부를 우회하거나 여러 단계를 동시에 처리한다.

### NAND Flash Memory

셀은 전하 상태에 따라 달라지는 문턱전압을 이용한다. 비휘발성은 외부 전력을 계속 공급하지 않아도 상태를 유지하는 성질이다. 보관 시간, 마모, 온도와 이웃 동작에 따라 상태를 잘못 판독할 수 있으므로 [[ECC]]와 재시도가 필요하다. 셀당 상태 수는 [[02 SLC MLC TLC QLC와 pSLC 캐시|SLC부터 QLC까지]], 배열과 채널의 관계는 [[03 NAND Channel과 Die 및 Plane 병렬성|Channel과 Die 및 Plane]]에서 본다.

### 컨트롤러

펌웨어는 명령의 범위를 해석하고, 버퍼 및 슬롯을 확보하고, NAND에 보낼 작업과 그 순서를 정한다. DMA, 오류 정정, 플래시 인터페이스 같은 전용 회로와 협력한다. [[SSD Garbage Collection]]은 재사용할 공간을 만들고 [[SSD Wear Leveling]]은 마모가 특정 블록에 집중되는 문제를 다룬다. [[TRIM]]은 호스트가 더 이상 사용하지 않는 논리 범위를 알리는 경로다.

### DRAM/HMB

컨트롤러의 SRAM이나 장치 DRAM에는 매핑 표, 요청 상태, 데이터 버퍼 등이 놓일 수 있다. HMB는 지원되는 NVMe 구성에서 호스트가 컨트롤러용으로 제공하는 메모리다. 호스트 파일 캐시나 SSD 내부의 비휘발성 pSLC 공간과 구별한다. DRAM이 있다는 사실만으로 특정 쓰기가 DRAM에 머문 채 완료됐다고 추론할 수 없다. [[DRAM]] · [[04 Cache와 FTL 데이터 버퍼]]

### PCIe와 SATA, NVMe와 AHCI

로컬 NVMe SSD에서는 [[PCIe]]가 트랜잭션을 운반하고 [[NVMe]]가 명령과 큐의 규칙을 정한다. SATA 경로에서는 ATA 명령을 사용하고 AHCI는 호스트 소프트웨어가 SATA 호스트 컨트롤러를 다루는 인터페이스다. SSD 안쪽에서 플래시 칩과 대화하는 [[05 ONFI와 NAND 명령 및 주소 사이클|ONFI와 주소]]는 이들과 별개다. [[SSD 통신 프로토콜]]

## SSD 작동 원리

### 데이터 쓰기

512 B 논리 블록을 사용하는 namespace에서 LBA 200~207을 덮어쓴다. 내부적으로 16 KiB씩 매핑하는 교육용 예시이고 한 단위에 32개 LBA가 들어간다.

| 범위 | 크기 | 새 매핑에서 필요한 데이터 |
|---|---:|---|
| 192~199 | 4 KiB | 변경 전의 유효한 앞부분 |
| 200~207 | 4 KiB | 호스트가 보낸 새 값 |
| 208~223 | 8 KiB | 변경 전의 유효한 뒷부분 |

1. **범위 계산**. `200 ÷ 32`의 몫은 6, 나머지는 8이다. 내부 슬라이스 6의 바이트 오프셋 4096부터 4096바이트를 교체한다.
2. **데이터 준비**. 호스트에서 4 KiB를 수신한다. 전체 단위를 다시 써야 하고 나머지 12 KiB가 유효하다면 버퍼에 있는 값 또는 기존 위치의 읽기 결과로 채운다.
3. **새 위치 기록**. 허용된 목적지에 프로그램을 요청한다. 실패하면 옛 데이터 보존, 다른 위치로의 재시도와 오류 처리가 필요하다. [[07 NAND Program과 ISPP 및 기록 순서|Program과 ISPP]]
4. **새 버전 선택**. 정상 동작과 장애 복구에서 어느 사본을 선택할지 일관되게 관리한다. 옛 위치를 무효화하는 것과 셀을 소거하는 시점을 분리한다.

이 조건에서 실제로 16 KiB 전체를 한 번 프로그램했다면 이 부분만의 기록량 비는 16/4=4다. 다른 쓰기를 합치거나 더 작은 단위를 따로 배치하면 달라진다. 제품의 장기 [[Write Amplification Factor|WAF]]를 이 한 건으로 확정하지 않는다.

호스트 완료 시점은 캐시와 [[15 Flush와 FUA 및 쓰기 영속성|영속성 조건]]에 달려 있다. 위 순서는 의존성을 설명한 것이며 호스트 완료가 항상 물리 프로그램 이후라는 뜻은 아니다.

### 데이터 읽기

같은 범위를 다시 읽으면 우선 현재 유효한 버전을 찾는다. SSD 버퍼에 최신 데이터가 있다면 NAND를 읽지 않아도 된다. 없다면 위치를 변환하고 [[06 NAND Read와 감지 및 데이터 전송|배열 감지와 전송]]을 수행한다. 오류가 남으면 [[11 LDPC와 Hard Soft Decoding|LDPC]]와 [[12 Read Retry와 NAND 지연 꼬리|Read Retry]]가 지연에 관여할 수 있다. 호스트는 요청한 범위만 받는다.

애플리케이션이 1바이트를 읽었다고 SSD에 1바이트 명령이 내려가거나 반드시 한 페이지를 읽는 것은 아니다. 호스트 캐시에서 끝나기도 하고 파일시스템의 미리 읽기로 더 큰 요청이 내려가기도 한다. [[SSD Host Device Path]]의 관찰 경계를 적용한다.

### 데이터 삭제

파일 삭제, discard 전달, FTL 무효화, NAND 블록 소거는 각자 다른 사건이다. 공간 회수 과정에서 보존할 페이지를 옮기고 읽기 의존성을 정리한 뒤 블록을 소거한다. 소거 실패 시에는 [[13 Bad Block과 BBT 및 대체 블록|Bad Block과 BBT]]까지 확인한다. TRIM 완료를 물리적 보안 삭제로 간주하지 않는다.

## 펌웨어 코드로 따라가기

| 함수 | 읽을 때 할 질문 |
|---|---|
| [ReqTransNvmeToSlice](https://freshliver.github.io/ocp-fw/request__transform_8c_source.html) | NLB가 실제 개수로 바뀌고 첫 조각이 정해지는 줄은? |
| [CheckDataBufHit](https://freshliver.github.io/ocp-fw/data__buffer_8c_source.html) | 같은 해시 버킷에서 어떤 주소를 추가로 비교하는가? |
| [IssueNandReq](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html) | READ와 READ_TRANSFER는 하드웨어에 어떤 일을 맡기는가? |
| [EraseBlock](https://freshliver.github.io/ocp-fw/address__translation_8c_source.html) | 소프트웨어의 free 표시와 실제 소거 성공을 어떻게 구분할까? |

공개 Cosmos+의 함수 분해를 따라가는 예시다. 위 512 B 및 16 KiB 조합이 그 보드에 설정되어 있다고 가정하지 않는다.

## 스스로 확인하기

1. 같은 4 KiB를 LBA 220부터 쓰면 몇 개의 슬라이스에 걸칠까?
2. ECC 성공인데 옛 데이터가 읽혔다면 어떤 자료를 대조할까?

> [!answer]- 해설
> 1. 220~223과 224~227 두 조각이다. [[04 NAND Page와 Block 및 OOB|Page와 Block 및 OOB]]
> 2. 명령 범위, 버퍼 및 매핑의 주소와 세대, GC 이동과 최종 공개 순서를 본다. [[06 Race Condition과 GC의 오래된 매핑]]

## 출처와 참고

- [NAND 오류와 복구 연구](https://arxiv.org/pdf/1706.08642) · [ONFI 5.1](https://onfi.org/files/onfi_5_1_final_1%2C-d-%2C0%20%281%29.pdf) · [NVM Express 규격 모음](https://nvmexpress.org/specifications/)
- 이전 노트에서 참고한 배경 자료 · [출처1](https://horong01.tistory.com/entry/SSD%EC%9D%98-%EA%B8%B0%EB%B3%B8-%EC%9B%90%EB%A6%AC%EC%99%80-%EA%B5%AC%EC%A1%B0) · [출처2](https://blog.naver.com/ohmydata00/221183027428)
