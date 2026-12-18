---
title: 14 MSI-X와 Polling 및 Interrupt Coalescing
aliases:
  - MSI-X와 Polling
  - 완료 알림과 인터럽트 병합
tags:
  - ssd
  - firmware
  - nvme
  - pcie
  - msix
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 14 MSI-X와 Polling 및 Interrupt Coalescing

[[13 NVMe CQE와 Phase Tag 및 Status|이전 · CQE와 Phase Tag]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NVMe와 PCIe|NVMe와 PCIe 목차]]  ·  [[15 Flush와 FUA 및 쓰기 영속성|다음 · Flush와 FUA]]

> [!question] 완료가 4개인데 인터럽트가 한 번만 와도 될까?

## 완료를 기록하는 일과 깨우는 일을 나누기

컨트롤러가 CQE를 게시했다. 호스트는 그 메모리를 직접 확인하거나 인터럽트가 왔을 때 확인할 수 있다. **어느 요청이 성공했는지는 CQE**에서 읽는다. 인터럽트는 처리할 것이 있다는 알림이다. 벡터 번호만으로 원래 CID를 알 수 없다.

MSI-X에서 장치는 설정된 주소와 데이터로 메모리 쓰기 형식의 메시지를 보낸다. PCI 구성 공간의 MSI-X capability에는 테이블이 있는 BAR를 가리키는 정보와 오프셋 등이 있다. 호스트는 벡터별 목적지와 데이터를 설정한다. 마스크 상태와 NVMe CQ의 알림 설정은 따로 살펴야 한다.

## 코드에서 어느 번호를 볼까?

Cosmos+의 CQ 생성 경로는 CDW11에서 `IEN`과 `IV`를 꺼내 `irqEn`과 `irqVector`에 저장하고 `set_io_cq`로 넘긴다. IEN은 해당 CQ의 인터럽트 사용 여부, IV는 사용할 벡터를 고르는 값이다. SQ 2 → CQ 1 → IV 3 구성을 떠올리자. SSD 내부 코어가 PCIe 링크 변화 때문에 들어가는 `dev_irq_handler`와 호스트가 벡터 3으로 받는 알림은 반대쪽에서 처리된다.

## 한 번 깨워서 몇 건을 처리할까?

NVMe Interrupt Coalescing 기능은 I/O 큐에서 알림 비용과 감지 지연을 조정한다. THR은 0 기반이고 TIME 단위는 100 µs다. 예를 들어 THR=3, TIME=1이면 4건 또는 100 µs라는 기준이 생긴다. 어느 한 필드가 0인 경우에는 병합을 전제로 계산하지 않는다. 실제로는 벡터별 설정, 이미 처리 중인 인터럽트, 오류 완료 등에 따라 달라진다.

다음은 동일 벡터에 4건이 몰렸고 그동안 호스트가 폴링하지 않는 경우다. 첫 완료부터 타이머를 시작하고 두 기준 중 먼저 온 시점에 알리는 설명용 모형이다.

```c
#include <assert.h>
#include <stdio.h>
int main(void) {
    unsigned t[] = {10, 24, 42, 70};
    unsigned deadline = t[0] + 100u;
    unsigned notify = t[3] < deadline ? t[3] : deadline;
    assert(notify == 70 && notify - t[0] == 60);
    printf("notify=%u first_wait=%u last_wait=%u\n",
           notify, notify - t[0], notify - t[3]);
}
```

`notify=70 first_wait=60 last_wait=0`이다. 같은 인터럽트로 처리한 요청 사이에서도 감지 대기는 다르다. TIME 값을 호스트 응답 지연의 절대 상한으로 해석하지 않는다. 알림을 받은 CPU가 실행되기까지 더 기다릴 수도 있다.

## 스스로 확인하기

1. CQ phase가 바뀌었는데 인터럽트 카운터가 그대로다. 무엇부터 볼까?
2. 폴링을 쓰면 컨트롤러가 CQE를 생략할 수 있을까?

> [!answer]- 해설
> 1. 폴링 큐인지, IEN, IV, 마스크와 병합 설정이 어떤지 본다. 호스트가 이미 소비한 경우도 고려한다.
> 2. 이 경로에서 폴링의 관찰 대상이 CQE다. 바뀌는 것은 발견 방법이다.

## 출처와 읽을 곳

- [NVM Express · PCIe Transport 1.0](https://nvmexpress.org/wp-content/uploads/NVMe-over-PCIe-Transport-Specification-1_0-2021.06.02-Ratified-1.pdf) Interrupts와 MSI-X capability 및 table을 본다.
- [NVM Express · Base 2.3](https://nvmexpress.org/wp-content/uploads/NVM-Express-Base-Specification-Revision-2.3-2025.08.01-Ratified.pdf) Interrupt Coalescing과 Interrupt Vector Configuration을 살펴본다.
- [Cosmos+ · nvme_admin_cmd.c](https://freshliver.github.io/ocp-fw/nvme__admin__cmd_8c_source.html) 294~300행에서 CQ 설정을 확인한다.
- [Linux · MSI Driver Guide](https://docs.kernel.org/PCI/msi-howto.html) MSI 계열 메시지와 벡터 설정을 읽는다.
- [Linux · NVMe PCI endpoint target](https://www.kernel.org/doc/html/v6.14/nvme/nvme-pci-endpoint-target.html) 장치 쪽 병합 지원 사례다.

개념으로 돌아가기 · [[NVMe]] · [[PCIe]]
