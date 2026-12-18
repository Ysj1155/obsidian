---
title: 13 NVMe CQE와 Phase Tag 및 Status
aliases:
  - CQE와 Phase Tag
  - 완료 엔트리와 오류 상태
tags:
  - ssd
  - firmware
  - nvme
  - pcie
  - cqe
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 13 NVMe CQE와 Phase Tag 및 Status

[[12 PCIe Flow Control과 Tag 및 Replay|이전 · Flow Control과 Replay]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NVMe와 PCIe|NVMe와 PCIe 목차]]  ·  [[14 MSI-X와 Polling 및 Interrupt Coalescing|다음 · MSI-X와 Polling]]

> [!question] 오래된 슬롯과 새 완료를 어떻게 구별할까?

## 완료 큐에서 가장 먼저 읽는 한 비트

호스트는 CQ를 만들 때 메모리를 0으로 초기화하고 첫 새 엔트리의 phase를 1로 기대한다. 컨트롤러는 첫 바퀴에서 1, 다음 바퀴에서 0을 넣는다. 호스트도 마지막 칸을 소비하고 처음으로 돌아갈 때 기대값을 뒤집는다. 따라서 **P=0도 정상적인 새 완료**일 수 있다.

Linux `nvme_cqe_pending`은 현재 head의 status 하위 비트와 `cq_phase`를 비교한다. 새 엔트리라면 `dma_rmb()` 이후 나머지 내용을 읽는 경로가 보인다. 이전 바퀴의 CID가 그럴듯해도 먼저 새 완료인지 확인한다. [[08 Memory Barrier와 명령 공개 순서]]의 소비자 쪽 사례다.

## 16바이트 CQE 해독

기본 NVM I/O 완료를 CPU 정수로 변환한 뒤 읽는다. DW0~1의 의미는 명령별로 확인한다.

| 위치 | 예시 | 해석 |
|---|---|---|
| DW2 상위 16비트 | 2 | 원래 SQID |
| DW2 하위 16비트 | 1 | SQHD, 소비 위치의 보고 |
| DW3 하위 16비트 | 42 | 원래 CID |
| DW3 상위 16비트 | `0x8005` | phase까지 포함한 원시 상태 워드 |

16비트 원시 상태에서 P는 비트 0, SC는 8:1, SCT는 11:9다. 13:12는 CRD, 14는 More, 15는 DNR이다. 드라이버가 phase를 제거하고 오른쪽으로 한 칸 민 값을 로그로 찍기도 하므로 어느 형식인지 먼저 확인한다.

Cosmos+의 `set_auto_nvme_cpl`은 내부 명령 슬롯을 받아 완료 정보를 하드웨어에 넘긴다. 완성된 호스트 CQE 전체를 C 함수가 직접 작성한다고 가정하면 슬롯과 CID를 혼동할 수 있다.

## 상태를 코드로 분해하기

```c
#include <assert.h>
#include <stdio.h>
int main(void) {
    unsigned dw2 = 0x00020001u, dw3 = 0x8005002au;
    unsigned s = dw3 >> 16;
    unsigned sc = (s >> 1) & 255u, sct = (s >> 9) & 7u;
    assert((s & 1u) && sc == 2 && sct == 0);
    printf("SQ=%u CID=%u SQHD=%u SCT=%u SC=%u DNR=%u\n",
           dw2 >> 16, dw3 & 65535u, dw2 & 65535u, sct, sc, s >> 15);
}
```

`SQ=2 CID=42 SQHD=1 SCT=0 SC=2 DNR=1`이다. 이 독립 오류 예제는 Generic의 Invalid Field in Command에 해당한다. DNR이 설정됐으므로 같은 명령을 그대로 반복하기 전에 유효하지 않은 필드부터 찾는다. SQHD=1은 CID 42까지 모든 명령이 성공했다는 뜻이 아니다.

## 스스로 확인하기

1. 원시 상태가 `0x0001`이면 SC가 1일까?
2. CQ 1에 SQ 1과 2가 연결됐다. CID가 같으면 무엇으로 구별할까?

> [!answer]- 해설
> 1. P=1, SCT=0, SC=0이다. 현재 기대 phase가 1인 경우 새 성공 완료다.
> 2. SQID와 CID를 묶는다. 리셋 전후를 비교할 때에는 같은 큐 구성 세대인지도 확인한다.

## 출처와 읽을 곳

- [NVM Express · Base 2.3](https://nvmexpress.org/wp-content/uploads/NVM-Express-Base-Specification-Revision-2.3-2025.08.01-Ratified.pdf) Completion Queue Entry, Status Field 및 Generic Command Status 표를 순서대로 본다.
- [Linux v6.16 · host/pci.c](https://raw.githubusercontent.com/torvalds/linux/v6.16/drivers/nvme/host/pci.c) `nvme_cqe_pending`, `cq_phase` 반전과 `dma_rmb`를 확인한다.
- [Cosmos+ · host_lld.c](https://freshliver.github.io/ocp-fw/host__lld_8c_source.html) `set_auto_nvme_cpl`의 인자를 확인한다.

개념으로 돌아가기 · [[NVMe]] · [[PCIe]]
