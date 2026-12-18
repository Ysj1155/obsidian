---
title: 01 Arm과 SSD 컨트롤러의 역할 분담
aliases:
  - Arm
  - SSD 컨트롤러 코어
tags:
  - ssd
  - firmware
  - computer-architecture
  - arm
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 01 Arm과 SSD 컨트롤러의 역할 분담

[[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#컴퓨터 구조|컴퓨터 구조 목차]]  ·  [[02 Register와 명령 슬롯|다음 · Register]]

> [!question] C로 작성한 FTL은 어디서 실행되고 데이터는 누가 옮길까?

## SSD 안에서 C 코드를 실행하는 주체

PC에서 파일을 쓸 때 애플리케이션과 드라이버를 실행하는 CPU가 있다. PCIe 반대편의 SSD에도 프로그램을 실행하는 코어가 있을 수 있다. 두 CPU에 각각 디버거를 붙인다고 상상해 보자. 호스트 쪽에서는 제출 큐에 명령을 쓰는 코드가, SSD 쪽에서는 새 명령이 들어왔는지 확인하는 코드가 보인다. 같은 쓰기 한 건을 두고 서로 다른 프로그램이 진행된다.

**Arm**은 명령어와 레지스터, 예외 처리, 메모리 접근 규칙 등을 정의하는 아키텍처 계열이다. 그 규칙을 구현한 CPU 코어의 한 예가 Cortex-A9다. CPU가 실행할 기계어를 정하는 규칙을 ISA라고 부른다. 반면 함수 인자를 어느 레지스터에 넣을지처럼 서로 다른 컴파일 단위끼리 약속할 사항은 ABI의 영역이다.

## Cosmos+ 보드 그림을 읽는 법

Cosmos+ 튜토리얼의 시스템 그림에서 Zynq-7000 안의 두 영역을 찾자. PS(Processing System)에는 Arm Cortex-A9 코어와 메모리 제어부가 있다. PL(Programmable Logic)은 회로를 구성할 수 있는 영역이다. 여기에 구현한 컨트롤러 로직과 CPU가 주소 공간과 신호를 통해 협력한다. 듀얼 코어가 달렸다는 정보만으로 펌웨어가 두 코어에 일을 어떻게 나눴는지까지 알 수는 없다.

| 읽고 있는 코드 또는 동작 | 누가 일하는가 | 무엇을 남기는가 |
|---|---|---|
| 제출 큐 항목 작성과 doorbell 갱신 | 호스트 드라이버 | 새 명령이 있다는 표시 |
| `NVME_TASK_RUNNING`에서 `get_nvme_cmd` 호출 | SSD의 펌웨어 코어 | 명령 사본과 슬롯 번호 |
| `IssueNvmeDmaReq`에서 버퍼 주소와 전송 단위 선택 | SSD의 펌웨어 코어 | DMA 엔진에 줄 작업 |
| 요청된 데이터 전송 | DMA 하드웨어 | 목적지의 데이터와 진행 상황 |

같은 CPU가 장치 레지스터에 값을 쓰고 다음 명령을 실행하는 동안 하드웨어는 전송을 계속할 수 있다. 그래서 C 함수가 반환된 시점과 전송이 끝난 시점을 구분해야 한다. 펌웨어가 다음 요청을 볼 수 있는지는 그 사이에 기다리는 루프나 다른 자원 제약이 있는지도 봐야 한다.

## 4 KiB 쓰기를 시간축에 놓기

가상의 코어가 작업 등록에 2틱, DMA 엔진이 전송에 8틱을 쓴다고 하자. 서로 독립적인 다음 명령 해석에 3틱이 필요하다. 등록 직후 해석을 시작하면 5틱에 끝나지만 데이터가 준비되는 시간은 여전히 10틱이다. 여기서 1틱은 설명용 시간 단위다.

```c
#include <assert.h>
#include <stdio.h>

int main(void) {
    unsigned issued = 2;
    unsigned dma_done = issued + 8;
    unsigned parsed = issued + 3;
    unsigned consume = parsed > dma_done ? parsed : dma_done;
    assert(parsed < dma_done && consume == 10);
    printf("parse=%u data=%u consume=%u\n", parsed, dma_done, consume);
}
```

출력은 `parse=5 data=10 consume=10`이다. 다음 명령의 주소만 해석하는 일은 앞당길 수 있지만, 전송 중인 버퍼의 바이트를 검사하는 일에는 완료가 필요하다. 실제 코드에서는 틱을 추정해서 기다리지 않고 장치의 완료 조건을 확인한다.

## FTL White-box와 연결하기

Python에서 매핑을 갱신하는 한 줄을 C로 옮겼다고 생각하자. 새 매핑 값을 계산하는 일은 코어가 할 수 있다. 그 값이 가리키는 페이지에 데이터가 실제로 기록되었는지는 별도의 NAND 동작과 성공 상태를 봐야 한다. 시뮬레이터의 함수 호출 순서를 물리적 완료 순서로 읽으면 이 경계를 놓치게 된다. [[01 FSM과 SSD 상태 전이]]에서 상태를 바꾸는 조건을 여기에 대입해 보자.

## 스스로 확인하기

1. CPU가 전송을 시작한 지 3틱 뒤에 다음 명령을 해석했다. 앞 요청의 버퍼도 재사용할 수 있을까?
2. 함수가 인자를 `r0`에 받는다는 약속과 코어가 어떤 명령을 실행할 수 있는지는 어디서 각각 찾을까?

> [!answer]- 해설
> 1. 예제에서는 전송이 5틱 더 남았다. 실제로는 마지막 사용자의 접근이 끝나고 버퍼 소유권이 돌아왔는지 확인한다.
> 2. 전자는 해당 빌드의 호출 규약인 AAPCS32 등에서, 후자는 대상 코어의 ISA 문서에서 찾는다.

## 출처와 읽을 곳

- [Cosmos+ OpenSSD 2017 Tutorial](https://raw.githubusercontent.com/Cosmos-OpenSSD/Cosmos-plus-OpenSSD/master/doc/Cosmos%2B%20OpenSSD%202017%20Tutorial.pdf#page=30) 30쪽 Internal System Overview에서 PS, PL, DDR3 연결 경로를 본다.
- [Arm · AAPCS32](https://github.com/ARM-software/abi-aa/blob/main/aapcs32/aapcs32.rst) Core registers와 Parameter Passing 절을 읽는다.
- [Cosmos+ · nvme_main.c](https://freshliver.github.io/ocp-fw/nvme__main_8c_source.html) 실행 상태에서 명령을 가져오는 분기를 찾는다.
- [Cosmos+ · request_transform.c](https://freshliver.github.io/ocp-fw/request__transform_8c_source.html) `IssueNvmeDmaReq`가 하드웨어에 넘길 값을 준비하는 부분이다.
- [SPDK · Submitting I/O to an NVMe Device](https://spdk.io/doc/nvme_spec.html) 호스트의 제출과 완료 과정을 대조한다.

[학습 주제의 출발점](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63) · 구현 사례는 연구용 Cosmos+ OpenSSD 기준이다. C11 예제는 PC에서 원리를 확인하는 독립 모형이다.
