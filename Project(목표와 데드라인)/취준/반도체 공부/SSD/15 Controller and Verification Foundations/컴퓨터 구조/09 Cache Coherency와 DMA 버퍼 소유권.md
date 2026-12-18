---
title: 09 Cache Coherency와 DMA 버퍼 소유권
aliases:
  - Cache Coherency
  - 캐시 일관성과 DMA 소유권
tags:
  - ssd
  - firmware
  - computer-architecture
  - cache-coherency
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 09 Cache Coherency와 DMA 버퍼 소유권

[[08 Memory Barrier와 명령 공개 순서|이전 · Memory Barrier]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#컴퓨터 구조|컴퓨터 구조 목차]]

> [!question] DMA가 끝났는데 CPU가 예전 값을 읽는 이유는 뭘까?

## 전송 완료까지 확인했는데 왜 옛값일까?

CPU가 SSD 내부 버퍼의 첫 바이트를 읽어 캐시에 `0x11`을 담아 두었다. 이제 호스트가 새 데이터를 보내고 DMA 엔진이 같은 위치에 `0x77`을 썼다. 전송 성공까지 확인했다. 그런데 CPU가 같은 주소를 다시 읽었더니 `0x11`이다. 어디에서 이전 값을 얻었을까?

**캐시 일관성**은 여러 참여자가 같은 메모리 위치를 읽고 쓸 때 사본 사이의 모순을 막기 위한 규칙과 동작이다. CPU 코어끼리 일관성이 유지되는 시스템에서도 DMA 엔진이 같은 범위에 포함되는지는 연결 경로와 설정에 달려 있다. DMA가 코어의 캐시와 자동으로 협력하지 않는 경로라면 위 상황에서 CPU는 자기 캐시에 남은 사본에 적중할 수 있다.

## Cosmos+의 메모리 지도를 펼쳐 보기

`memory_map.h`에서 아래 이름을 직접 찾아보자. 주소는 해당 소스 버전의 정의다.

| 이름 | 시작 주소 | 헤더가 표시하는 분류 | 용도 |
|---|---|---|---|
| `DATA_BUFFER_BASE_ADDR` | `0x10000000` | Uncached & Unbuffered | 사용자 데이터가 놓일 버퍼 영역 |
| `COMPLETE_FLAG_TABLE_ADDR` | `0x17000000` | Uncached & Unbuffered | NAND 요청 완료 플래그 |
| `DATA_BUFFER_MAP_ADDR` | `0x18000000` | cached & buffered | 버퍼의 관리 정보 |

여기서 `COMPLETE_FLAG_TABLE_ADDR`는 NAND용이다. 앞에서 살핀 호스트 DMA FIFO의 head 레지스터와 구분하자. 코어와 장치가 공유하는 영역의 캐시 문제를 줄이고, 코어가 자주 탐색하는 표에는 지역성을 활용하려는 설계로 읽을 수 있다. 이는 배치를 보고 한 해석이다. 해당 기기에서 정말 이 속성으로 접근하는지는 초기화 코드, MMU 변환 표, 같은 메모리의 다른 매핑과 장치 연결 경로까지 점검해야 한다. C 헤더의 상수와 주석에는 캐시를 켜고 끄는 효과가 없다.

## 비일관성 경로에서 버퍼를 건네는 법

쓰기 되돌림 캐시에 수정된 데이터가 남을 수 있다. **Clean**은 코어가 수정한 라인의 내용을 필요한 하위 지점에 반영하는 동작이고, **Invalidate**는 캐시 사본을 더 이상 유효한 것으로 쓰지 않게 하는 동작이다. 둘을 함께 수행하는 함수도 있다. 함수 이름만 보고 더러운 라인을 보존할지 추측하면 위험하다.

| 방향 | 전달 전의 위험 | 확인해야 할 인계 조건 |
|---|---|---|
| SSD 코어가 채우고 엔진이 읽음 | 새 데이터가 CPU 캐시에만 있음 | 장치가 읽을 수 있는 지점까지 변경을 반영하고 필요한 동기화 후 시작 |
| 엔진이 쓰고 SSD 코어가 읽음 | 과거의 dirty 라인이 나중에 엔진의 결과를 덮거나 오래된 사본에 적중함 | 전달 전에 충돌할 라인을 처리하고, 전송 중 CPU 접근을 제한하고, 완료 후 CPU용 동기화를 거친 뒤 읽기 |

**소유권**은 지금 그 범위를 누가 수정하거나 읽어도 되는가에 관한 약속이다. 실제 구현에서는 보드 지원 패키지(BSP) 또는 운영체제의 DMA API가 정한 방향별 인계 절차를 따른다. 무조건 전송 뒤에 clean을 하면 오래된 CPU 데이터가 장치가 쓴 결과를 덮을 수 있다.

## 캐시 라인 경계가 만드는 함정

32바이트 라인 하나가 `0x1000~0x101f`를 담당한다고 하자. 앞 16바이트는 CPU가 갱신한 요청 카운터이고 뒤 16바이트는 DMA 수신 버퍼다. 주소 구간은 겹치지 않지만 라인 단위로 사본을 버리면 앞쪽 수정까지 잃을 수 있다. 반대로 옛 라인을 통째로 되쓰면 뒤쪽의 새 수신 데이터를 잃을 수 있다.

그래서 [[02 Memory Alignment와 DMA 버퍼 정렬]]에서 시작 주소와 끝 경계를 모두 신경 쓴다. 32바이트 경계에서 시작하는 4096바이트는 128라인이다. 시작이 한 바이트 밀리면 129라인에 걸쳐 양 끝에서 다른 객체와 섞일 여지가 있다.

## 두 사본을 직접 추적하기

이미 읽어 둔 깨끗한 캐시 사본만 있는 단순 모형이다. DMA 전 인계는 완료되었고 장치가 쓴 뒤에도 캐시 사본이 자동으로 무효화되지 않는다고 가정한다.

```c
#include <assert.h>
#include <stdio.h>

struct line { unsigned byte, valid; };

static unsigned cpu_read(struct line *c, unsigned memory) {
    if (!c->valid) {
        c->byte = memory;
        c->valid = 1;
    }
    return c->byte;
}

int main(void) {
    unsigned memory = 0x11u;
    struct line cache = {memory, 1};
    memory = 0x77u;
    unsigned stale = cpu_read(&cache, memory);
    cache.valid = 0;
    unsigned fresh = cpu_read(&cache, memory);
    assert(stale == 0x11u && fresh == 0x77u);
    printf("before=%#x after=%#x\n", stale, fresh);
}
```

`before=0x11 after=0x77`이다. `cache.valid = 0`은 모형의 상태 전이다. 실제 캐시는 C 변수 대입으로 무효화할 수 없다. 앞 편의 순서 문제에서는 장치가 너무 일찍 주소를 읽었다. 여기서는 장치의 쓰기가 이미 끝났고 CPU가 다른 사본을 읽었다. 관찰 결과가 비슷해도 필요한 검증이 다르다.

## 4 KiB 쓰기로 돌아가기

슬롯 3의 명령을 읽고, 내부 버퍼를 정하고, Rx를 발행해 수신 완료를 확인했다. 데이터 검증에 실패했다면 다음 세 관측을 나눠 기록하자.

1. **주소**. 엔진이 수락한 목적지와 길이가 예상한 버퍼 범위와 일치했나?
2. **순서**. 엔진이 데이터를 쓰고 나서 올린 완료를 CPU가 올바른 순서로 확인했나?
3. **사본과 수명**. CPU가 올바른 세대의 버퍼를 소유하고 최신 사본을 읽었나?

SSD Mini Lab에서 파일을 다시 읽어 불일치를 확인했다면 그것은 호스트 관점의 증거다. 위 세 관측이 없을 때 SSD 내부 캐시 일관성 결함으로 원인을 단정하지 않는다.

## 스스로 확인하기

1. 데이터 버퍼를 uncached로 두면 큐 발행 순서를 위한 검토도 생략할 수 있을까?
2. 캐시 사본에 CPU가 수정한 유일한 값이 남았다. 무효화만 해도 되는가?

> [!answer]- 해설
> 1. 해당 매핑의 데이터 캐시 사본 문제는 줄지만, 접근 순서와 소유권 및 완료 조건은 따로 확인해야 한다.
> 2. 보존해야 할 수정은 유실될 수 있다. 다른 주체가 쓰기 전에 인계를 설계하고 서로 독립된 데이터는 같은 라인에 섞이지 않게 한다.

## 출처와 읽을 곳

- [Cosmos+ · memory_map.h](https://freshliver.github.io/ocp-fw/memory__map_8h_source.html) 69~100행에서 데이터와 완료 표 및 관리 영역의 분류를 확인한다.
- [AMD/Xilinx · Cortex-A9 xil_cache.c](https://raw.githubusercontent.com/Xilinx/embeddedsw/master/lib/bsp/standalone/src/arm/cortexa9/xil_cache.c) `Xil_DCacheInvalidateRange`의 라인 크기와 양 끝 예외 처리를 확인한다.
- [Linux · Dynamic DMA mapping Guide](https://docs.kernel.org/core-api/dma-api-howto.html) Streaming DMA mappings, CPU와 장치 사이 동기화, 라인 공유 주의사항을 참고한다.

[학습 주제의 출발점](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63) · 구현 사례는 연구용 Cosmos+ OpenSSD 기준이다. C11 예제는 PC에서 원리를 확인하는 독립 모형이다.
