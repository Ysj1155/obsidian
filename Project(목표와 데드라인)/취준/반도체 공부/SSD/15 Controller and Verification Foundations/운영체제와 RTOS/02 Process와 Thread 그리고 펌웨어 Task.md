---
title: 02 Process와 Thread 그리고 펌웨어 Task
aliases:
  - Process와 Thread
  - 프로세스와 스레드 및 태스크
tags:
  - ssd
  - firmware
  - operating-systems
  - thread
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 02 Process와 Thread 그리고 펌웨어 Task

[[01 OS와 RTOS의 시간 제약|이전 · OS와 RTOS]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#운영체제와 RTOS|운영체제와 RTOS 목차]]  ·  [[03 Scheduling과 NAND 작업 선택|다음 · Scheduling]]

> [!question] 동시에 32건을 처리하려면 태스크도 32개여야 할까?

## 일감의 개수와 일하는 주체의 개수

호스트 프로그램이 여러 쓰기를 제출했다. SSD 내부에 명령 32건의 상태가 남아 있다. 이때 꼭 32개의 C 함수가 실행 도중 멈춰 있어야 할까? 요청마다 “지금 어디까지 왔는지”를 자료구조에 적어 두면 한 실행 흐름이 번갈아 처리할 수 있다.

| 이름 | 무엇을 식별하는가 | SSD에서 떠올릴 대상 |
|---|---|---|
| Process | 실행 중인 프로그램과 그 자원 및 주소 공간 | PC에서 실험을 수행하는 프로세스 |
| Thread | 명령을 따라 실행되는 한 흐름 | 같은 매핑 표에 접근할 수 있는 두 작업자 |
| RTOS Task | 커널이 실행하고 멈추고 다시 깨울 수 있는 단위 | 완료 큐를 기다리는 FreeRTOS 태스크 |
| Request | 처리 대상인 데이터와 진행 상태 | 슬롯 3의 쓰기와 DMA 대기 정보 |

일반적인 OS에서 같은 프로세스의 스레드는 주소 공간을 공유하지만 각자 레지스터 상태와 스택을 갖는다. RTOS에서는 태스크들이 한 주소 공간을 공유할 수 있다. 접근 보호는 커널 설정과 하드웨어에 달려 있다. 태스크 이름을 구별했다고 다른 태스크의 메모리를 덮어쓸 가능성이 없어지는 것은 아니다.

## 실제 펌웨어 두 가지를 대조하기

**Cosmos+**에서 `g_nvmeTask.status`를 검색하면 RUNNING, RESET 같은 상태 값이 보인다. 이 필드에 값이 들어간다는 사실은 상태 기계의 증거다. 별도 스택을 지닌 RTOS 태스크가 생성되었다고 말하려면 생성 코드나 커널 자료구조가 더 필요하다. 요청은 `reqPoolPtr->reqPool[reqSlotTag]`에 저장되어 처리 단계를 넘나든다.

**DeepFlash** 연구팀은 다수의 경량 코어에서 NVMe 큐 처리(NVMQ), 데이터 캐시(CACHE), 주소 변환(TRANS), 백그라운드 GC(BGC) 등을 기능별로 나누었다. 한 큐를 여러 작업자가 처리하면 병렬성을 얻는 대신 같은 항목을 중복해서 가져가지 않도록 조율해야 한다. 10편에서 이 구현에 쓰인 원자 연산을 살펴본다.

## 태스크의 상태와 요청의 상태

완료 큐가 비어 있어서 담당자 T가 **Blocked**라면 CPU를 주어도 대기 조건이 풀리기 전에는 실행 후보가 되지 않는다. 완료 메시지가 도착하면 T는 **Ready**가 될 수 있다. 실제로 코어를 받아야 **Running**이다. 스케줄러가 T를 멈춰도 이미 발행된 DMA는 계속 진행할 수 있다.

```c
#include <assert.h>
#include <stdio.h>

enum phase { NEW, IN_DMA, DONE };

int main(void) {
    enum phase req[3] = {NEW, NEW, NEW};
    for (unsigned i = 0; i < 3; ++i)
        req[i] = IN_DMA;
    const unsigned finished[] = {2, 0, 1};
    for (unsigned i = 0; i < 3; ++i) {
        unsigned slot = finished[i];
        assert(req[slot] == IN_DMA);
        req[slot] = DONE;
        printf("done=%u\n", slot);
    }
}
```

한 실행 흐름이 3건을 등록한 뒤 `done=2`, `done=0`, `done=1` 순서로 회수한다. 먼저 제출한 요청이 먼저 끝난다고 가정했다면 첫 완료부터 다른 요청을 해제했을 것이다. 실제로는 슬롯 재사용까지 고려해 [[08 Memory Pool과 요청 슬롯 관리]]의 수명 규칙을 적용한다.

## 스스로 확인하기

1. [[Queue Depth]]가 32라는 정보만으로 SSD 코어 수나 스레드 수를 알 수 있을까?
2. 완료 처리 태스크가 Blocked인데 전송이 끝났다. 모순인가?

> [!answer]- 해설
> 1. 큐 깊이는 동시 미완료 요청과 관련된 값이다. 작업자 수와 일대일로 대응하지 않는다.
> 2. 하드웨어는 독립적으로 움직인다. 이벤트 전달과 대기 해제, 실제 태스크 실행을 순서대로 추적한다.

## 출처와 읽을 곳

- [OSTEP · The Process](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-intro.pdf) 프로세스의 실행 상태와 주소 공간을 설명한다.
- [OSTEP · Concurrency](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf) 스레드별 스택과 공유 주소 공간을 비교한다.
- [FreeRTOS · Task states](https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/01-Tasks-and-co-routines/02-Task-states) FreeRTOS가 구분하는 태스크 상태를 본다.
- [Cosmos+ · nvme_main.c](https://freshliver.github.io/ocp-fw/nvme__main_8c_source.html) `g_nvmeTask.status`의 쓰임을 살펴본다.
- [Cosmos+ · request_allocation.c](https://freshliver.github.io/ocp-fw/request__allocation_8c_source.html) 요청 풀과 큐가 개별 요청을 기록하는 방법을 본다.
- [Zhang 등 · DeepFlash, FAST 2020](https://files.usenix.org/s3fs-public/cdn/fast20-zhang_jie.pdf) 4절의 기능 그룹과 5.1절의 동적 큐 처리를 읽는다.

[학습 주제의 출발점](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63) · C11 예제는 PC에서 실행 순서와 결과를 확인하는 모형이다. 실제 RTOS나 보드의 실행 시간을 측정하지 않는다.
