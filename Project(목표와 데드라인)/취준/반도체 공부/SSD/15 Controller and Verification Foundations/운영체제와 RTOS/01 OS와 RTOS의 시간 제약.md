---
title: 01 OS와 RTOS의 시간 제약
aliases:
  - OS와 RTOS
  - 운영체제와 실시간 시스템
tags:
  - ssd
  - firmware
  - operating-systems
  - rtos
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 01 OS와 RTOS의 시간 제약

[[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#운영체제와 RTOS|운영체제와 RTOS 목차]]  ·  [[02 Process와 Thread 그리고 펌웨어 Task|다음 · Process와 Thread]]

> [!question] 평균 응답이 더 빠른데도 기한을 놓칠 수 있을까?

## 4 KiB 쓰기를 두 컴퓨터가 처리한다

PC에서 프로그램이 파일에 쓴다. 호스트 운영체제(OS)는 프로세스에 CPU 시간과 메모리를 나눠 주고 파일과 장치에 접근하는 인터페이스를 제공한다. 저장 요청이 실제로 [[NVMe]] 장치에 도달하면 SSD 안의 코어에도 할 일이 생긴다. 명령을 해석하고, 버퍼를 확보하고, DMA를 발행하고, 끝난 요청을 정리해야 한다. 그동안 GC도 일을 해야 다음 쓰기를 받을 공간이 생긴다.

호스트의 스케줄러는 SSD 안의 GC 함수를 직접 실행해 주지 않는다. 그쪽에서 누가 어느 시점에 실행 기회를 얻을지는 컨트롤러의 펌웨어 구조에 달려 있다. 컴퓨터 구조 편에서 배운 [[01 Arm과 SSD 컨트롤러의 역할 분담]]에 시간이라는 축을 하나 더 얹는 셈이다.

## 실시간이라는 말의 기준

실시간 운영체제(RTOS)는 우선순위, 타이머, 이벤트 대기 같은 기능으로 작업이 정해진 시간 안에 응답하도록 설계를 돕는다. 기한을 검증하려면 시작 사건과 종료 사건을 먼저 고정해야 한다. 예를 들어 “DMA 완료가 기록된 뒤 50 µs 안에 해당 요청을 회수 큐에 넣는다”는 조건을 세울 수 있다. 이 시간은 이 노트에서 만든 예산이다.

- **Hard real-time** 요구라면 정해 둔 운용 조건에서 한 번의 기한 위반도 허용할 수 없다. 최대 차단 시간과 최악 실행 시간에 근거가 필요하다.
- **Soft real-time**에서는 기한 위반이 서비스 품질을 떨어뜨린다. 허용 빈도와 지연의 크기를 함께 관리한다.

RTOS를 사용해도 더 높은 우선순위의 일, 잠금 대기, 긴 인터럽트 처리, NAND의 남은 동작 시간은 사라지지 않는다. [[SSD QoS]]의 백분위 목표와 모든 요청의 절대 기한 보장은 별개의 계약이다.

## Cosmos+의 실행 루프를 읽는 순서

`nvme_main`의 RUNNING 분기는 새 명령을 읽고 큐 ID에 따라 관리 명령과 I/O를 나눈다. I/O 경로에서는 `handle_nvme_io_cmd` 다음에 `ReqTransSliceToLowLevel`을 부른다. 루프 아래쪽 220행 부근에는 `exeLlr`와 대기 중인 요청 조건을 보고 `CheckDoneNvmeDmaReq`, `SchedulingNandReq`를 호출하는 코드가 있다.

이 구조에서는 앞의 함수가 오래 반환하지 않으면 같은 루프 뒤쪽의 완료 확인도 늦어질 수 있다. 반면 선점형 RTOS로 설계한다면 완료를 담당하는 태스크를 따로 두고 이벤트가 도착할 때 깨울 수 있다. 이 경우에는 이벤트 전달부터 실제 실행까지의 지연과 잠금 대기 시간을 따져야 한다. 여기서 제안한 태스크는 원본 소스에 있는 RTOS API 호출이 아니다.

## 평균과 마감 위반을 따로 세어 보기

가상의 완료 처리 시간 다섯 개를 비교한다. 단위는 µs이며 정확히 50이면 기한 안으로 친다.

```c
#include <assert.h>
#include <stdio.h>

static unsigned report(const unsigned t[5]) {
    unsigned sum = 0, late = 0;
    for (unsigned i = 0; i < 5; ++i) {
        sum += t[i];
        late += t[i] > 50u;
    }
    printf("mean=%u late=%u\n", sum / 5u, late);
    return late;
}

int main(void) {
    const unsigned a[] = {10, 10, 10, 10, 90};
    const unsigned b[] = {30, 30, 30, 30, 30};
    unsigned x = report(a), y = report(b);
    assert(x == 1 && y == 0);
}
```

A는 `mean=26 late=1`, B는 `mean=30 late=0`이다. A는 평균에서 이기지만 한 건이 40 µs 늦다. B가 다섯 번 통과해도 다음 요청까지 보장할 근거는 없다. SSD Mini Lab에서 관찰한 호스트 지연과 이 내부 구간을 연결하려면 같은 요청을 식별할 수 있는 양쪽 시각 기록이 필요하다.

## 스스로 확인하기

1. 완료가 10 µs에 기록되고, 45 µs에 처리를 시작해 63 µs에 큐에 넣었다. 예산을 지켰나?
2. 완료 태스크의 우선순위를 올리면 장치의 물리적인 프로그램 시간도 줄어들까?

> [!answer]- 해설
> 1. 63 − 10 = 53 µs로 3 µs 초과다. 실행 대기 35 µs와 처리 18 µs를 나눠 본다.
> 2. CPU 실행 대기는 줄어들 수 있다. NAND 자체의 동작 시간은 다른 관측 지점에서 확인한다.

## 출처와 읽을 곳

- [FreeRTOS · RTOS Fundamentals](https://www.freertos.org/Documentation/01-FreeRTOS-quick-start/01-Beginners-guide/01-RTOS-fundamentals) 실시간 요구와 커널의 역할을 읽는다.
- [Cosmos+ · nvme_main.c](https://freshliver.github.io/ocp-fw/nvme__main_8c_source.html) `nvme_main` 109~142행과 220~223행을 연결한다.
- [Zephyr · Scheduling](https://docs.zephyrproject.org/latest/kernel/services/scheduling/index.html) 선점 가능 여부와 재스케줄 지점을 비교한다.

[학습 주제의 출발점](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63) · C11 예제는 PC에서 실행 순서와 결과를 확인하는 모형이다. 실제 RTOS나 보드의 실행 시간을 측정하지 않는다.
