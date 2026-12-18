---
title: 03 NAND Channel과 Die 및 Plane 병렬성
aliases:
  - Channel과 Die 및 Plane
  - 낸드 병렬 구조
tags:
  - ssd
  - firmware
  - nand
  - parallelism
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 03 NAND Channel과 Die 및 Plane 병렬성

[[02 SLC MLC TLC QLC와 pSLC 캐시|이전 · SLC부터 QLC까지]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NAND Flash|NAND Flash 목차]]  ·  [[04 NAND Page와 Block 및 OOB|다음 · Page와 Block 및 OOB]]

> [!question] 칩을 두 배로 늘리면 대역폭도 두 배일까?

## 물리 부품과 명령을 내릴 단위를 구별하기

SSD 기판 위의 검은 패키지 개수를 세는 것만으로 동시에 몇 건을 처리할지 알 수 없다. 한 패키지에 여러 die가 들어갈 수 있고, 버스와 내부 회로를 공유하기 때문이다.

| 단위 | 의미 | 펌웨어에서 물어볼 것 |
|---|---|---|
| Channel | 컨트롤러와 NAND 사이의 전송 경로 | 지금 누가 이 버스를 쓰는가? |
| Target | 칩 선택 신호 등으로 선택하는 대상 | 어떤 대상을 활성화했는가? |
| Die | 물리적으로 분리된 실리콘 조각 | 어떤 자원을 공유하는가? |
| LUN | NAND 명령에서 독립 동작을 구분하는 논리 단위 | 다른 LUN이 busy일 때 무엇을 시작할 수 있나? |
| Plane | LUN 내부의 배열 구획 | 어떤 주소 조합이 multi-plane 조건을 만족하나? |

Way는 컨트롤러가 한 채널에서 대상을 구별하는 구현 용어로 쓰인다. 특정 보드의 way, die, LUN 번호가 일치하더라도 보편적인 등식은 아니다. NAND LUN을 호스트 NVMe namespace와도 분리한다.

## 2개 die에서 감지와 전송 겹치기

한 채널의 독립 대상 A와 B에 순서대로 읽기를 건다. 명령 전달 2 µs, 배열 감지 50 µs, 데이터 전송 20 µs로 둔다. 감지하는 동안 채널을 비워 줄 수 있고, 전송은 한 번에 하나만 가능하다고 가정한다.

| 구간 | 채널 | A | B |
|---|---|---|---|
| 0~4 | A 명령 2, B 명령 2 | 2부터 감지 | 4부터 감지 |
| 4~52 | 사용 가능 | 감지 | 감지 |
| 52~72 | A 전송 | 데이터 출력 | 54에 준비 후 대기 |
| 72~92 | B 전송 | 완료 | 데이터 출력 |

두 건을 완전히 직렬로 하면 144 µs다. 완전히 독립된 두 채널에서 동시에 시작할 수 있다면 이 모형에서 72 µs다. 같은 채널에서는 그 중간이 된다.

```c
#include <assert.h>
#include <stdio.h>
int main(void) {
    unsigned a_end = 2 + 50 + 20, b_ready = 4 + 50;
    unsigned b_start = a_end > b_ready ? a_end : b_ready;
    assert(b_start + 20 == 92);
    printf("bus_wait=%u finish=%u\n", b_start - b_ready, b_start + 20);
}
```

`bus_wait=18 finish=92`다. B가 늦은 원인은 감지 실패가 아니라 이미 A가 점유한 버스다.

Cosmos+ `SchedulingNandReq`는 채널별 함수로 들어가 way 상태와 준비 여부를 검사한다. `IssueNandReq`가 READ와 READ_TRANSFER를 나눠 다루는 이유도 이 시간표에 대입할 수 있다. Multi-plane은 별도 기능이다. 지원하는 연산, 서로 다른 plane, 페이지 위치와 블록 주소 제약을 확인해야 한다. plane 두 개가 보인다는 이유만으로 임의의 요청 둘을 합칠 수는 없다.

## 스스로 확인하기

1. 두 요청의 시간 합에서 52 µs를 줄인 근거는?
2. [[03 Scheduling과 NAND 작업 선택]]에서 CPU 우선순위를 높이면 B의 18 µs가 없어질까?

> [!answer]- 해설
> 1. B의 명령과 감지를 A의 감지 및 전송 중에 진행했다. 데이터 전송 둘은 직렬이다.
> 2. 이미 점유된 공유 버스를 바꾸지 않는 한 대기가 남는다.

## 출처와 읽을 곳

- [ONFI · Open NAND Flash Interface 5.1](https://onfi.org/files/onfi_5_1_final_1%2C-d-%2C0%20%281%29.pdf) 3.1.1 Multi-plane Addressing과 LUN operation 제약을 본다.
- [Cosmos+ · request_schedule.c](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html) `SchedulingNandReqPerCh`와 `IssueNandReq`를 비교한다.

개념으로 돌아가기 · [[NAND Flash와 NOR Flash의 차이]] · [[SSD 기본 원리와 구조]]
