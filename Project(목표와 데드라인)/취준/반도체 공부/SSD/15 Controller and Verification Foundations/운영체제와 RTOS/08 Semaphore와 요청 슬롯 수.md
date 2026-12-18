---
title: 08 Semaphore와 요청 슬롯 수
aliases:
  - Semaphore
  - 세마포어와 자원 수
tags:
  - ssd
  - firmware
  - operating-systems
  - semaphore
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 08 Semaphore와 요청 슬롯 수

[[07 Mutex와 매핑 보호|이전 · Mutex]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#운영체제와 RTOS|운영체제와 RTOS 목차]]  ·  [[09 Critical Section과 Spinlock|다음 · Spinlock]]

> [!question] 완료 알림 하나가 완료 요청 한 건을 뜻할까?

## 여유가 몇 개인가와 어느 것이 비었는가

SSD 안에 요청 슬롯이 두 개 남았다. 세마포어는 사용 가능한 허가의 수를 관리할 수 있다. take가 성공하면 하나를 소비하고 give가 허가를 돌려준다. 0이면 즉시 실패하거나 기다릴 수 있다. 여기에는 “3번과 7번이 비었다”는 정보가 없다. 실제 번호는 별도의 빈 목록이나 번호 자체를 담은 큐에서 얻는다.

| 필요한 정보 | 사용할 수 있는 도구 | 잘못 적용하면 잃는 것 |
|---|---|---|
| 누가 매핑을 수정하는가 | 뮤텍스 | 소유자와 잠금 해제 규칙 |
| 여유 슬롯이 몇 개인가 | 카운팅 세마포어 | 슬롯 번호와 수명 정보 |
| 확인할 일이 생겼는가 | 이진 세마포어 | 여러 번 발생한 횟수 |
| 어떤 작업이 어떻게 끝났는가 | 요청 ID와 상태를 담은 큐 | 큐 초과 시 결과 자체 |

이진 세마포어는 최대 1인 신호다. 대기자가 없는 사이 두 번 알림이 와도 1만 남을 수 있다. 따라서 실제 완료 목록을 따로 보존하고, 알림을 받은 작업자가 목록을 확인하는 구조가 유용하다.

## Cosmos+의 빈 요청 관리

`GetFromFreeReqQ`에서 머리가 비어 있으면 `SyncAvailFreeReq`를 부른다. 그 함수는 빈 슬롯이 생길 때까지 `CheckDoneNvmeDmaReq`와 `SchedulingNandReq`를 반복한다. 반납 시 `PutToFreeReqQ`는 슬롯을 목록에 연결하고 `reqCnt`를 올린다. 여기서 실제 진행을 만드는 주체는 루프를 실행하는 코어다.

RTOS로 옮긴다면 회수 태스크가 반납할 번호를 먼저 목록에 공개하고 허가를 돌려주는 방식을 생각할 수 있다. 동시에 목록을 바꾸는 코드는 별도로 보호해야 한다. 발행 태스크를 재우기만 하고 회수할 태스크를 두지 않으면 진행이 멎는다. 빈 번호를 담은 메시지 큐 하나로 대기와 번호 전달을 함께 처리하는 설계도 가능하다.

## 알림 두 번이 하나가 되는 과정

아래는 완료된 슬롯 번호 둘을 목록에 적고 이진 신호로 한 번 깨우는 모형이다. 두 완료 모두 소비자가 실행되기 전에 도착한다.

```c
#include <assert.h>
#include <stdio.h>

int main(void) {
    unsigned done[2], count = 0, signal = 0, handled = 0;
    done[count++] = 3;
    signal = 1;
    done[count++] = 7;
    signal = 1;
    unsigned wakes = signal;
    if (signal) {
        signal = 0;
        while (handled < count) {
            printf("slot=%u\n", done[handled]);
            ++handled;
        }
    }
    assert(wakes == 1 && handled == 2 && signal == 0);
    printf("wakes=%u handled=%u\n", wakes, handled);
}
```

슬롯 3과 7을 처리한 뒤 `wakes=1 handled=2`가 나온다. 한 번 깰 때 하나만 처리했다면 7번은 다음 알림까지 남을 수 있다. 실제 병렬 구현에서는 목록을 비웠다고 판단하고 잠드는 사이 새 완료가 올 때도 깨울 수 있도록 원자적인 대기 규약을 사용한다. 위의 일반 정수는 ISR과 공유할 동기화 도구가 아니다.

## 스스로 확인하기

1. 빈 슬롯 2개에서 2건을 할당하고 그중 하나를 두 번 반납하면 무엇이 틀어지는가?
2. DMA 완료마다 이진 알림을 줬다. 깨어난 횟수로 IOPS를 계산해도 될까?

> [!answer]- 해설
> 1. 허가는 2개처럼 보이지만 고유한 빈 슬롯은 하나다. 한도 검사만으로 중복 반납을 찾지 못할 수 있다. 슬롯별 소유 상태를 검사한다.
> 2. 서로 다른 완료가 한 신호로 합쳐질 수 있다. 실제로 처리한 완료를 세고 측정 단위가 DMA 조각인지 호스트 I/O인지도 명시한다.

## 출처와 읽을 곳

- [Zephyr · Semaphores](https://docs.zephyrproject.org/latest/kernel/services/synchronization/semaphores.html) count, limit, ISR에서 허용되는 동작을 본다.
- [FreeRTOS · Binary semaphores](https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/02-Queues-mutexes-and-semaphores/02-Binary-semaphores) 이진 세마포어의 이벤트 전달 용도를 읽는다.
- [Cosmos+ · request_allocation.c](https://freshliver.github.io/ocp-fw/request__allocation_8c_source.html) 빈 요청 머리와 개수의 갱신을 확인한다.
- [Cosmos+ · request_schedule.c](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html) `SyncAvailFreeReq` 150~155행을 읽는다.

[학습 주제의 출발점](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63) · C11 예제는 PC에서 실행 순서와 결과를 확인하는 모형이다. 실제 RTOS나 보드의 실행 시간을 측정하지 않는다.
