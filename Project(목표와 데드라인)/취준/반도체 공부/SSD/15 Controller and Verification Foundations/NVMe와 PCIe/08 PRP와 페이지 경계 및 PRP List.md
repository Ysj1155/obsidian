---
title: 08 PRP와 페이지 경계 및 PRP List
aliases:
  - PRP
  - 물리 영역 페이지 목록
tags:
  - ssd
  - firmware
  - nvme
  - pcie
  - prp
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 08 PRP와 페이지 경계 및 PRP List

[[07 Doorbell과 원형 큐의 공개 순서|이전 · Doorbell]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NVMe와 PCIe|NVMe와 PCIe 목차]]  ·  [[09 SGL과 분산 버퍼 검증|다음 · SGL]]

> [!question] 똑같은 4 KiB 요청에 포인터가 두 개 필요한 이유는?

## PCIe SSD가 호스트 데이터 버퍼를 찾아가는 지도

PRP(Physical Region Page)는 컨트롤러가 접근할 호스트 메모리 위치를 페이지 단위로 기술한다. 여기서 페이지 크기 P는 `2^(12 + CC.MPS)` 바이트다. NAND 페이지나 LBA 크기와는 독립적이다. IOMMU를 쓰면 아래 숫자는 장치가 보는 DMA 주소로 해석한다.

CC.MPS=0이라 P=4096이다. PRP1=`0x100F80`의 하위 12비트는 `0xF80`, 즉 3968이다. 첫 페이지에는 128바이트만 남았다. 나머지 메모리가 연속된다고 추측하지 않고 아래 기준으로 PRP2를 해석한다.

| 요청 길이 | 첫 페이지 이후 남은 길이 | PRP2 의미 |
|---:|---:|---|
| 128 B | 0 | 이 전송에는 불필요 |
| 4096 B | 3968 B | 두 번째 데이터 페이지 시작 |
| 4224 B | 4096 B | 여전히 두 번째 데이터 페이지 시작 |
| 4225 B | 4097 B | 둘 이상의 페이지 주소를 담은 목록을 가리킴 |
| 8192 B | 8064 B | 목록에 데이터 페이지 주소 2개 필요 |

4225는 경계를 보기 위한 바이트 단위 계산이다. 512 B 블록의 NVM Read로 이 길이를 요청할 수는 없다. 실제 4 KiB 예제에서 PRP2=`0x300000`이면 두 구간은 `0x100F80~0x100FFF`와 `0x300000~0x300F7F`다.

## 목록도 한 페이지를 넘을 수 있다

페이지 시작에 놓인 4 KiB 목록에는 8바이트 항목 512개가 들어간다. 다음 목록이 필요하면 마지막 칸은 연결 포인터다. 따라서 남은 데이터 페이지가 513개라면 첫 목록에 511개와 연결 하나, 다음에 데이터 주소 2개를 둔다. 첫 목록 자체는 8바이트 정렬된 페이지 중간에서 시작할 수 있어 실제 용량을 다시 계산한다. 목록 안의 데이터 페이지 주소는 페이지 경계에 맞아야 한다.

Linux `nvme_pci_setup_prps`가 마지막 주소를 다음 목록 첫 칸으로 옮기고 링크를 넣는 부분을 보자. Cosmos+ 읽기와 쓰기 코드의 정렬 ASSERT는 해당 구현의 검사다. 목록 전체의 유효성이나 범용 규격 준수를 증명하지 않는다.

```c
#include <assert.h>
#include <stdio.h>
static unsigned extra(unsigned offset, unsigned bytes) {
    unsigned first = 4096u - offset;
    if (bytes <= first) return 0;
    return 1u + (bytes - first - 1u) / 4096u;
}
int main(void) {
    assert(extra(0,4096) == 0 && extra(3968,4224) == 1);
    assert(extra(3968,4225) == 2);
    printf("4KiB=%u 8KiB=%u\n", extra(3968,4096), extra(3968,8192));
}
```

`4KiB=1 8KiB=2`는 첫 페이지 이후 필요한 데이터 페이지 수다. 함수는 유효한 페이지 내 오프셋을 전제로 한다.

## 스스로 확인하기

1. 페이지에 맞춘 8 KiB라면 PRP2가 목록인가?
2. I/O SQ의 head가 전진하면 그 명령의 데이터 PRP 목록을 즉시 재사용할 수 있을까?

> [!answer]- 해설
> 1. P=4 KiB라면 추가 페이지가 하나라 직접 가리킨다.
> 2. 명령 소비 뒤에도 엔진이 목록을 참조할 수 있다. 정상 경로에서는 해당 명령 완료까지 유지한다. 큐 자체를 기술하는 목록은 수명이 더 길다.

## 출처와 읽을 곳

- [NVM Express · Base 2.3](https://nvmexpress.org/wp-content/uploads/NVM-Express-Base-Specification-Revision-2.3-2025.08.01-Ratified.pdf) PRP List와 그림 111~112에서 연결 및 오프셋 규칙을 본다.
- [NVM Express · PCIe Transport 1.0](https://nvmexpress.org/wp-content/uploads/NVMe-over-PCIe-Transport-Specification-1_0-2021.06.02-Ratified-1.pdf) 명령별 자원 재사용 시점과 큐 목록 예외를 확인한다.
- [Linux v6.16 · host/pci.c](https://raw.githubusercontent.com/torvalds/linux/v6.16/drivers/nvme/host/pci.c) `nvme_pci_setup_prps`의 목록 연결을 본다.
- [Cosmos+ · nvme_io_cmd.c](https://freshliver.github.io/ocp-fw/nvme__io__cmd_8c_source.html) PRP 정렬 조건을 Read와 Write에서 비교한다.

개념으로 돌아가기 · [[NVMe]] · [[PCIe]]
