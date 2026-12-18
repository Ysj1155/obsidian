---
title: 04 Context Switch와 완료 인터럽트
aliases:
  - Context Switch
  - 문맥 전환과 인터럽트 복귀
tags:
  - ssd
  - firmware
  - operating-systems
  - context-switch
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 04 Context Switch와 완료 인터럽트

[[03 Scheduling과 NAND 작업 선택|이전 · Scheduling]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#운영체제와 RTOS|운영체제와 RTOS 목차]]  ·  [[05 Message Queue와 요청 전달|다음 · Message Queue]]

> [!question] 인터럽트가 들어오면 언제나 다른 태스크가 실행될까?

## 멈춘 다음 어디로 돌아가야 하는가

GC 태스크가 페이지 17까지 검사했다. 여기서 완료 처리 태스크가 실행되었다가 GC가 다시 CPU를 받는다. GC가 18번부터 계속하려면 어디에서 멈췄는지와 그때 사용하던 값들이 보존되어야 한다. 이 실행 상태를 문맥(context)이라 부른다.

명령을 재개할 위치, 스택 포인터, 필요한 레지스터 등이 보존 대상이다. 어떤 값은 CPU의 예외 진입 과정에서, 어떤 값은 커널의 아키텍처별 코드에서 저장할 수 있다. 일반적으로는 태스크마다 기존 스택을 유지하고 어느 스택으로 돌아갈지 기록한다. 매번 요청 풀과 매핑 표 전체의 사본을 만드는 것은 아니다.

## 인터럽트 진입과 태스크 교체

| 시점 | 같은 태스크로 복귀 | 다른 태스크를 실행 |
|---|---|---|
| t0 | GC가 실행 중 | GC가 실행 중 |
| t1 | ISR이 하드웨어 상태 확인 | ISR이 완료 이벤트를 전달 |
| t2 | 더 높은 우선순위의 준비 작업 없음 | 높은 우선순위 작업이 Ready |
| t3 | 중단된 GC로 복귀 | 선점 가능한 조건이면 완료 작업으로 전환 |

ISR은 인터럽트 서비스 루틴이다. ISR에 진입할 때도 복귀에 필요한 문맥을 보존하지만, 태스크 A에서 B로 바뀌는 횟수는 오른쪽에서만 증가한다. 반대로 태스크가 스스로 큐 대기에 들어가도 다른 태스크로 전환될 수 있다.

## 공개 코드에서 확인할 경계

Cosmos+의 `dev_irq_handler`는 링크 이벤트가 있고 현재 링크가 내려갔으면 `g_nvmeTask.status`를 RESET으로 바꾼다. `nvme_main`은 그 상태를 검사한다. 여기서 관찰되는 것은 **공유 상태를 통한 제어 흐름 변경**이다. 별도의 RESET 스레드가 깨어났다는 증거는 없다. [[06 Interrupt와 컨트롤러 상태 전이]]에서 원인 비트 처리 순서를 다시 볼 수 있다.

아래는 비교용 RTOS 모형이다. 완료 인터럽트가 상위 태스크를 준비시키는 경우를 가정한다. Cosmos+에서 해당 DMA가 이런 IRQ를 보낸다는 가정은 필요하지 않다.

```c
#include <assert.h>
#include <stdio.h>

enum task { GC, COMPLETION };

int main(void) {
    unsigned next_page[2] = {18, 0};
    enum task current = GC;
    unsigned switches = 0;
    const unsigned wake[] = {0, 1};
    for (unsigned i = 0; i < 2; ++i) {
        enum task next = wake[i] ? COMPLETION : GC;
        switches += current != next;
        current = next;
    }
    assert(switches == 1 && current == COMPLETION);
    printf("irq=2 switches=%u resume_gc=%u\n", switches, next_page[GC]);
}
```

`irq=2 switches=1 resume_gc=18`이다. GC가 실제로 복귀하기 직전까지만 셌다. 페이지 번호는 저장했지만 그 사이 페이지에 대응하는 매핑이 바뀔 수 있다. 레지스터를 완벽히 복구해도 공유 데이터가 과거 시점으로 돌아가지는 않는다. 이 문제가 6편의 GC 경쟁 조건이다.

## 스스로 확인하기

1. 완료 작업이 대기 상태로 돌아가 GC를 재개하면 총 태스크 교체 횟수는?
2. ISR 종료부터 완료 작업 시작까지 길게 걸렸다. 어떤 시각을 더 남길까?

> [!answer]- 해설
> 1. 완료 작업에서 GC로 한 번 더 바뀌어 총 2회다.
> 2. 이벤트가 전달된 시각, 실제 Ready 전환 시각, CPU를 배정받은 시각을 남긴다. 이벤트 전달 지연과 스케줄링 대기를 분리할 수 있다.

## 출처와 읽을 곳

- [Zephyr · Scheduling](https://docs.zephyrproject.org/latest/kernel/services/scheduling/index.html) 문맥 저장과 복귀, 재스케줄 지점을 읽는다.
- [Zephyr · Interrupts](https://docs.zephyrproject.org/latest/kernel/services/interrupts.html) ISR에서 스레드로 일을 넘기는 절을 본다.
- [Cosmos+ · host_lld.c](https://freshliver.github.io/ocp-fw/host__lld_8c_source.html) `dev_irq_handler`의 PCIe 링크 처리 분기를 찾는다.
- [Cosmos+ · nvme_main.c](https://freshliver.github.io/ocp-fw/nvme__main_8c_source.html) `NVME_TASK_RESET`을 소비하는 쪽을 확인한다.

[학습 주제의 출발점](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63) · C11 예제는 PC에서 실행 순서와 결과를 확인하는 모형이다. 실제 RTOS나 보드의 실행 시간을 측정하지 않는다.
