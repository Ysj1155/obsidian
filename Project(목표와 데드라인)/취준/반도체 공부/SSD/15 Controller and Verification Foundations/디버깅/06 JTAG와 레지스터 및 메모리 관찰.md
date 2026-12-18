---
title: 06 JTAG와 레지스터 및 메모리 관찰
aliases:
  - JTAG Debugging
  - 보드 디버깅과 메모리 판독
tags:
  - ssd
  - firmware
  - ftl
  - debugging
  - jtag
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 06 JTAG와 레지스터 및 메모리 관찰

[[05 Call Stack과 비동기 요청 추적|이전 · Call Stack]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#디버깅|디버깅 목차]]  ·  [[07 로그와 이벤트 Trace 및 유실 판독|다음 · Event Tracing]]

> [!question] 컨트롤러 CPU를 멈추면 SSD 전체가 같은 순간에 멈출까?

## GDB와 JTAG가 같은 도구가 아닌 이유

디버거에서 `print`를 입력했는데 대상은 다른 보드에 있다. 누가 실제로 메모리를 읽을까? 한 구성 예는 다음과 같다.

```text
GDB + 해당 빌드 ELF
  → 원격 디버그 프로토콜
  → OpenOCD 같은 디버그 서버
  → 프로브와 JTAG 연결
  → 보드의 TAP 및 디버그 하드웨어
  → 선택한 코어의 레지스터와 접근 가능한 메모리
```

TAP은 Test Access Port다. 보드에 여러 TAP이 있을 수 있고 모든 TAP이 CPU 디버그 대상인 것은 아니다. OpenOCD가 모든 SSD에 통하는 것도 아니다. 지원되는 개발 보드와 제조사가 허용한 디버그 구성에서만 적용한다.

## 멈춘 순간에 확인하는 순서

먼저 연결한 대상과 코어가 맞는지 확인한다. 다음은 올바른 심볼을 로드하고 이미 정지한 개발 대상에서 읽을 항목이다. `pc`와 `sp`는 각각 실행 위치와 스택 위치를 가리키는 일반적인 이름이다.

```gdb
info registers
p/x $pc
p/x $sp
x/4i $pc
bt
p/x logicalSliceMapPtr
p/x &logicalSliceMapPtr->logicalSlice[7]
p/x logicalSliceMapPtr->logicalSlice[7].virtualSliceAddr
```

Cosmos+의 `memory_map.h`에서 맵 시작 주소가 앞 영역 크기에 의존하는 점을 보자. 다른 빌드의 구조체 크기를 써서 주소를 직접 계산하면 옆 엔트리를 읽을 수 있다. 타입이 있는 표현식으로 먼저 보고, 같은 RAM을 바이트로 비교한다. 장치 상태 레지스터는 읽기 자체가 상태를 바꿀 수 있으므로 문서 없이 메모리 전체를 덤프하지 않는다.

## C11 실습: 화면에 보이는 네 바이트 읽기

```c
#include <assert.h>
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>
int main(void) {
    const uint8_t raw[] = {0x34, 0x12, 0, 0};
    uint32_t word = 0;
    for (unsigned i = 0; i < 4; ++i)
        word |= (uint32_t)raw[i] << (8u * i);
    printf("word=0x%08" PRIx32 "\n", word);
    assert(word == 0x1234u);
}
```

리틀 엔디언 형식을 명시적으로 복원하면 `0x00001234`다. 예제는 원시 바이트를 포인터로 강제 변환하지 않는다. GDB에서 `x/4xb raw`와 `x/1xw raw`를 비교할 때는 대상의 엔디언도 확인한다.

## White-box의 정지와 실제 정지

`ParallelNAND.step_event()`를 호출하지 않으면 해당 모델의 가상 시계는 다음 사건으로 넘어가지 않는다. 보드에서 코어 하나를 멈춘다고 DMA, 다른 코어, NAND 내부 동작, 외부 호스트 타임아웃이 함께 정지한다고 가정할 수 없다. 특히 실제 호스트와 연결된 디버그 보드에서는 긴 정지가 별도의 리셋을 일으킬 수 있다. 정지 전후 요청 세대와 로그를 비교하자.

> [!answer]- 같은 RAM을 두 번 봤는데 값이 다르다. 누군가 덮어썼다는 증거인가?
> 다른 작성자 가능성은 있다. 그 전에 같은 주소, 접근 폭, 관찰 주체, 캐시 일관성, 같은 리셋 세대인지 확인한다.

## 출처와 읽을 곳

- [OpenOCD · TAP Declaration](https://openocd.org/doc/html/TAP-Declaration.html) JTAG에서 TAP의 역할.
- [OpenOCD · GDB](https://openocd.org/doc/html/GDB-and-OpenOCD.html) 디버그 서버와 GDB 연결 구조.
- [GDB · Registers](https://sourceware.org/gdb/current/onlinedocs/gdb/Registers.html) 레지스터 이름 및 프레임.
- [GDB · Memory](https://sourceware.org/gdb/current/onlinedocs/gdb/Memory.html) `x/nfu`의 크기와 형식.
- [Cosmos+ · memory_map.h](https://freshliver.github.io/ocp-fw/memory__map_8h_source.html) Cosmos+의 맵 배치.
- [White-box · ssd_gc_lab/parallel_nand.py](file:///C:/Users/nei11/venv/venv/GC/ssd_gc_lab/parallel_nand.py) 가상 시간과 이벤트 단위 진행.

[[10 Concepts/FTL|FTL 기본 개념]] · [[SSD FTL-GC White-box Validation Lab|White-box 프로젝트]]
