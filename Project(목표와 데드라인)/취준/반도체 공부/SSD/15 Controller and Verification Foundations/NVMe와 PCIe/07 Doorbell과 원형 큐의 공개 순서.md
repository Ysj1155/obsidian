---
title: 07 Doorbell과 원형 큐의 공개 순서
aliases:
  - Doorbell
  - 도어벨과 큐 포인터
tags:
  - ssd
  - firmware
  - nvme
  - pcie
  - doorbell
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 07 Doorbell과 원형 큐의 공개 순서

[[06 NVMe SQE와 Read Write 명령 해독|이전 · SQE]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NVMe와 PCIe|NVMe와 PCIe 목차]]  ·  [[08 PRP와 페이지 경계 및 PRP List|다음 · PRP]]

> [!question] tail이 7에서 1이 되면 몇 건을 제출한 걸까?

## 벨을 누르기 전에 무엇을 준비할까?

호스트의 SQ tail은 다음에 채울 위치다. 명령을 쓴 뒤 새 tail 값을 컨트롤러에 알려야 어디까지 가져갈 수 있는지 안다. 일반 MMIO 경로에서 이 알림을 doorbell이라고 부른다. 여기에는 명령이나 변경량 대신 **새 위치**를 쓴다. 반대 방향의 CQ에서는 호스트가 완료를 소비하고 새 head를 알린다.

8칸 SQ에 여유가 충분하다고 하자. 이전 tail은 7이다. 호스트가 슬롯 7에 CID 42를 쓰고 슬롯 0에 CID 43을 썼다. 두 명령을 한꺼번에 공개하면 새 tail은 1이다. 순환 경계를 넘었어도 컨트롤러는 7, 0 두 칸을 가져간다. head를 모르고 tail만으로 남은 공간을 계산할 수는 없다.

## BAR에서 주소를 직접 구하기

NVMe PCIe Transport의 일반 doorbell 영역은 BAR 기준 `0x1000`에서 시작한다. 간격은 `4 << CAP.DSTRD` 바이트다. 큐 y의 SQ tail은 `2y`번째, CQ head는 `2y+1`번째 간격에 있다. SQ 2가 CQ 1을 쓰더라도 두 레지스터의 주소는 각자의 번호로 계산한다. 간격이 커져도 쓰는 값 자체는 32비트다.

## 호스트 쓰기와 장치 내부 읽기

Linux `nvme_write_sq_db`에는 여러 제출을 모으는 조건과 doorbell buffer를 검사하는 분기가 있다. 드라이버 함수 호출 수와 MMIO 쓰기 수가 일대일이라고 단정하지 않는다. Cosmos+ `get_nvme_cmd`가 읽는 것은 컨트롤러 안에 준비된 FIFO와 SRAM이다. CPU가 호스트의 BAR 쓰기를 그대로 읽는 함수가 아니다.

SQE가 장치에 보이기 전에 새 tail이 공개되면 예전 슬롯을 가져갈 수 있다. [[08 Memory Barrier와 명령 공개 순서]]의 생산자 공개 규칙을 여기에 적용한다.

```c
#include <assert.h>
#include <stdio.h>
int main(void) {
    unsigned stride = 4u << 1;
    unsigned sq2 = 0x1000u + 4u * stride;
    unsigned cq1 = 0x1000u + 3u * stride;
    unsigned added = (1u + 8u - 7u) % 8u;
    assert(added == 2 && sq2 == 0x1020 && cq1 == 0x1018);
    printf("SQ2=%#x CQ1=%#x added=%u\n", sq2, cq1, added);
}
```

DSTRD=1일 때 `SQ2=0x1020 CQ1=0x1018 added=2`다. SQ2 레지스터에는 2가 아니라 새 위치 1을 쓴다.

## 스스로 확인하기

1. DSTRD=0이면 SQ2 tail의 오프셋은?
2. 호스트가 CQ를 다 읽고도 head를 갱신하지 않으면?

> [!answer]- 해설
> 1. 0x1000 + 4 × 4 = 0x1010이다.
> 2. 컨트롤러가 반환된 공간을 알 수 없어 결국 완료 게시가 막힐 수 있다.

## 출처와 읽을 곳

- [NVM Express · PCIe Transport 1.0](https://nvmexpress.org/wp-content/uploads/NVMe-over-PCIe-Transport-Specification-1_0-2021.06.02-Ratified-1.pdf) 3.1.2절 그림 5와 6의 offset 공식을 확인한다.
- [Linux v6.16 · host/pci.c](https://raw.githubusercontent.com/torvalds/linux/v6.16/drivers/nvme/host/pci.c) `nvme_write_sq_db`의 배치 및 이벤트 검사를 읽는다.
- [Cosmos+ · host_lld.c](https://freshliver.github.io/ocp-fw/host__lld_8c_source.html) `get_nvme_cmd`가 바라보는 위치를 비교한다.

개념으로 돌아가기 · [[NVMe]] · [[PCIe]]
