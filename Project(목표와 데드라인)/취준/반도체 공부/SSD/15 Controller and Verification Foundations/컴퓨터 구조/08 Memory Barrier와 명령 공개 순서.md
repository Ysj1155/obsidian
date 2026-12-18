---
title: 08 Memory Barrier와 명령 공개 순서
aliases:
  - Memory Barrier
  - 메모리 배리어와 관찰 순서
tags:
  - ssd
  - firmware
  - computer-architecture
  - memory-barrier
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 08 Memory Barrier와 명령 공개 순서

[[07 Polling과 DMA 큐의 대기 조건|이전 · Polling]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#컴퓨터 구조|컴퓨터 구조 목차]]  ·  [[09 Cache Coherency와 DMA 버퍼 소유권|다음 · Cache Coherency]]

> [!question] 장치가 준비 표시만 먼저 보면 어떤 주소를 읽게 될까?

## 장치가 새 명령을 읽어도 되는 순간

DMA 엔진과 코어가 메모리에 있는 작업 설명서(descriptor)를 공유한다고 하자. 이전 작업의 목적지는 A였다. 새 작업의 목적지 B를 적고 `valid = 1`을 기록한다. 장치는 valid가 보이면 주소를 읽고 그곳으로 데이터를 보낸다. 이때 지켜야 할 조건은 **새 valid를 본 장치가 이전 주소 A를 사용해서는 안 된다**는 것이다.

C 소스의 줄 순서, 컴파일러가 내보내는 접근 순서, 다른 관찰자가 그 효과를 볼 수 있는 순서를 나눠 생각하자. 메모리 종류와 CPU 규칙에 따라 서로 다른 주소의 쓰기가 다른 순서로 관찰될 여지가 있다. **메모리 배리어**는 지정한 접근들 사이에 필요한 순서 제약을 만드는 수단이다. 어떤 종류의 접근을 누구에게 순서대로 보이게 할 것인지가 먼저 정해져야 한다.

## 두 방향으로 읽는 인계 규칙

| 시점 | 생산자 | 소비자에게 필요한 보장 |
|---|---|---|
| 발행 | 코어가 주소와 길이를 채운 뒤 준비 표시를 공개 | 엔진이 준비 표시를 보고 읽은 필드가 이번 작업의 값 |
| 완료 | 엔진이 결과를 기록한 뒤 완료 표시를 공개 | 코어가 완료를 확인하고 읽은 결과가 이번 작업의 값 |

생산자의 쓰기 순서와 소비자의 읽기 규칙이 모두 맞아야 한다. 완료 비트를 먼저 올리는 장치 결함은 CPU 쪽 배리어만 넣어 고칠 수 없다. 비일관성 DMA라면 다음 편에서 다룰 캐시 관리도 별도로 필요하다.

## 실제 Cosmos+에서 어디를 감사할까?

`set_auto_rx_dma`는 지역 변수 `hostDmaReg`에 필드를 채운 뒤 `HOST_DMA_CMD_FIFO_REG_ADDR` 기준 오프셋 0, 12, 16에 `IO_WRITE32`를 호출한다. 그 뒤 소프트웨어 tail을 갱신한다. 소스에서 +4, +8 위치에 보이는 두 쓰기는 주석이다.

이 코드는 MMIO로 명령을 전달한다. 앞의 공유 메모리 valid 모형과 전달 방식이 다르다. 실제 감사에서는 다음 사항을 확인한다.

1. 하드웨어 명세에서 어떤 쓰기가 명령을 확정하는지, 쓰기 폭과 순서 요구가 무엇인지 찾는다.
2. `IO_WRITE32` 구현과 주소 영역의 메모리 속성을 보고 이미 제공되는 순서 보장을 확인한다.
3. DMA가 일반 메모리의 데이터까지 참조한다면 그 데이터가 준비된 뒤 장치가 시작하는지 확인한다.

세 호출이 보인다는 사실만으로 마지막 쓰기의 의미, 명시적 DMB 필요 여부, 펌웨어 결함을 확정할 수 없다.

## Arm 명령을 구별하는 기준

- **DMB**는 지정한 범위와 종류에 속하는 앞뒤 메모리 접근 사이의 관찰 순서를 제약한다. 같은 코어 집합 안에서 충분한 범위가 외부 DMA 엔진까지 포함하는지도 봐야 한다.
- **DSB**는 지정된 앞선 접근 등의 완료를 기다리는 요구까지 포함한다. 이때의 완료가 가리키는 것은 아키텍처가 정한 동작이다. SSD가 NAND 프로그램을 끝냈다는 보장은 별도로 확인한다.
- **ISB**는 실행 환경 변화가 후속 명령 인출과 실행에 반영되게 한다. 예를 들어 특정 시스템 설정을 바꾼 뒤 명령 흐름을 동기화할 때 등장한다.

[[05 Volatile과 장치 레지스터]]의 volatile 접근만으로 일반 메모리 쓰기와 장치 알림 사이의 순서가 생기지는 않는다. 실제로는 대상 플랫폼이 정한 DMA 및 MMIO 접근 규약을 따른다.

## 관찰 순서를 바꿔 반례 만들기

`A`는 새 주소가 보인 사건, `V`는 valid가 보인 사건이다. 장치가 V를 보는 즉시 주소를 한 번 가져간다고 가정한다. 프로그램은 두 사건 순서를 직접 열거한다. 컴파일러 최적화나 실제 CPU 재정렬을 유발하는 실험은 아니다.

```c
#include <assert.h>
#include <stdio.h>

static unsigned observed(const char *events) {
    unsigned addr = 100, captured = 0;
    for (; *events; ++events) {
        if (*events == 'A') addr = 200;
        if (*events == 'V') captured = addr;
    }
    return captured;
}

int main(void) {
    assert(observed("AV") == 200 && observed("VA") == 100);
    printf("AV=%u VA=%u\n", observed("AV"), observed("VA"));
}
```

`AV=200 VA=100`이다. 두 경우 모두 마지막 메모리에는 200이 남는다. 실패 후 메모리 덤프가 정상이라도 장치가 가져간 주소는 잘못되었을 수 있다. 그래서 검증 시점은 최종 덤프 외에 장치가 명령을 수락한 순간에도 둔다.

## 스스로 확인하기

1. 하드웨어가 캐시 일관성을 제공하면 주소와 valid의 공개 순서도 자동으로 정해지는가?
2. 완료 표시를 본 직후 이전 데이터가 보인다. 어디를 확인할까?

> [!answer]- 해설
> 1. 서로 다른 위치에 대한 순서는 별도 규칙이다. 일관성 있는 DMA 메모리에서도 필요한 순서 보장을 확인한다.
> 2. 장치가 데이터 쓰기 이후에 완료를 게시하는지, 코어가 완료 뒤에 데이터를 읽도록 보장되는지, 예전 캐시 사본이 남았는지 차례로 본다.

## 출처와 읽을 곳

- [Cosmos+ · host_lld.c](https://freshliver.github.io/ocp-fw/host__lld_8c_source.html) `set_auto_rx_dma` 431~447행에서 실제 호출과 주석을 구분한다.
- [Linux · Dynamic DMA mapping Guide](https://docs.kernel.org/core-api/dma-api-howto.html) Coherent DMA memory 절의 descriptor와 valid 예시가 사고 실험의 바탕이다.
- [Arm · Memory access ordering in the Arm architecture](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/memory-access-ordering-part-3---memory-access-ordering-in-the-arm-architecture) DMB, DSB, ISB와 적용 범위를 설명한다.
- [GCC · Volatiles](https://gcc.gnu.org/onlinedocs/gcc/Volatiles.html) 일반 메모리 접근을 volatile 접근으로 순서화할 때의 한계를 읽는다.

[학습 주제의 출발점](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63) · 구현 사례는 연구용 Cosmos+ OpenSSD 기준이다. C11 예제는 PC에서 원리를 확인하는 독립 모형이다.
