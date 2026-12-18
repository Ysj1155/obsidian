---
title: 09 Critical Section과 Spinlock
aliases:
  - Spinlock
  - 임계 구역과 스핀락
tags:
  - ssd
  - firmware
  - operating-systems
  - spinlock
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 09 Critical Section과 Spinlock

[[08 Semaphore와 요청 슬롯 수|이전 · Semaphore]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#운영체제와 RTOS|운영체제와 RTOS 목차]]  ·  [[10 Atomic Operation과 큐 위치 예약|다음 · Atomic Operation]]

> [!question] 인터럽트를 막았는데도 왜 빈 슬롯을 두 번 꺼낼 수 있을까?

## 빈 목록에서 하나 꺼내는 일은 몇 단계인가

임계 구역(critical section)은 다른 실행 주체가 중간 상태를 보고 같은 자료를 바꾸면 안 되는 코드 구간이다. Cosmos+의 `GetFromFreeReqQ`를 보면 머리 슬롯을 읽고, 다음 슬롯 유무에 따라 머리와 연결 정보를 바꾸고, 마지막 항목이면 꼬리도 비우고, 개수를 줄인다. 머리 변수 하나만 안전하게 바꿔서는 이 모든 관계를 보존할 수 없다.

먼저 함수가 끝날 때 지켜야 할 조건을 적어 보자.

- 빈 목록을 따라가며 센 고유한 슬롯 수가 `reqCnt`와 같다.
- 마지막 슬롯을 꺼냈다면 머리와 꼬리 모두 비어 있다.
- 이미 한 작업자에게 넘긴 슬롯을 다른 작업자가 다시 받을 수 없다.

원래 실행 루프에서 누가 함수를 부르는지 확인한 뒤, 두 코어에서 같이 쓰는 경우를 가정하자. 병렬화하면서 추가되는 위험을 찾는 연습이다.

## 무엇을 막아야 하는가

| 방법 | 억제하는 경쟁 | 주의할 경계 |
|---|---|---|
| 현재 코어의 일부 IRQ 마스킹 | 해당 코어에서 그 IRQ가 끼어드는 일 | 다른 코어나 DMA는 계속 움직일 수 있다 |
| 스케줄러 선점 억제 | 대상 코어에서 태스크가 교체되는 일 | 인터럽트까지 막힌다고 가정하지 않는다 |
| 스핀락 | 같은 락을 획득해야 하는 실행 주체끼리 동시 진입 | 기다리는 코어는 반복 확인으로 시간을 소비한다 |
| 뮤텍스 | 같은 소유권 규칙을 지키는 태스크끼리 동시 진입 | 잠들 수 없는 문맥에서는 사용할 수 없다 |

Zephyr의 `k_spin_lock`은 로컬 인터럽트 제어와 SMP에서 공유하는 원자적 잠금을 결합한다. 다른 플랫폼의 모든 스핀락이 같은 IRQ 정책을 갖는 것은 아니다. 태스크가 락을 보유한 채 같은 코어의 ISR이 같은 락을 기다리면, 소유자가 실행을 재개하지 못해 풀 수 없는 구조가 된다.

## 두 코어가 같은 머리를 읽은 경우

빈 목록이 `3 → 7 → 끝`일 때, 각 코어가 현재 머리를 읽고 그 다음 번호를 새 머리로 게시한다. 단순화한 모형에서는 빈 목록의 끝을 0으로 둔다.

```c
#include <assert.h>
#include <stdio.h>

static unsigned pop(unsigned *head, const unsigned next[]) {
    unsigned old = *head;
    *head = next[old];
    return old;
}

int main(void) {
    const unsigned next[8] = {[3] = 7, [7] = 0};
    unsigned head = 3;
    unsigned a = head, b = head;
    head = next[a];
    head = next[b];
    assert(a == b && head == 7);
    head = 3;
    unsigned c = pop(&head, next);
    unsigned d = pop(&head, next);
    assert(c != d && head == 0);
    printf("overlap=%u,%u serial=%u,%u\n", a, b, c, d);
}
```

`overlap=3,3 serial=3,7`이다. 아래쪽은 잠금으로 얻고 싶은 직렬 실행의 결과를 보여 준다. `pop` 자체가 스레드 안전한 함수라는 뜻은 아니다.

## 잠금을 어디서 풀어야 할까?

`GetFromFreeReqQ`에는 목록이 비었을 때 `SyncAvailFreeReq`를 부르는 경로가 있다. 함수를 통째로 스핀락으로 감싸면 슬롯을 돌려줄 코드도 같은 락을 필요로 할 때 진행할 수 없다. 잠금 안에서는 비어 있는지와 꺼내기를 한 번에 처리하고, 비었다면 잠금을 해제한 뒤 진행을 유도하거나 올바른 대기 API를 사용한다. 깨어난 후에는 다른 작업자가 먼저 가져갔을 수 있어 조건을 다시 확인한다.

## 스스로 확인하기

1. `reqCnt--`만 원자 연산으로 바꾸면 위 중복 할당을 막을 수 있을까?
2. DMA 완료를 폴링하며 기다리는 동안 왜 스핀락을 오래 유지하지 않는가?

> [!answer]- 해설
> 1. 두 코어가 이미 같은 머리를 읽었으므로 개수만 정확히 줄어도 슬롯이 중복된다.
> 2. 다른 코어의 대기와 로컬 인터럽트 지연이 길어질 수 있다. 완료 처리도 같은 잠금이 필요하면 진행 자체가 막힐 수 있다.

## 출처와 읽을 곳

- [Cosmos+ · request_allocation.c](https://freshliver.github.io/ocp-fw/request__allocation_8c_source.html) `GetFromFreeReqQ` 172~198행에서 여러 필드가 바뀌는 지점을 본다.
- [Cosmos+ · request_schedule.c](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html) `SyncAvailFreeReq`가 호출하는 처리 경로를 찾는다.
- [Zephyr · SMP and Spinlocks](https://docs.zephyrproject.org/latest/kernel/services/smp/smp.html) Spinlocks 절에서 로컬 IRQ 마스킹과 공유 락을 구별한다.
- [OSTEP · Concurrency](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf) 읽기와 갱신 사이에 실행이 교차하는 예를 본다.

[학습 주제의 출발점](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63) · C11 예제는 PC에서 실행 순서와 결과를 확인하는 모형이다. 실제 RTOS나 보드의 실행 시간을 측정하지 않는다.
