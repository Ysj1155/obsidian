---
title: 02 PCIe BAR와 Bus Master 및 DMA 주소
aliases:
  - BAR와 Bus Master
  - 주소 공간과 버스 마스터
tags:
  - ssd
  - firmware
  - nvme
  - pcie
  - bar
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 02 PCIe BAR와 Bus Master 및 DMA 주소

[[01 PCIe Link Training과 LTSSM|이전 · Link Training]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NVMe와 PCIe|NVMe와 PCIe 목차]]  ·  [[03 NVMe Controller 초기화와 Admin Queue|다음 · Controller 초기화]]

> [!question] 레지스터는 읽히는데 SSD가 SQ를 못 읽는 이유는?

## 같은 장치에 두 방향의 접근이 있다

호스트가 SSD 상태 레지스터를 읽는 데 성공했다. 이어 SSD가 호스트 메모리의 명령을 가져오려 한다. 왕복이 모두 되리라 기대하기 쉽지만 이번에는 요청을 시작하는 쪽부터 다르다.

1. 열거 과정에서 호스트는 구성 공간(configuration space)을 읽어 PCI 함수와 요구 자원을 파악한다. `0000:03:00.0` 같은 표기는 도메인, 버스, 장치, 함수 번호다.
2. 플랫폼이 BAR(Base Address Register)에 대응하는 주소 범위를 배정한다. 드라이버가 그 자원을 매핑하면 [[03 MMIO와 장치 주소 공간|MMIO]]로 NVMe 속성에 접근할 수 있다. 64비트 BAR라면 구성 공간에서 두 DWORD를 사용한다.
3. 반대 방향에서는 PCI Command의 Bus Master Enable과 DMA 주소 매핑이 중요하다. SSD가 요청을 시작해도 IOMMU가 그 장치의 해당 주소 접근을 허용하지 않으면 정상 전송으로 이어지지 않는다.

### 주소를 적을 때 소유자를 붙이기

| 예시 값 | 누가 해석하는가 | 역할 |
|---|---|---|
| BAR 기준 `+0x1c` | 호스트 드라이버 | NVMe CSTS 위치 |
| `0x00400000` | SSD DMA 엔진이 보는 호스트 주소 | SQ의 시작 위치 |
| `0x10002000` | SSD 내부 데이터 경로 | 컨트롤러 쪽 임시 버퍼 예시 |
| LBA 200 | namespace 안의 논리 주소 | 저장 데이터의 위치 |

CPU 가상 주소와 장치의 DMA 주소가 어떤 시스템에서 같은 숫자로 보였더라도 서로 바꾸어 써도 된다는 보장은 없다. 매핑 방향, 길이, 수명도 주소 계약의 일부다.

## 실제로 어느 쪽 코드를 볼까?

Linux의 `nvme_pci_configure_admin_queue`는 큐의 DMA 주소를 ASQ와 ACQ에 쓴다. Cosmos+의 `dev_irq_handler`는 bus master 관련 사건이 오면 PCIe 함수 상태를 읽어 출력한다. SSD 쪽 `set_auto_rx_dma`의 `devAddr`는 컨트롤러 안에서 데이터를 받을 위치다. 이 세 줄을 하나의 포인터로 해석하면 데이터 경로를 거꾸로 읽게 된다.

## 명령 슬롯 위치 계산

여기서는 호스트에 연속 매핑한 SQ와 주소 변환이 단순한 예시 BAR를 가정한다. 정수만 계산하며 실제 장치에는 접근하지 않는다.

```c
#include <assert.h>
#include <stdio.h>
int main(void) {
    unsigned bar = 0x80000000u, sq_dma = 0x400000u;
    unsigned csts = bar + 0x1cu;
    unsigned entry = sq_dma + 3u * 64u;
    assert(entry == 0x4000c0u && csts == 0x8000001cu);
    printf("CSTS=%#x SQ[3]=%#x\n", csts, entry);
}
```

`CSTS=0x8000001c SQ[3]=0x4000c0`이다. 앞 주소에서 읽은 값이 정상이어도 뒤 주소에 대한 장치의 읽기가 성공했다는 증거는 없다.

## 스스로 확인하기

1. 컨트롤러 상태는 읽히는데 SQ fetch가 관찰되지 않는다. 어떤 근거를 더 모을까?
2. DMA 중에 호스트가 버퍼 매핑을 해제하면 왜 위험한가?

> [!answer]- 해설
> 1. SQ 등록 주소, tail 공개 여부, bus master 설정과 IOMMU 오류를 확인한다. 아직 읽기를 발행하지 않은 경우와 발행 후 실패한 경우를 구분한다.
> 2. 전송이 실패하거나 같은 주소로 새로 연결된 다른 버퍼를 건드릴 수 있다.

## 출처와 읽을 곳

- [Linux · PCI drivers](https://docs.kernel.org/PCI/pci.html) 장치 활성화, BAR 자원, bus mastering을 읽는다.
- [Linux · Dynamic DMA mapping Guide](https://docs.kernel.org/core-api/dma-api-howto.html) CPU 주소와 DMA 주소의 변환 그림을 본다.
- [Linux v6.16 · host/pci.c](https://raw.githubusercontent.com/torvalds/linux/v6.16/drivers/nvme/host/pci.c) ASQ와 ACQ에 기록하는 값을 확인한다.
- [Cosmos+ · host_lld.c](https://freshliver.github.io/ocp-fw/host__lld_8c_source.html) `busMaster` 분기와 `set_auto_rx_dma`를 대조한다.

개념으로 돌아가기 · [[NVMe]] · [[PCIe]]
