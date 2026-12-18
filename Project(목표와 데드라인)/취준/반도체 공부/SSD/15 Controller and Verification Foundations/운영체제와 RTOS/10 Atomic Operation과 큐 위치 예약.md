---
title: 10 Atomic Operation과 큐 위치 예약
aliases:
  - Atomic Operation
  - 원자 연산과 조건부 교체
tags:
  - ssd
  - firmware
  - operating-systems
  - atomic-operation
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 10 Atomic Operation과 큐 위치 예약

[[09 Critical Section과 Spinlock|이전 · Spinlock]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#운영체제와 RTOS|운영체제와 RTOS 목차]]  ·  [[11 Priority Inversion과 긴 꼬리 지연|다음 · Priority Inversion]]

> [!question] 원자적으로 번호를 받으면 그 슬롯의 내용도 준비됐을까?

## 읽고 더하고 쓰는 세 동작을 묶기

작업자 A와 B가 다음 처리 순번을 배정받는다. 현재 값은 12다. 둘 다 12를 읽고 각각 13을 덮어쓰면 두 건을 예약했는데 카운터는 한 번만 증가한다. 읽기와 쓰기가 각각 원자적이어도 두 동작을 묶은 연산까지 원자적이지는 않다.

원자적 read-modify-write는 한 객체에 대해 이전 값을 읽고 변경을 적용하는 일을 다른 경쟁 연산이 사이에 끼어들 수 없는 하나의 연산으로 제공한다. `fetch_add`는 변경 전 값을 돌려주므로 작업자마다 고유한 이전 번호를 받을 수 있다. 번호가 한 바퀴 돌아 재사용되는 문제는 별도로 다룬다.

## DeepFlash에서 찾은 실제 사용처

논문 5.1절의 DIOS는 여러 NVMQ 작업자가 NVMe 큐를 처리할 수 있도록 명령 가져오기와 해석을 분리한다. 저장장치 쪽의 D-head와 D-tail을 관리하는 데 GCC의 `__sync_fetch_and_add`를 쓴다고 명시한다. 여러 작업자가 같은 큐를 다루되 서로 다른 위치를 맡도록 조정하는 구체적인 사례다.

아래는 C11의 `atomic_fetch_add`로 순번 배정 원리를 확인한다. 논문에 사용된 GCC 내장 함수와 C11 API의 모든 메모리 순서 규약이 동일하다고 가정하지 않는다. 두 번째 예는 번호 배정과 다른 문제인 GC의 조건부 갱신이다.

## 번호 예약과 조건부 교체를 비교하기

```c
#include <assert.h>
#include <stdatomic.h>
#include <stdio.h>

int main(void) {
    atomic_uint ticket = ATOMIC_VAR_INIT(12u);
    unsigned a = atomic_fetch_add(&ticket, 1u);
    unsigned b = atomic_fetch_add(&ticket, 1u);

    atomic_uint map = ATOMIC_VAR_INIT(100u);
    unsigned expected = atomic_load(&map);
    atomic_store(&map, 245u);
    int ok = atomic_compare_exchange_strong(&map, &expected, 300u);
    assert(a == 12 && b == 13 && atomic_load(&ticket) == 14);
    assert(!ok && expected == 245 && atomic_load(&map) == 245);
    printf("tickets=%u,%u published=%d observed=%u\n", a, b, ok, expected);
}
```

`tickets=12,13 published=0 observed=245`다. CAS(compare-and-swap)는 현재 매핑이 예상값 100일 때만 300으로 바꾼다. 이미 호스트가 245로 바꿨으므로 실패하고 `expected`에는 관찰한 245가 들어간다.

이때 아무 생각 없이 같은 CAS를 재시도하면 어떻게 될까? 새로운 예상값이 245이므로 다음 시도는 **호스트의 최신 데이터를 과거 복사본으로 바꾸는 데 성공**할 수 있다. 재시도하기 전에 아직 옛 데이터를 옮길 이유가 있는지부터 다시 판단해야 한다. 주소 재사용과 역방향 표 등의 다중 갱신은 이 한 객체의 CAS만으로 해결되지 않는다.

## 예약과 공개를 분리해야 하는 이유

A가 12번을 예약한 직후 멈췄다. B는 13번을 예약하고 내용까지 썼다. 전역 예약 카운터는 14지만 12번은 비었다. 소비자가 카운터만 보고 12번을 읽으면 이전 내용이 나올 수 있다. 슬롯별 준비 표시와 그 표시의 공개 순서, 소비 후 반환 규칙을 따로 마련해야 한다.

CPU 스레드 사이에서는 데이터를 쓴 뒤 release로 준비 표시를 저장하고, 그 값을 읽은 acquire 이후에 내용을 읽는 구조를 검토할 수 있다. [[08 Memory Barrier와 명령 공개 순서]]와 [[09 Cache Coherency와 DMA 버퍼 소유권]]에서 본 장치 접근에는 플랫폼 규칙도 필요하다. C11 원자 연산이 모든 대상에서 락 없이 실행된다는 보장도 없다.

## 스스로 확인하기

1. `atomic_load` 후 계산한 값을 `atomic_store`로 넣으면 `fetch_add`와 같을까?
2. 큐의 예약 번호가 14인데 소비 측에서 12번을 읽지 못한다. 첫 확인 대상은?

> [!answer]- 해설
> 1. 두 호출 사이에 다른 갱신이 들어올 수 있다. 읽기와 더하기를 묶은 원자 연산이 필요하다.
> 2. 12번의 소유자가 내용 작성과 준비 표시 공개까지 마쳤는지 본다. 예약 카운터만으로는 판단할 수 없다.

## 출처와 읽을 곳

- [Zhang 등 · DeepFlash, FAST 2020](https://files.usenix.org/s3fs-public/cdn/fast20-zhang_jie.pdf) 5.1절 마지막 부분의 D-head, D-tail과 GCC 내장 함수 사용을 확인한다.
- [GCC · Legacy atomic built-ins](https://gcc.gnu.org/onlinedocs/gcc/_005f_005fsync-Builtins.html) fetch-and-add의 반환값과 구형 내장 함수의 규약을 본다.
- [WG14 · C11 위원회 초안 N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf) 7.17.3절의 순서와 7.17.7.4~5절의 비교 교환 및 계산 연산을 읽는다.
- [Zephyr · Atomic Services](https://docs.zephyrproject.org/latest/kernel/services/other/atomic.html) RTOS가 제공하는 원자 연산의 적용 범위를 비교한다.

[학습 주제의 출발점](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63) · C11 예제는 PC에서 실행 순서와 결과를 확인하는 모형이다. 실제 RTOS나 보드의 실행 시간을 측정하지 않는다.
