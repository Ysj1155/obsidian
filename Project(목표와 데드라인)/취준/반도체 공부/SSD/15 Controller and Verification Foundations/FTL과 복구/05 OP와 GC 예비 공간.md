---
title: 05 OP와 GC 예비 공간
aliases:
  - GC Reserve
  - 호스트 할당과 회수 여유
tags:
  - ssd
  - firmware
  - ftl
  - recovery
  - capacity
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 05 OP와 GC 예비 공간

[[04 TRIM과 무효화 이후의 복구|이전 · Deallocation Recovery]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#FTL과 복구|FTL과 복구 목차]]  ·  [[06 GC 희생 블록과 복사 비용|다음 · Victim Selection]]

> [!question] 빈 페이지가 8개인데 왜 쓰기를 거부할까?

## 용량표와 할당기에서 말하는 여유는 다르다

물리 공간을 100, 호스트에 제공하는 공간을 80으로 놓자. 차이는 20이다. 이를 사용자 용량으로 나누면 OP 25%, 물리 용량으로 나누면 비노출 비율 20%다. 같은 장치에서도 분모가 다르면 숫자가 달라진다. 이 산수에서는 메타데이터 등 다른 용도를 생략했다.

펌웨어가 지금 묻는 질문은 더 좁다. **이번 쓰기를 받아도 다음 GC를 끝낼 수 있는가?** 이미 쓴 블록에서 유효 페이지 세 개를 옮기려면 먼저 목적지 세 칸이 필요하다. 모든 공간을 호스트에 내줘 버리면 지우기 위해 복사해야 하고 복사하려면 지워야 하는 상황이 생긴다.

| 구분 | 무엇을 세나 | 혼동하기 쉬운 점 |
|---|---|---|
| OP | 노출 용량과 물리 용량 차이 | 항상 비어 있는 고정 주소 구간은 아님 |
| GC reserve | 일반 할당이 넘지 않을 하한 | GC 목적지로는 쓸 수 있음 |
| 대체 블록 | 불량 위치를 대신할 자원 | 정상 쓰기에 전부 내줄 수 없음 |
| 열린 블록 잔여 공간 | 쓰기 진행 중 남은 페이지 | 통째로 빈 블록 수와 다름 |

## Cosmos+와 White-box의 서로 다른 문턱

Cosmos+에서 `FindFreeBlock` 호출부를 따라가면 일반 쓰기와 GC용 공간 확보가 어떻게 구분되는지 보인다. 특정 다이에 공간이 모자라면 장치 전체 합계가 넉넉해도 배치 제약을 받는다. 이 구현의 임계값을 그대로 네 실험에 대입하지 않는다.

모델의 `RESERVED_FREE_BLOCKS` 기본값은 2이고 작은 구성에서는 제한된다. `test_degraded_capacity_matrix.py`의 4블록 × 4페이지, seed 7 조건에서 서로 다른 주소를 계속 쓰면 `HostReserveExhausted` 시점에 빈 블록 2개, 빈 페이지 8개가 남는다. `reserve_block_denials`가 증가하고 무결성 검사 결과는 비어 있어야 한다. 이 테스트에서는 덮어쓰기가 없어 회수할 무효 페이지도 얻기 어렵다.

## C11 실험: 새 블록을 열 때만 보는 조건

```c
#include <assert.h>
#include <stdio.h>
static int can_open(unsigned free_blocks, unsigned reserve, int host) {
    return host ? free_blocks > reserve : free_blocks > 0;
}
int main(void) {
    assert(can_open(3, 2, 1));
    assert(!can_open(2, 2, 1));
    assert(can_open(2, 2, 0));
    printf("free pages=%u\n", 2u * 4u);
}
```

`free pages=8`. 열린 블록, 불량 처리, 복사에 필요한 실제 페이지 수는 생략했다. GC가 블록을 열 수 있다는 것과 순공간을 회수할 수 있다는 것도 다르다.

> [!answer]- 하한을 0으로 낮추면 용량 문제가 해결될까?
> 지금 한 번 더 받을 수 있어도 나중에 유효 데이터 이동이 막힐 수 있다. 거절 시점뿐 아니라 이후 회수 가능량과 실패 시 이전 매핑 보존을 본다.

## 출처와 읽을 곳

- [Cosmos+ · address_translation.c](https://freshliver.github.io/ocp-fw/address__translation_8c_source.html) 일반 및 GC용 free block 할당 경로.
- [Agrawal 외 · Design Tradeoffs for SSD Performance](https://static.usenix.org/events/usenix08/tech/full_papers/agrawal/agrawal_html/index.html) 예비 용량과 청소 비용의 관계.
- [White-box · ssd_gc_lab/models.py](file:///C:/Users/nei11/venv/venv/GC/ssd_gc_lab/models.py) `RESERVED_FREE_BLOCKS`와 `for_host` 분기.
- [White-box · tests/test_degraded_capacity_matrix.py](file:///C:/Users/nei11/venv/venv/GC/tests/test_degraded_capacity_matrix.py) 호스트 예약 한계와 무결성 검사.

[[10 Concepts/FTL|FTL 기본 개념]] · [[SSD FTL-GC White-box Validation Lab|White-box 프로젝트]]
