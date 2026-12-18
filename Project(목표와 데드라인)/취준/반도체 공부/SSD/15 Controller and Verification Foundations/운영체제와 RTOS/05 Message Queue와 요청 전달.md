---
title: 05 Message Queue와 요청 전달
aliases:
  - Message Queue
  - 메시지 큐와 작업 인계
tags:
  - ssd
  - firmware
  - operating-systems
  - message-queue
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 05 Message Queue와 요청 전달

[[04 Context Switch와 완료 인터럽트|이전 · Context Switch]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#운영체제와 RTOS|운영체제와 RTOS 목차]]  ·  [[06 Race Condition과 GC의 오래된 매핑|다음 · Race Condition]]

> [!question] 큐에 슬롯 번호를 보낸 뒤 바로 재사용해도 될까?

## 요청을 보냈다는 말이 모호한 이유

명령 해석 작업자가 DMA 작업자에게 “슬롯 3의 데이터를 받아 줘”라고 보낸다. 메시지 큐는 생산자가 항목을 넣고 소비자가 나중에 꺼낼 수 있도록 둘 사이에 저장 공간을 제공한다. 이때 **무엇을 복사했으며 누가 원본을 계속 책임지는지**를 정해야 한다.

Zephyr의 메시지 큐는 정해진 크기의 항목을 복사한다. 수신자가 이미 기다리면 그쪽으로 직접 전달할 수 있고, 그렇지 않으면 내부 링 버퍼를 사용한다. 항목 안에 포인터가 들어 있으면 복사되는 것은 포인터 값이다. 그 주소에 있는 4096바이트와 그 메모리의 수명까지 복제되지 않는다.

| 메시지에 넣은 것 | 소비자가 갖게 되는 것 | 별도로 지킬 조건 |
|---|---|---|
| 데이터 전체 | 전송 당시 바이트의 사본 | 복사 도중 원본 유지, 큐 용량 |
| 버퍼 포인터 | 같은 메모리에 접근할 주소 | 마지막 사용까지 메모리 유지 |
| 슬롯 번호와 세대 | 풀에서 요청을 찾을 키 | 유효한 세대인지 확인하고 사용 중 재할당 방지 |

## 실제 펌웨어에서 큐가 나타나는 두 자리

Cosmos+ `PutToFreeReqQ`는 슬롯의 이전·다음 연결과 큐 꼬리, 개수를 갱신한다. `GetFromFreeReqQ`는 머리에서 슬롯 하나를 꺼낸다. 이 큐의 항목은 다시 사용할 수 있는 내부 요청이다. 호스트 NVMe의 제출 큐, 완료 큐와 쓰임새가 다르다.

DeepFlash 논문 5.2절에서는 NVMQ 작업자가 ILOCK 작업자에게 잠금 요청을 보낸다. 메시지는 제출 큐 안의 위치, 요청한 작업자 ID, LBA, 획득 또는 해제 여부를 담는다. 같은 주소에 대한 요청이 도착한 순서가 원래 큐 순서와 다를 수 있어 충돌 시 SQ 위치를 참고한다. 메시지가 FIFO로 도착해도 그 앞에서 병렬 작업자들이 처리한 순서까지 복원되지는 않는다.

## 복사하고 바로 반납했을 때

```c
#include <assert.h>
#include <stdio.h>

struct msg { unsigned slot, generation; };
struct req { unsigned generation, lba; };

int main(void) {
    struct req pool[4] = {0};
    pool[3] = (struct req){7, 100};
    struct msg queued = {3, pool[3].generation};
    pool[3] = (struct req){8, 900};
    struct req seen = pool[queued.slot];
    int valid = seen.generation == queued.generation;
    assert(!valid && seen.lba == 900);
    printf("queued=%u current=%u accepted=%d\n",
           queued.generation, seen.generation, valid);
}
```

`queued=7 current=8 accepted=0`이다. 슬롯 번호만 믿었다면 LBA 100 요청을 처리하려다 900 요청을 만났을 것이다. 세대 비교로 낡은 메시지를 거를 수는 있지만 사라진 100번 작업을 복구하지는 못한다. 실제로는 꺼낸 뒤 마지막 사용이 끝날 때까지 참조나 소유권을 유지해야 한다. 검사와 사용 사이에도 재할당될 수 있기 때문이다.

## 큐가 꽉 찼을 때의 계약

실패한 전송을 성공으로 취급하면 요청은 떠났다고 생각하는 쪽과 받은 적이 없는 쪽이 생긴다. 예를 들어 성공 때만 소유권이 넘어가고, 실패하면 생산자가 요청을 유지해 재시도하도록 정할 수 있다. ISR에서 전송한다면 기다릴 수 없는 상황을 고려해 가득 찼을 때의 별도 경로도 정한다. [[02 Valid Ready Handshake와 Backpressure]]의 수락 조건과 같은 질문이다.

## 스스로 확인하기

1. 메시지에 구조체를 복사했는데 그 안에 `data_ptr`가 있다. 원본 버퍼를 반납할 수 있을까?
2. 마지막 슬롯을 가진 생산자가 큐 공간을 기다리고, 소비자는 새 슬롯이 있어야만 큐에서 꺼낸다면?

> [!answer]- 해설
> 1. 소비자가 포인터를 따라간다면 버퍼 수명은 계속 유지해야 한다. [[01 Pointer와 요청 객체의 수명]]을 함께 본다.
> 2. 다른 반납 경로가 없으면 서로 기다릴 수 있다. 소비자가 먼저 꺼낼 수 있게 하거나 회수용 공간을 따로 확보하는 방법을 검토한다.

## 출처와 읽을 곳

- [Zephyr · Message Queues](https://docs.zephyrproject.org/latest/kernel/services/data_passing/message_queues.html) 고정 크기 복사, 대기, 링 버퍼 동작을 본다.
- [Cosmos+ · request_allocation.c](https://freshliver.github.io/ocp-fw/request__allocation_8c_source.html) `PutToFreeReqQ`와 `GetFromFreeReqQ`를 비교한다.
- [Zhang 등 · DeepFlash, FAST 2020](https://files.usenix.org/s3fs-public/cdn/fast20-zhang_jie.pdf) 5.2절의 ILOCK 메시지 필드와 SQ 순서 검사를 확인한다.

[학습 주제의 출발점](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63) · C11 예제는 PC에서 실행 순서와 결과를 확인하는 모형이다. 실제 RTOS나 보드의 실행 시간을 측정하지 않는다.
