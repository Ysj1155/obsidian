---
title: 01 NAND Cell과 문턱전압 및 3D 구조
aliases:
  - Cell과 문턱전압
  - 낸드 스트링과 워드라인
tags:
  - ssd
  - firmware
  - nand
  - threshold-voltage
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 01 NAND Cell과 문턱전압 및 3D 구조

[[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NAND Flash|NAND Flash 목차]]  ·  [[02 SLC MLC TLC QLC와 pSLC 캐시|다음 · SLC부터 QLC까지]]

> [!question] 전원이 꺼진 뒤 어떤 물리량을 다시 읽을까?

## 셀을 읽는다는 말의 전기적 의미

한 셀을 게이트 전압으로 전류를 조절하는 트랜지스터로 생각하자. 전하 저장층에 남은 전하에 따라 채널이 켜지기 시작하는 게이트 전압, 즉 문턱전압(Vth)이 달라진다. 플로팅 게이트는 절연된 도체에, 전하 트랩 방식은 절연막의 트랩에 전하를 저장한다. 전원을 내려도 전하가 즉시 사라지지 않으므로 상태를 구분할 수 있다. 시간이 지나도 전압이 영원히 같은 것은 아니다.

### 직렬인데 어떻게 하나를 고를까?

```text
Bit line → 선택 게이트 → 셀 3 → 셀 2 → 셀 1 → 셀 0 → 선택 게이트 → 소스
                         Vpass    Vref    Vpass    Vpass
```

셀 2를 읽는 단순화한 경로다. 나머지 워드라인에는 비선택 셀들이 통과할 수 있도록 Vpass를 가한다. 선택한 워드라인에는 판독 기준 Vref를 걸고 비트라인의 전도 여부를 센스 앰프로 구분한다. 이상적인 모형에서 Vth가 Vref보다 낮으면 켜진다. 실제 비트 값과 전압 상태의 대응은 부품의 부호화에 달려 있다. 이 과정을 여러 비트라인에서 병렬로 수행해 페이지 데이터를 만든다.

Vpass가 너무 낮으면 비선택 셀이 전류를 막을 수 있고, 반복 노출은 읽기 교란과 관련된다. 이 두 조건 때문에 “읽기 전압을 낮추면 언제나 좋다”는 결론이 나오지 않는다.

## 3D에서 무엇이 수직인가

평면 NAND에도 직렬 스트링이 있다. 대표적인 3D NAND는 수직 채널과 여러 층의 워드라인을 이용해 같은 바닥 면적 위에 저장 셀을 늘린다. 층수는 기하 구조, TLC의 3은 셀당 비트 수다. 제조 과정에서 층별 특성이 다를 수 있어 같은 P/E 횟수인데도 오류 분포가 달라지는지 관찰할 가치가 있다.

## 판독 기준 하나를 움직여 보기

교육용 두 상태 L과 H의 측정값을 임의 단위로 정했다. L은 낮고 H는 높다. 기준보다 낮으면 L이라고 판정한다.

```c
#include <assert.h>
#include <stdio.h>
static int errors(int ref) {
    const int low[] = {10, 18, 24}, high[] = {23, 29, 35};
    int n = 0;
    for (int i = 0; i < 3; ++i)
        n += (low[i] >= ref) + (high[i] < ref);
    return n;
}
int main(void) {
    assert(errors(18) == 2 && errors(22) == 1);
    printf("ref18=%d ref22=%d ref24=%d\n", errors(18), errors(22), errors(24));
}
```

결과는 `ref18=2 ref22=1 ref24=2`다. L의 24와 H의 23 순서가 뒤집혀 있어 기준 하나로 모두 맞힐 수 없다. 여기서 [[ECC]]가 필요해진다.

Cosmos+ `IssueNandReq`는 `V2FReadPageTriggerAsync`에 채널 제어 주소, way, row를 넘긴다. 코어가 셀마다 전류를 재지 않는다. 셀과 주변 회로가 감지하고 펌웨어는 읽을 주소와 완료 후 행동을 결정한다. 이 코드만으로 임의의 Vref를 직접 설정할 수 있다고 해석하지 않는다.

## 스스로 확인하기

1. 선택하지 않은 셀에도 전압을 거는 이유는?
2. 3D NAND라면 반드시 TLC인가?

> [!answer]- 해설
> 1. 직렬 경로가 열려야 선택 셀에 의한 차이를 볼 수 있다.
> 2. 적층 구조와 한 셀에 구별하는 상태 수는 다른 설계 축이다.

## 출처와 읽을 곳

- [Cai 외 · NAND 오류 특성과 복구](https://arxiv.org/pdf/1706.08642) 셀, 스트링, 감지와 임계 전압 분포를 다룬 3절을 본다.
- [Luo 외 · 3D NAND 초기 보존 손실과 층별 차이](https://arxiv.org/abs/1807.05140) 실제 3D NAND의 층별 차이를 확인한다.
- [Cosmos+ · request_schedule.c](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html) `IssueNandReq` 1026~1030행에서 읽기 시작 인자를 본다.

개념으로 돌아가기 · [[NAND Flash와 NOR Flash의 차이]] · [[SSD 기본 원리와 구조]]
