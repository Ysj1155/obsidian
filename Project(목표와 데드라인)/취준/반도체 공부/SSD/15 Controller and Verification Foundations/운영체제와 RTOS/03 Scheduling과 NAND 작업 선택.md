---
title: 03 Scheduling과 NAND 작업 선택
aliases:
  - Scheduling
  - 태스크 스케줄링과 NAND 스케줄링
tags:
  - ssd
  - firmware
  - operating-systems
  - scheduling
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 03 Scheduling과 NAND 작업 선택

[[02 Process와 Thread 그리고 펌웨어 Task|이전 · Process와 Thread]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#운영체제와 RTOS|운영체제와 RTOS 목차]]  ·  [[04 Context Switch와 완료 인터럽트|다음 · Context Switch]]

> [!question] 우선순위가 높은 읽기가 왜 바로 시작되지 않을까?

## 두 번 선택해야 읽기가 시작된다

호스트 읽기 R이 들어왔다. 먼저 CPU가 R의 명령을 해석하고 주소를 변환할 실행 흐름을 선택해야 한다. 그 다음에는 해당 NAND 작업을 실제로 발행할 수 있어야 한다. 첫 번째 선택은 CPU 스케줄링, 두 번째는 장치 내부의 요청 스케줄링이다. 두 계층 모두 우선순위라는 말을 쓰므로 무엇을 선택하는지부터 구별한다.

단일 코어의 고정 우선순위 선점형 스케줄러를 가정하자. 더 높은 우선순위의 태스크가 준비되면 허용된 재스케줄 지점에서 현재 태스크를 밀어낼 수 있다. 협력형에서는 실행 중인 작업이 양보하거나 대기에 들어가는 시점이 중요하다. 어느 경우든 DMA를 기다리며 Blocked인 작업은 우선순위가 높아도 실행 후보에서 빠진다.

## Cosmos+의 NAND 스케줄러

`SchedulingNandReq`는 채널 번호를 돌며 `SchedulingNandReqPerCh`를 호출한다. 채널은 명령이나 데이터가 지나는 공유 경로이고, way는 이 코드가 채널 안에서 구별해 관리하는 대상이다. 함수에서 다음 흔적을 찾는다.

1. `idleHead`부터 유휴 상태의 way를 살핀다. 해당 NAND 큐가 비었다면 `ReleaseBlockedByRowAddrDepReq`로 주소 의존성을 다시 살핀다.
2. 실행 후보가 있으면 `PutToNandWayPriorityTable`로 넘긴다. 이때 쓰는 표의 주체는 NAND 쪽 way다.
3. 상태 보고 목록에서는 `CheckReqStatus`로 진행 상태를 확인하고 조건에 맞춰 `ExecuteNandReq`를 호출한다.

함수 이름에 Scheduling이 들어가도 OS 태스크의 스택을 바꾸는 코드라는 뜻은 아니다. 펌웨어 코어가 실행 중인 동안 여러 장치의 진행 상태를 비교해 다음 일을 고르는 코드다.

## GC가 먼저 시작한 경우

한 die에서 진행 중인 작업은 중단할 수 없고 다른 자원은 비어 있다고 가정한다. 읽기는 10 µs에 도착하고 기존 작업은 80 µs에 끝난다. 읽기 준비에 필요한 CPU 작업이 각각 20 또는 40 µs에 끝나면 어떤 차이가 날까?

```c
#include <assert.h>
#include <stdio.h>

static unsigned issue(unsigned cpu_ready, unsigned die_free) {
    return cpu_ready > die_free ? cpu_ready : die_free;
}

int main(void) {
    unsigned early = issue(20, 80), late = issue(40, 80);
    unsigned other = issue(20, 12);
    assert(early == 80 && late == 80 && other == 20);
    printf("early=%u late=%u other=%u\n", early, late, other);
}
```

`early=80 late=80 other=20`이다. 첫 두 경우는 CPU 준비 시각을 앞당겨도 같은 시점에 발행한다. 세 번째는 대상 die가 일찍 비는 다른 요청을 가정했다. 임의의 다른 die에서 같은 데이터를 읽을 수 있다는 뜻은 아니다. 채널 경합이나 중단·재개 기능을 모델에 추가하면 결과가 달라진다.

## 스스로 확인하기

1. 첫 경우 읽기가 도착한 뒤 발행까지 걸린 70 µs를 두 구간으로 나눠 보자.
2. 읽기를 계속 먼저 발행하면 장시간 쓰기에서는 어떤 문제가 생길 수 있을까?

> [!answer]- 해설
> 1. 도착부터 준비까지 10 µs, 준비된 뒤 die가 빌 때까지 60 µs다. 동시에 흘러간 대기 시간을 중복해서 합산하지 않는다.
> 2. [[SSD Garbage Collection]]의 실행 기회가 부족해지면 여유 블록이 줄어 나중에 쓰기가 공간 확보를 기다릴 수 있다.

## 출처와 읽을 곳

- [Zephyr · Scheduling](https://docs.zephyrproject.org/latest/kernel/services/scheduling/index.html) 선점형과 협력형 스레드의 실행 조건을 본다.
- [Cosmos+ · request_schedule.c](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html) `SchedulingNandReq` 186행과 채널별 함수 211행 이후를 따라간다.

[학습 주제의 출발점](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63) · C11 예제는 PC에서 실행 순서와 결과를 확인하는 모형이다. 실제 RTOS나 보드의 실행 시간을 측정하지 않는다.
