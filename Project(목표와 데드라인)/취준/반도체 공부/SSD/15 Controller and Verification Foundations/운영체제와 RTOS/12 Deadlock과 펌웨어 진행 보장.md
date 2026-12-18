---
title: 12 Deadlock과 펌웨어 진행 보장
aliases:
  - Deadlock
  - 교착 상태와 기아 및 라이브락
tags:
  - ssd
  - firmware
  - operating-systems
  - deadlock
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 12 Deadlock과 펌웨어 진행 보장

[[11 Priority Inversion과 긴 꼬리 지연|이전 · Priority Inversion]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#운영체제와 RTOS|운영체제와 RTOS 목차]]

> [!question] 요청 처리가 멈췄을 때 누구의 진행을 확인해야 할까?

## IOPS가 0에 가까워졌을 때 첫 질문

쓰기 작업 W가 마지막 요청 슬롯을 확보했다. 버퍼가 필요하지만 남은 버퍼는 모두 GC 작업 G가 가지고 있다. G는 복사를 끝내고 버퍼를 돌려주려면 NAND 쓰기 요청을 하나 더 만들어야 한다. 그런데 빈 요청 슬롯은 W가 가진 것이 전부다.

```text
W가 가진 슬롯 → G가 기다림
G가 가진 버퍼 → W가 기다림
```

두 작업 모두 필요한 자원을 받을 때까지 현재 자원을 돌려주지 않고 외부에서 풀어 줄 주체도 없으면, 서로가 상대방의 진행 조건을 막는다. 이 상태가 교착(deadlock)이다. 뮤텍스 호출이 없어도 유한한 버퍼와 슬롯만으로 발생할 수 있다.

## 네 조건으로 설계를 다시 읽기

| 필요한 조건 | 이 예에서의 모습 | 조건을 끊는 설계 예 |
|---|---|---|
| 상호 배제 | 슬롯 하나를 한 요청만 사용 | 공유 가능한 읽기 전용 데이터라면 배타 권한을 줄인다 |
| 점유하며 대기 | 슬롯을 쥐고 버퍼를 기다림 | 두 자원이 모두 있을 때만 함께 배정한다 |
| 강제 회수 불가 | 진행 중인 전송의 버퍼를 뺏을 수 없음 | 발행 전 안전한 단계에 한해 예약을 취소하고 재시도한다 |
| 순환 대기 | W가 G를, G가 W를 기다림 | 관련된 모든 경로에 같은 자원 획득 순서를 적용한다 |

여기서는 각 자원에 대체 인스턴스가 없다고 정했다. 보통의 다중 슬롯 풀에서는 대기 그래프에 순환이 보여도 다른 작업이 가진 슬롯 하나를 반납하면 풀릴 수 있다. 여분의 수와 실제 반납 가능성까지 확인해야 한다.

## 공개 코드가 진행을 만드는 방법

Cosmos+ `GetFromFreeReqQ`는 슬롯이 없으면 `SyncAvailFreeReq`를 호출한다. 그 루프 안에는 DMA 완료를 확인하고 NAND 작업을 스케줄하는 호출이 있다. 기다리는 코어 자체가 이전 작업을 전진시켜 반납 기회를 만드는 구조다. 루프가 있다는 사실만으로 영원히 대기한다고 판단할 수 없고, 호출이 반복된다는 사실만으로 반드시 전진한다고 보장할 수도 없다.

비교할 함수는 `SyncAllLowLevelReqDone`이다. 여기는 DMA 대기 목록, 미완료 NAND 요청 수, 막힌 요청 수가 모두 해소되어야 빠져나온다. 디버깅에서는 “슬롯 한 개만 생기면 되는가, 모든 작업이 끝나야 하는가?”를 나눠 기록한다.

## 회수용 슬롯 하나를 남기는 사고 실험

W는 슬롯 1개를 보유하고, G는 버퍼 1개를 보유한 초기 상태다. 추가 슬롯이 있으면 G가 한 번의 작업으로 버퍼를 돌려줄 수 있다고 가정한다. 아래 함수는 실제로 영원히 기다리는 대신 실행 가능한 작업이 하나라도 있는지 계산한다.

```c
#include <assert.h>
#include <stdio.h>

static int completed(unsigned free_slots) {
    unsigned free_buffers = 0;
    int w = 0, g = 0;
    if (free_slots) {
        --free_slots;
        g = 1;
        ++free_buffers;
        ++free_slots;
    }
    if (free_buffers) {
        --free_buffers;
        w = 1;
        ++free_slots;
    }
    return w + g;
}

int main(void) {
    int stuck = completed(0), reserve = completed(1);
    assert(stuck == 0 && reserve == 2);
    printf("no_spare=%d reserved=%d\n", stuck, reserve);
}
```

출력은 `no_spare=0 reserved=2`다. 실제로 회수용 여유를 둔다면 일반 발행 경로가 그 여유까지 써 버리지 못하게 해야 한다. 회수 경로가 동시에 두 슬롯을 필요로 하거나 다른 버퍼도 요구한다면 한 개로 충분하지 않다. 여유량은 최악의 동시 자원 요구에서 구한다.

## 비슷하게 보이는 세 가지 정지

- **Deadlock**. 서로의 반납만 기다리며 해제 가능한 경로가 없다. 대기자와 소유자를 연결해 본다.
- **Starvation**. 다른 요청은 계속 끝나지만 특정 GC나 읽기만 차례를 못 얻는다. 가장 오래된 요청의 나이와 종류별 완료 수를 본다.
- **Livelock**. 두 작업이 충돌 때마다 동시에 예약을 포기했다가 같은 시점에 재시도한다. 재시도 수는 증가하지만 유효한 완료 수는 늘지 않는다.

타임아웃은 너무 오래 지났다는 경보다. 장치 자체의 응답 지연이나 잃어버린 알림도 같은 증상을 만들 수 있다. 바로 슬롯을 반납하기 전에 장치가 그 메모리에 더 이상 접근하지 않는지 확인한다.

## 4 KiB 쓰기를 끝까지 설명하기

새 요청이 들어와 슬롯이 부족하다. 누가 실행되고, 누가 어떤 자원을 기다리며, 어느 완료가 다음 작업을 풀어 주는지 그려 보자. 마지막으로 GC가 복사한 이전 버전이 최신 매핑을 덮지 못하게 하는 검사까지 붙인다. 이 설명에는 두 가지 보장이 있다. **잘못된 결과를 내지 않는가**, 그리고 **언젠가 결과를 낼 수 있는가**다.

## 스스로 확인하기

1. NAND 작업 하나가 1 ms 후 슬롯을 반환할 수 있다면 W와 G의 대기만 보고 교착이라고 할 수 있을까?
2. 총 완료 수는 증가하지만 GC 대기 시간이 계속 늘어난다면 무엇을 볼까?

> [!answer]- 해설
> 1. 그 반환에 W나 G가 가진 자원이 필요하지 않다면 풀릴 경로가 있다. 실제로 실행 가능한지 확인한다.
> 2. GC가 실행 후보가 되는지, 계속 선택에서 밀리는지, 여유 블록이 얼마나 줄었는지 본다. 기아와 자원 부족을 구별한다.

## 출처와 읽을 곳

- [OSTEP · Common Concurrency Problems](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-bugs.pdf) 32.3절의 교착 발생 조건 및 예방 전략을 확인한다.
- [Cosmos+ · request_allocation.c](https://freshliver.github.io/ocp-fw/request__allocation_8c_source.html) `GetFromFreeReqQ`가 비어 있을 때의 분기를 찾는다.
- [Cosmos+ · request_schedule.c](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html) `SyncAllLowLevelReqDone`와 `SyncAvailFreeReq`의 종료 조건을 비교한다.

[학습 주제의 출발점](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63) · C11 예제는 PC에서 실행 순서와 결과를 확인하는 모형이다. 실제 RTOS나 보드의 실행 시간을 측정하지 않는다.
