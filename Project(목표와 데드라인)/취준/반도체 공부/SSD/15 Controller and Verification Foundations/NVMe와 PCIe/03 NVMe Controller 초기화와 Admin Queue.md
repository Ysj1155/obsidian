---
title: 03 NVMe Controller 초기화와 Admin Queue
aliases:
  - Controller 초기화
  - 컨트롤러 활성화와 관리 큐
tags:
  - ssd
  - firmware
  - nvme
  - pcie
  - admin-queue
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 03 NVMe Controller 초기화와 Admin Queue

[[02 PCIe BAR와 Bus Master 및 DMA 주소|이전 · BAR와 Bus Master]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NVMe와 PCIe|NVMe와 PCIe 목차]]  ·  [[04 Identify와 Namespace 및 LBA Format|다음 · Identify]]

> [!question] 첫 명령을 보내기 전에 큐를 어떻게 만들까?

## 첫 번째 큐를 만드는 명령은 어디에 넣을까?

일반 I/O 큐를 만들려면 Create I/O Queue 계열의 관리 명령이 필요하다. 그 명령을 담을 Admin Queue는 레지스터로 구성한다. 호스트가 메모리를 준비해 크기와 주소를 컨트롤러에 알려 주므로 이미 작동하는 관리 큐가 없어도 출발할 수 있다.

| BAR 오프셋 | 이름 | 첫 확인 항목 |
|---|---|---|
| `00h` | CAP | 최대 I/O 큐 크기 MQES, 페이지 크기 범위, DSTRD, 시간 관련 정보 |
| `08h` | VS | 보고된 버전과 사용할 규격 |
| `14h` | CC | EN, MPS, 명령 집합, I/O 엔트리 크기 설정 |
| `1Ch` | CSTS | 준비 RDY와 치명적 오류 CFS |
| `24h` | AQA | 관리 CQ와 SQ의 엔트리 수를 각각 0 기반으로 표현 |
| `28h, 30h` | ASQ, ACQ | 관리 큐 시작 DMA 주소 |

## 호스트와 컨트롤러를 나란히 읽기

일반적인 비활성 상태에서 시작한다. 이미 켜져 있다면 규격의 비활성화 절차와 RDY 전환을 먼저 따른다. 활성화된 큐 주소를 실행 도중 임의로 바꿔서는 안 된다.

- **호스트**. Linux `nvme_pci_configure_admin_queue`는 Admin 큐를 준비하고 AQA, ASQ, ACQ를 쓴 다음 `nvme_enable_ctrl`을 호출한다. 코어 코드는 설정값을 조립하고 준비 상태를 기다린다.
- **컨트롤러**. Cosmos+ `nvme_main`의 WAIT_CC_EN 분기는 활성화 조건을 확인하고 `set_nvme_admin_queue(1, 1, 1)`과 `set_nvme_csts_rdy(1)`을 거쳐 RUNNING으로 간다.

CC.EN은 호스트의 요청이고 CSTS.RDY는 장치가 보고하는 상태다. RDY=1은 관리 명령을 시작할 중요한 조건이지만 접근 가능한 namespace나 I/O CQ가 이미 있다는 뜻은 아니다. 시간 제한을 평가할 때에는 적용 규격과 컨트롤러의 준비 시간 기능을 함께 확인한다.

## 크기 필드 셋을 구별하기

AQA의 ASQS는 하위 12비트, ACQS는 27:16이다. 두 큐에 32개씩 배정하면 각각 31을 적는다. 반면 CC의 IOSQES와 IOCQES는 바이트 크기의 2진 지수다.

```c
#include <assert.h>
#include <stdio.h>
int main(void) {
    unsigned aqa = (31u << 16) | 31u;
    unsigned sq = (aqa & 0xfffu) + 1u;
    unsigned cq = ((aqa >> 16) & 0xfffu) + 1u;
    assert(sq == 32 && cq == 32);
    printf("AQA=%08x admin=%u/%u io_bytes=%u/%u\n",
           aqa, sq, cq, 1u << 6, 1u << 4);
}
```

`AQA=001f001f admin=32/32 io_bytes=64/16`이다. 뒤의 64와 16은 통상적인 NVM I/O 설정 예다. AQA에서 계산한 관리 큐 엔트리 수와 단위가 다르다.

## 스스로 확인하기

1. CC.EN=1, RDY=0인 스냅샷 하나만으로 고장인가?
2. RDY=1이지만 Identify 완료가 없다면?

> [!answer]- 해설
> 1. 경과 시간과 CFS, 초기화 진행 및 리셋 이력이 필요하다.
> 2. Admin SQ 메모리, doorbell, 명령 fetch, 응답 버퍼와 CQ 게시를 차례로 추적한다.

## 출처와 읽을 곳

- [NVM Express · Base 2.3](https://nvmexpress.org/wp-content/uploads/NVM-Express-Base-Specification-Revision-2.3-2025.08.01-Ratified.pdf) Controller Properties와 Controller Initialization을 검색한다.
- [NVM Express · PCIe Transport 1.0](https://nvmexpress.org/wp-content/uploads/NVMe-over-PCIe-Transport-Specification-1_0-2021.06.02-Ratified-1.pdf) 메모리 기반 속성의 위치와 큐 설정을 본다.
- [Linux v6.16 · host/pci.c](https://raw.githubusercontent.com/torvalds/linux/v6.16/drivers/nvme/host/pci.c) 1846~1850행의 쓰기 순서를 확인한다.
- [Linux v6.16 · host/core.c](https://raw.githubusercontent.com/torvalds/linux/v6.16/drivers/nvme/host/core.c) `nvme_enable_ctrl`이 처리하는 조건을 읽는다.
- [Cosmos+ · nvme_main.c](https://freshliver.github.io/ocp-fw/nvme__main_8c_source.html) 97~105행에서 준비 상태를 올리는 시점을 본다.

개념으로 돌아가기 · [[NVMe]] · [[PCIe]]
