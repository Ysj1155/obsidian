---
title: 06 Interrupt와 컨트롤러 상태 전이
aliases:
  - Interrupt
  - 인터럽트와 장치 상태
tags:
  - ssd
  - firmware
  - computer-architecture
  - interrupt
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 06 Interrupt와 컨트롤러 상태 전이

[[05 DMA와 4 KiB 데이터 이동|이전 · DMA]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#컴퓨터 구조|컴퓨터 구조 목차]]  ·  [[07 Polling과 DMA 큐의 대기 조건|다음 · Polling]]

> [!question] PCIe 링크가 내려가면 펌웨어의 실행 경로는 어떻게 달라질까?

## 명령 처리 도중 PCIe 링크가 끊겼다

코어가 다음 명령을 해석하는 동안 링크 상태가 바뀌었다고 하자. 모든 C 문장 사이에 링크 확인 코드를 넣을 수는 없다. **인터럽트**는 하드웨어가 처리할 일이 생겼다는 사실을 코어에 알리는 경로다. 해당 요청이 허용되고 우선순위 조건을 만족하면 코어는 예외 처리 경로로 들어간다. 진입 코드와 처리기가 필요한 실행 상태를 보존하고 원인을 처리한 뒤 복귀한다.

이때 세 가지 상태를 따로 보자. 장치가 기록한 사건, 인터럽트 컨트롤러가 관리하는 전달 상태, 펌웨어가 유지하는 작업 상태다. 장치의 원인 비트를 지웠다고 진행 중인 요청이 자동 정리되지는 않는다.

## Cosmos+의 실제 분기

`dev_irq_handler` 91행부터 읽으면 흐름이 짧게 보인다.

1. `DEV_IRQ_STATUS_REG_ADDR`에서 원인들을 한 워드에 읽는다.
2. 그 값을 `DEV_IRQ_CLEAR_REG_ADDR`에 쓴다. 이후 분기는 저장한 사본을 사용한다.
3. 사본의 `pcieLink`가 1이면 `PCIE_STATUS_REG_ADDR`를 따로 읽는다.
4. 현재 `pcieLinkUp`이 0이면 `g_nvmeTask.status`에 `NVME_TASK_RESET`을 기록한다.

링크 관련 사건이 있었다는 사실과 지금 링크가 내려가 있다는 사실은 다르다. 그래서 3단계에서 현재 상태를 추가로 읽는다. `nvme_main.c`로 이동하면 실행 상태에 따라 일을 나눠 처리하는 루프가 있다. 이 두 파일을 연결하면 인터럽트가 왜 [[01 FSM과 SSD 상태 전이]]의 입력인지 보인다.

여기서 IRQ를 받는 쪽은 SSD 내부 코어다. SSD가 호스트 CPU에 완료 큐를 확인하라고 보내는 MSI-X 알림은 수신자와 처리기가 다르다. 이 링크 이벤트 코드를 근거로 모든 DMA 완료가 인터럽트 방식이라고 해석할 수는 없다.

## 어떤 완료가 어느 요청에 속하는가

리셋 직전 슬롯 3을 쓰던 요청의 완료가 늦었다고 가정하자. 새 요청도 슬롯 3을 받았다. 아래는 세대 번호를 비교하는 검증용 설계다. 위 Cosmos+ 처리기가 실제로 세대 번호를 쓴다는 뜻은 아니다.

```c
#include <assert.h>
#include <stdio.h>

enum state { RUNNING, RESET };

int main(void) {
    enum state task = RUNNING;
    unsigned generation = 4, old_completion = generation;
    unsigned link_event = 1, link_up = 0;
    if (link_event && !link_up)
        task = RESET;
    assert(task == RESET);
    ++generation;
    task = RUNNING;
    int accept = task == RUNNING && old_completion == generation;
    assert(!accept);
    printf("epoch=%u accept=%d\n", generation, accept);
}
```

`epoch=5 accept=0`이다. 실제로 이 검사가 가능하려면 완료에서 과거 세대를 식별할 수 있어야 한다. 하드웨어가 슬롯 번호만 돌려준다면 소프트웨어의 현재 번호만 증가시켜서는 부족하다. 리셋 과정에서 장치가 중단되었는지, 뒤늦은 쓰기가 남지 않았는지, 완료 큐가 어떻게 정리되는지를 확인해야 한다. 완료를 무시해도 이미 실행된 DMA 쓰기를 되돌릴 수는 없다.

## 스스로 확인하기

1. 링크 이벤트가 기록되었지만 읽어 보니 현재 링크가 올라와 있다. 위의 링크 분기만으로 RESET이 되는가?
2. `volatile` 상태 변수를 사용하면 인터럽트와 메인 루프가 함께 갱신하는 여러 필드가 한 번에 보호될까?

> [!answer]- 해설
> 1. 해당 분기의 RESET 조건은 현재 링크가 내려가 있는 경우다. 다른 원인 비트의 처리 결과는 따로 본다.
> 2. 여러 갱신의 원자성은 보장되지 않는다. 공유 범위와 실행 문맥에 맞춰 임계 구역, 이벤트 큐 등의 동기화 방식을 정해야 한다. [[05 Volatile과 장치 레지스터]] 참고.

## 출처와 읽을 곳

- [Cosmos+ · host_lld.c](https://freshliver.github.io/ocp-fw/host__lld_8c_source.html) `dev_irq_handler`에서 이벤트 사본과 현재 상태 읽기를 구분한다.
- [Cosmos+ · nvme_main.c](https://freshliver.github.io/ocp-fw/nvme__main_8c_source.html) `NVME_TASK_RUNNING`과 `NVME_TASK_RESET` 분기를 찾아 연결한다.
- [AMD/Xilinx · xscugic_intr.c](https://raw.githubusercontent.com/Xilinx/embeddedsw/master/XilinxProcessorIPLib/drivers/scugic/src/xscugic_intr.c) `XScuGic_InterruptHandler`에서 인터럽트 ID에 맞는 처리기를 호출하는 일반적인 구현을 본다.
- [SPDK · Submitting I/O to an NVMe Device](https://spdk.io/doc/nvme_spec.html) 호스트가 완료를 확인하는 쪽의 자료다.

[학습 주제의 출발점](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63) · 구현 사례는 연구용 Cosmos+ OpenSSD 기준이다. C11 예제는 PC에서 원리를 확인하는 독립 모형이다.
