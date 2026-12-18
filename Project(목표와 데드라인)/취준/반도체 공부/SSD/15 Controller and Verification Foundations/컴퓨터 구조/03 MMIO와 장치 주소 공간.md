---
title: 03 MMIO와 장치 주소 공간
aliases:
  - MMIO
  - 메모리 매핑 입출력
tags:
  - ssd
  - firmware
  - computer-architecture
  - mmio
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 03 MMIO와 장치 주소 공간

[[02 Register와 명령 슬롯|이전 · Register]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#컴퓨터 구조|컴퓨터 구조 목차]]  ·  [[04 Cache와 FTL 데이터 버퍼|다음 · Cache]]

> [!question] 슬롯 3의 명령을 읽으려면 어느 주소에 몇 번 접근할까?

## 주소를 읽었는데 왜 장치가 반응할까?

CPU가 어떤 주소로 읽기 요청을 보내면 시스템의 주소 해석 회로가 그 요청을 받을 대상을 정한다. 주소에 따라 RAM이 응답할 수도 있고 장치의 상태 회로가 응답할 수도 있다. 장치 기능을 메모리 주소 공간에 배치하는 방식을 **Memory-Mapped I/O**라고 한다.

CPU에서 비슷한 load/store 명령을 사용해도 대상마다 규칙이 다르다. 어떤 레지스터는 읽으면 대기 항목 하나가 빠지고 어떤 레지스터는 1을 쓴 비트만 지워진다. 디버깅하려고 한 번 더 읽는 행위조차 동작을 바꿀 수 있다. 이런 부작용은 각 레지스터 명세를 확인해야 하며 아래 FIFO가 반드시 읽을 때 빠진다고 가정하지 않는다.

## 호스트와 SSD 안쪽의 주소를 구별하기

호스트 드라이버가 [[PCIe]]를 통해 [[NVMe]] 제출 큐의 doorbell을 쓰는 장면과 SSD 코어가 내부 명령 FIFO를 읽는 장면은 서로 다른 주소 공간에서 일어난다. 호스트가 쓴 큐 tail 값은 큐가 어디까지 채워졌는지를 알린다. SSD 쪽의 `cmdSlotTag`는 가져온 명령이 내부의 어디에 놓였는지 찾는 데 쓰인다.

Cosmos+ `get_nvme_cmd`의 순서를 따라가자.

1. `IO_READ32(NVME_CMD_FIFO_REG_ADDR)`로 명령이 유효한지 확인한다.
2. 유효하면 `NVME_CMD_SRAM_ADDR + cmdSlotTag * 64`에서 명령 시작 주소를 구한다.
3. `idx`가 0부터 15까지 변하는 동안 `addr + idx * 4`를 읽는다. 32비트 워드 16개로 64바이트짜리 명령 한 건을 가져온다.

첫 읽기의 대상은 상태를 알려 주는 레지스터이고 뒤의 16회는 명령을 저장한 SRAM 창이다. 둘 다 같은 읽기 함수를 사용한다. 4 KiB 쓰기에서 이 64바이트는 전송할 데이터를 지정하는 명령이다. 데이터 본문 4096바이트는 따로 움직인다.

## 종이 위 주소를 코드로 계산하기

연습용 SRAM 시작 주소를 `0x1000`으로 두고 슬롯 3의 첫 워드와 마지막 워드를 구한다. 이 값은 실제 포인터로 역참조하지 않는다.

```c
#include <assert.h>
#include <stdio.h>

int main(void) {
    unsigned base = 0x1000u, slot = 3u;
    unsigned first = base + slot * 64u;
    unsigned last = first + 15u * 4u;
    assert(first == 0x10c0u && last == 0x10fcu);
    printf("first=%#x last=%#x next=%#x\n", first, last, last + 4u);
}
```

`first=0x10c0 last=0x10fc next=0x1100`이 나온다. 마지막 4바이트를 포함하면 `0x10ff`까지다. 바이트 단위 주소 계산과 C 포인터 연산도 구별하자. `uint32_t *p`에서 `p + 1`은 8비트 바이트 환경에서 이미 4바이트 전진한다.

## 보드에서 확인할 것

[[05 Volatile과 장치 레지스터]]에서 본 `volatile`은 컴파일러가 접근을 다루는 방식과 관련된다. 접근 폭, 정렬, 바이트 순서, 메모리 속성, 쓰기가 장치까지 도달하는 조건은 해당 플랫폼의 접근 함수와 명세에서 확인한다. 예를 들어 일부 버스의 쓰기는 중간 버퍼가 먼저 받아 준다. 이때 도달 확인을 위한 읽기가 필요하다면 명세가 지정한 안전한 대상을 골라야 한다.

## 스스로 확인하기

1. 슬롯 3에서 `idx == 16`까지 읽으면 무슨 일이 생길까?
2. 32비트 레지스터를 8비트씩 네 번 읽어 합치면 왜 곤란할 수 있을까?

> [!answer]- 해설
> 1. `0x1100`은 다음 슬롯의 첫 워드다. 출력 배열도 16워드라면 쓰기 범위까지 넘는다.
> 2. 장치가 8비트 접근을 지원하지 않거나, 도중에 상태가 변하거나, 읽을 때마다 부작용이 생길 수 있다.

## 출처와 읽을 곳

- [Cosmos+ · host_lld.c](https://freshliver.github.io/ocp-fw/host__lld_8c_source.html) `get_nvme_cmd` 242~257행의 두 종류의 읽기를 찾는다.
- [SPDK · Submitting I/O to an NVMe Device](https://spdk.io/doc/nvme_spec.html) 호스트의 제출 큐와 doorbell을 확인한다.
- [Linux · Bus-Independent Device Accesses](https://docs.kernel.org/driver-api/device-io.html) 접근 폭과 posted write 설명을 참고한다. Linux 함수는 비교 사례다.
- [GCC · Volatiles](https://gcc.gnu.org/onlinedocs/gcc/Volatiles.html) 일반 메모리와 volatile 접근 사이의 순서 제약을 확인한다.

[학습 주제의 출발점](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63) · 구현 사례는 연구용 Cosmos+ OpenSSD 기준이다. C11 예제는 PC에서 원리를 확인하는 독립 모형이다.
