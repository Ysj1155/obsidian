---
title: 07 PVB와 지연 보정의 판단 경계
aliases:
  - PVB Decision Boundary
  - 지연 보정 후보 선택
tags:
  - ssd
  - firmware
  - ftl
  - recovery
  - pvb
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 07 PVB와 지연 보정의 판단 경계

[[06 GC 희생 블록과 복사 비용|이전 · Victim Selection]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#FTL과 복구|FTL과 복구 목차]]  ·  [[08 Checkpoint와 Journaling|다음 · FTL Checkpoint and Journal]]

> [!question] 어떤 블록을 더 조사해야 GC의 선택이 바뀔까?

## 3편의 캐시 미스가 GC까지 따라오는 이유

LPN 7이 새 위치로 바뀔 때 옛 위치를 모르면 어느 블록의 유효 비트를 고쳐야 할까? 이전 주소가 변환 캐시에 없다면 정확한 위치를 찾기 위해 주소표를 읽어야 할 수 있다. 이런 비용을 뒤로 미루면 쓰기 경로는 가벼워질 수 있지만, GC가 볼 때 무효 페이지 수가 실제보다 적게 보인다. PVB(Page Validity Bitmap)는 각 물리 페이지의 유효 여부를 나타낸다. 프로젝트에서는 그로부터 보이는 **무효 수**를 점수로 쓴다.

Cosmos+처럼 무효 수에 따라 후보 목록을 운영하면 이 숫자의 정확도가 선택에 직접 영향을 준다. Dayan과 Bonnet의 논문은 플래시 상주 매핑에서 생기는 문제를 다룬다. 네 프로젝트의 Lazy Gecko-lite와 아래 gate는 연구 아이디어를 실험하기 위한 별도 모델이다. Cosmos+가 이 gate를 구현했다는 뜻이 아니다.

## White-box: 읽을지 결정하는 점수와 읽은 뒤 점수

`_gate_pvb_window_candidates`의 decision boundary 분기는 사용 중인 GOOD 블록 전체에서 보이는 무효 수의 최댓값을 찾는다. 보정 창 밖의 블록도 기준이 될 수 있다. 기준에서 margin을 빼되 0 아래로 내리지 않는다. 창 안의 블록은 pending이 최소량 이상이고 보이는 값에 pending을 더하면 그 문턱에 닿을 때 통과한다.

예를 들어 16페이지 블록, 창 밖 최고 7, margin 1, 최소 pending 2라면 다음과 같다. 숫자는 설명용이다.

| 후보 | 보이는 수 | pending | 합 | 보정 대상인가 |
|---|---:|---:|---:|---|
| A | 5 | 1 | 6 | 최소량 미달 |
| B | 3 | 3 | 6 | 통과 |
| C | 2 | 3 | 5 | 문턱 미달 |

B가 통과해도 B를 지운다는 뜻은 아니다. **보정 전** gate는 읽기 비용을 쓸 대상을 고른다. **보정 후** 비용 정책은 이미 읽은 결과에 벌점을 줄 수 있다. 예컨대 보정 점수 7에서 읽기 4회에 가중치 1을 적용하면 3이다. 가중치를 바꿔도 이미 수행한 읽기가 취소되지는 않는다.

## C11 실험: 임계값에서 동점 처리

```c
#include <assert.h>
#include <stdio.h>
static int inspect(int stale, int pending, int best, int margin) {
    int threshold = best > margin ? best - margin : 0;
    return pending >= 2 && stale + pending >= threshold;
}
int main(void) {
    assert(!inspect(5, 1, 7, 1));
    assert(inspect(3, 3, 7, 1));
    assert(!inspect(2, 3, 7, 1));
    printf("B with zero margin=%d\n", inspect(3, 3, 7, 0));
}
```

margin 0에서는 B도 제외된다. 읽기를 줄이면 잘못 고른 victim의 복사량이 늘 수 있다. 같은 workload와 OP에서 보정 읽기, 이동 페이지, WAF를 함께 비교한다.

> [!answer]- PVB가 부정확하면 최신 데이터도 바로 사라질까?
> 후보 순위만 틀리고 이동 전에 L2P로 재검사한다면 주로 비용 문제다. PVB만 믿고 살아 있는 페이지를 건너뛴 채 지우면 무결성 문제가 된다.

## 출처와 읽을 곳

- [Dayan과 Bonnet · Garbage Collection Techniques for Flash-Resident Page-Mapping FTLs](https://arxiv.org/abs/1504.01666) 이전 위치를 모르는 덮어쓰기와 유효성 관리.
- [Cosmos+ · garbage_collection.c](https://freshliver.github.io/ocp-fw/garbage__collection_8c_source.html) 무효 수를 사용하는 공개 펌웨어 비교.
- [White-box · ssd_gc_lab/models.py](file:///C:/Users/nei11/venv/venv/GC/ssd_gc_lab/models.py) `_gate_pvb_window_candidates`의 임계값과 후보 집합.
- [White-box · tests/test_pvb_greedy_policy.py](file:///C:/Users/nei11/venv/venv/GC/tests/test_pvb_greedy_policy.py) 비용 벌점과 정규화 비교.

[[10 Concepts/FTL|FTL 기본 개념]] · [[SSD FTL-GC White-box Validation Lab|White-box 프로젝트]]
