---
title: 05 Volatile과 장치 레지스터
aliases:
  - Volatile
  - volatile 한정자
tags:
  - ssd
  - firmware
  - c-language
  - volatile
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: standard-and-implementation
related_projects:
  - ftl-gc-whitebox-lab
---

# 05 Volatile과 장치 레지스터

[[04 Bit Operation과 명령 필드|이전 · Bit Operation]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#C 언어|C 심화 목차]]  ·  [[06 Undefined Behavior와 요청 범위 검사|다음 · Undefined Behavior]]

> [!question] DMA 상태를 반복해서 읽는 코드에 volatile을 붙이면 어디까지 해결될까?

**volatile은 해당 객체의 접근을 컴파일러가 다루는 방식에 관여하는 C 타입 한정자**다. 펌웨어가 같은 주소를 두 번 읽어도 장치가 그 사이에 상태를 바꿀 수 있다. 컴파일러는 volatile 접근을 C 추상 기계의 규칙에 따라 평가해야 한다. 어떤 기계 접근이 대응되는지는 구현 문서도 확인해야 한다.

## 펌웨어에서 마주치는 두 종류의 상태

[Cosmos+의 nvme_main.c](https://freshliver.github.io/ocp-fw/nvme__main_8c_source.html)에 `volatile NVME_CONTEXT g_nvmeTask`가 있고, 메인 루프가 그 상태를 읽어 대기, 실행, 종료, 리셋을 구분한다. [[01 FSM과 SSD 상태 전이]]의 상태 변수를 떠올려 보자. 이 선언 한 줄로 동시 접근이 안전한지는 판단할 수 없다. 누가 언제 쓰는지도 봐야 한다.

[AMD Xilinx의 xil_io.h](https://github.com/Xilinx/embeddedsw/blob/master/lib/bsp/standalone/src/common/xil_io.h)에서 `Xil_In32`를 찾으면 보드 지원 코드가 주소를 volatile 32비트 포인터로 해석해 읽는 예가 나온다. **MMIO**는 CPU의 주소 공간을 통해 하드웨어 레지스터를 읽고 쓰는 방식이다. 실제 보드에서는 접근 폭, 주소 매핑, 배리어 등 해당 플랫폼의 규칙을 따른다.

| 선언 | 포인터 p를 다른 주소로 바꿀 수 있나? | 어떤 접근이 volatile인가? |
|---|---|---|
| `volatile uint32_t *p` | 가능 | 대상 정수 읽기와 쓰기 |
| `uint32_t * volatile p` | 가능 | 포인터 변수 자체를 읽고 쓰는 동작 |
| `volatile const uint32_t *p` | 가능 | 대상 정수 읽기. 이 경로를 통한 쓰기는 금지 |
| `volatile uint32_t * const p` | 불가능 | 대상 정수 읽기와 쓰기 |

## 한 번 읽은 상태로 한 번 판단하기

DMA 상태의 비트 0이 완료, 비트 1이 오류인 예제다. 일반 RAM 변수에 값을 넣어 분기만 연습한다. 오류와 완료가 동시에 보이면 오류를 우선한다.

```c
#include <assert.h>
#include <stdint.h>
#include <stdio.h>

enum result { DONE, FAILED, TIMEOUT };

static enum result poll(const volatile uint32_t *reg, unsigned limit)
{
    for (unsigned i = 0; i < limit; ++i) {
        uint32_t snapshot = *reg;
        if (snapshot & 2u) return FAILED;
        if (snapshot & 1u) return DONE;
    }
    return TIMEOUT;
}

int main(void)
{
    volatile uint32_t status = 0;
    enum result r = poll(&status, 3);
    assert(r == TIMEOUT);
    status = 1;
    r = poll(&status, 3);
    assert(r == DONE);
    status = 3;
    r = poll(&status, 3);
    assert(r == FAILED);
    puts("timeout -> done -> failed");
    return 0;
}
```

한 반복에서 `*reg`를 한 번만 읽고 지역 변수로 두 비트를 검사한다. 조건마다 다시 읽으면 두 시점의 값이 섞일 수 있다. 읽기만 해도 상태가 지워지는 레지스터라면 불필요한 읽기 자체가 버그가 된다. 여기서 3은 최대 반복 횟수다. 실제 시간 제한을 구현하려면 타이머와 기준 시각이 필요하다.

## 완료 비트가 1인데 데이터가 낡았다면

1. **컴파일러**가 장치 상태를 필요한 지점마다 읽는지 확인한다. 일반 메모리 접근의 순서까지 volatile이 보장하지는 않는다.
2. **CPU와 DMA 엔진**이 버퍼 내용을 볼 수 있는 순서를 확인한다. 장치가 완료를 먼저 보고하지 않는지, 드라이버가 필요한 배리어와 캐시 동기화를 수행하는지 대조한다.
3. **다른 실행 주체**가 버퍼를 재사용했는지 확인한다. `volatile count`에 `count++`를 수행하면 읽고 더하고 쓰는 단계 사이에 끼어들 수 있다. 태스크 사이의 일반 RAM 공유에는 적절한 원자 연산이나 잠금을 검토한다. MMIO에 임의로 C 원자 연산을 적용해서는 안 된다.

[[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기]]에서 다룬 DMA 완료와 명령 완료의 차이까지 연결하면, 완료 표시가 정확히 무엇을 보장하는지가 보인다.

## 확인 문제

1. `uint32_t * volatile status`로 선언하면 `*status`를 읽는 동작도 volatile일까?
2. 위 함수에서 TIMEOUT이 나온 즉시 DMA 목적지 버퍼를 다른 요청에 넘겨도 될까?

> [!answer]- 해설
> 1. 포인터 변수만 volatile이다. 가리키는 객체 쪽의 한정자를 확인한다.
> 2. 정해진 횟수 안에 완료를 관찰하지 못했다. DMA가 여전히 쓰고 있을 수 있으므로 안전한 중단이나 완료를 확인하고 반환한다.

## 출처와 읽을 곳

- [WG14 N1570 · C11 위원회 초안](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf) 5.1.2.3과 6.7.3에서 관찰 가능한 동작과 volatile 한정자를, 5.1.2.4에서 데이터 경쟁을 다룬다.
- [GCC Volatiles](https://gcc.gnu.org/onlinedocs/gcc/Volatiles.html)는 일반 메모리와 volatile 접근의 순서 한계를 설명한다.
- [Linux 장치 접근 지침](https://docs.kernel.org/driver-api/device-io.html)과 [DMA 가이드](https://docs.kernel.org/core-api/dma-api-howto.html)에서 MMIO 접근과 버퍼 동기화의 차이를 읽는다.

[펌웨어 공부 추천 대화](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63)에서 주제를 골랐다. 예제는 일반 PC에서 원리를 확인하는 독립된 C11 프로그램이다.
