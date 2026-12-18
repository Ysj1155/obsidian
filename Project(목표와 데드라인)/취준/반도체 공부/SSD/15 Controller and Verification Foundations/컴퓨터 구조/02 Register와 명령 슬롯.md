---
title: 02 Register와 명령 슬롯
aliases:
  - Register
  - CPU 레지스터와 장치 레지스터
tags:
  - ssd
  - firmware
  - computer-architecture
  - register
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 02 Register와 명령 슬롯

[[01 Arm과 SSD 컨트롤러의 역할 분담|이전 · Arm]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#컴퓨터 구조|컴퓨터 구조 목차]]  ·  [[03 MMIO와 장치 주소 공간|다음 · MMIO]]

> [!question] 명령 슬롯 번호를 읽은 뒤에도 장치 상태가 바뀔 수 있을까?

## 같은 이름을 가진 두 저장 장소

`unsigned slot = read_status();`를 읽을 때 값이 어디에 있는지 세 단계로 나눠 보자. 장치 안에 현재 상태를 담은 회로가 있다. 코어가 그 상태를 읽으면 반환된 비트들이 CPU 레지스터에 담길 수 있다. C 코드에서는 그 결과에 `slot`이라는 이름을 붙인다. 컴파일러는 이 변수를 필요에 따라 레지스터에 두거나 스택에 저장하거나 없앨 수도 있다.

| 구분 | CPU 범용 레지스터 | 장치 레지스터 |
|---|---|---|
| 누가 의미를 정하는가 | 명령어 아키텍처와 호출 규약 | 해당 하드웨어의 레지스터 명세 |
| 예 | Arm의 `r0`에 담긴 함수 인자 | 명령 FIFO에서 읽은 유효 표시와 슬롯 번호의 원천 |
| 값이 달라지는 계기 | 명령 실행, 함수 호출 등 | 새 명령 도착, 장치 동작, 소프트웨어 쓰기 등 |

장치 상태를 읽어 만든 지역 사본은 읽던 순간의 기록이다. 이후 장치가 바뀌어도 사본이 자동으로 갱신되지는 않는다. 반대로 한 이벤트를 해석할 때 매 필드마다 다시 읽으면 각각 다른 시점의 값을 섞을 수 있다.

## 한 번 읽고 여러 필드를 꺼내는 이유

Cosmos+의 `get_nvme_cmd`는 `NVME_CMD_FIFO_REG_ADDR`에서 32비트를 한 번 읽어 `nvmeReg.dword`에 담는다. `cmdValid`가 1일 때 같은 사본에서 큐 ID, `cmdSlotTag`, 시퀀스 번호를 꺼낸다. 이어 슬롯 번호로 명령 SRAM 주소를 계산한다. 슬롯 번호는 컨트롤러 안에서 명령을 찾는 표식이다. 호스트의 논리 블록 주소(LBA)와 쓰임새가 다르다.

이번에는 반대 방향을 보자. `set_auto_rx_dma(cmdSlotTag, cmd4KBOffset, devAddr, autoCompletion)`의 네 인자는 모두 `unsigned int`다. 일반적인 AAPCS32에서 32비트 정수 네 개를 독립된 함수에 넘기면 순서대로 `r0, r1, r2, r3`를 쓴다. 함수 안에서 이 값들을 장치용 명령 형식으로 다시 조립한다. 인라인 최적화가 적용되면 실제 호출 경계가 사라질 수 있다.

## 서로 다른 명령을 섞어 보기

연습용 형식에서 비트 8은 valid, 하위 8비트는 슬롯이다. 실제 Cosmos+ 비트 배치와는 별개다. 읽기 사이에 장치가 상태를 갱신했다고 가정한다.

```c
#include <assert.h>
#include <stdio.h>

int main(void) {
    unsigned device = 0x103u;
    unsigned snap = device;
    device = 0x007u;
    unsigned valid = (snap >> 8) & 1u;
    unsigned same = snap & 0xffu;
    unsigned mixed = device & 0xffu;
    assert(valid && same == 3 && mixed == 7);
    printf("valid=%u slot=%u mixed=%u\n", valid, same, mixed);
}
```

`valid=1 slot=3 mixed=7`이다. 두 번째 값의 valid는 0인데도 첫 읽기의 valid를 붙이면 슬롯 7이 유효한 것처럼 보인다. 한 번 읽어서 해결되는 범위는 그 한 워드까지다. 명령 전체를 읽을 동안 슬롯이 유지된다는 보장은 별도의 슬롯 할당 및 해제 규칙에서 찾아야 한다.

[[04 Bit Operation과 명령 필드]]에서 마스크를 복습하고, [[08 Memory Pool과 요청 슬롯 관리]]에서 번호가 재사용되는 시점을 확인하자.

## 스스로 확인하기

1. 호출 직전 `r0`가 3이었다. 호출 이후에도 원래 슬롯 번호가 남아 있다고 가정할 수 있을까?
2. `cmdValid`가 0인데 슬롯 필드에 7이 남아 있다면 무엇을 해야 할까?

> [!answer]- 해설
> 1. AAPCS32에서는 호출된 함수가 r0를 바꿀 수 있다. 나중에 필요한 값은 호출자가 보존해야 한다.
> 2. 이 경로에서는 해당 사본으로 명령 SRAM을 읽지 않는다. 다음 유효한 명령을 기다린다.

## 출처와 읽을 곳

- [Arm · AAPCS32](https://github.com/ARM-software/abi-aa/blob/main/aapcs32/aapcs32.rst) Core registers 절에서 인자, 반환값과 호출 뒤 보존 규칙을 확인한다.
- [Cosmos+ · host_lld.c](https://freshliver.github.io/ocp-fw/host__lld_8c_source.html) `get_nvme_cmd` 237행 부근과 `set_auto_rx_dma` 419행 부근을 대조한다.

[학습 주제의 출발점](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63) · 구현 사례는 연구용 Cosmos+ OpenSSD 기준이다. C11 예제는 PC에서 원리를 확인하는 독립 모형이다.
