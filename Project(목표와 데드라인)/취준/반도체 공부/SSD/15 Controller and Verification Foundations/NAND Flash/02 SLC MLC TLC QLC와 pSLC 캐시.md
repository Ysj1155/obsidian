---
title: 02 SLC MLC TLC QLC와 pSLC 캐시
aliases:
  - SLC부터 QLC까지
  - 셀당 비트와 쓰기 캐시
tags:
  - ssd
  - firmware
  - nand
  - pslc
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 02 SLC MLC TLC QLC와 pSLC 캐시

[[01 NAND Cell과 문턱전압 및 3D 구조|이전 · Cell과 문턱전압]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NAND Flash|NAND Flash 목차]]  ·  [[03 NAND Channel과 Die 및 Plane 병렬성|다음 · Channel과 Die 및 Plane]]

> [!question] 쓰기 속도가 꺾인 위치가 캐시 크기일까?

## 같은 셀에 비트를 하나 더 넣는 비용

셀 하나에 b비트 조합을 표현하려면 2의 b제곱만큼 구별 가능한 상태가 필요하다. 하나의 전압 축 위에 상태를 배열하면 이웃 사이의 경계는 상태 수보다 하나 적다.

| 명칭 | 비트/셀 | 상태 | 전체 상태를 나누는 경계 |
|---|---:|---:|---:|
| SLC | 1 | 2 | 1 |
| MLC, 통상적 제품 표기 | 2 | 4 | 3 |
| TLC | 3 | 8 | 7 |
| QLC | 4 | 16 | 15 |

넓은 의미의 multi-level에는 TLC와 QLC도 포함된다. 같은 전압 범위를 더 많은 상태로 나누면 분포 이동을 감당할 여유가 줄어든다. 그렇다고 QLC의 한 페이지를 읽을 때 항상 15번 감지하는 것은 아니다. 한 워드라인의 셀들이 여러 논리 페이지의 비트를 함께 담을 수 있고 필요한 비교는 페이지와 부호화 방식에 따라 다르다.

## pSLC를 쓰는 이유와 반대급부

여러 비트를 담을 수 있는 NAND 일부를 셀당 한 비트로 운용하면 빠른 쓰기 공간을 만들 수 있다. 같은 수의 셀을 TLC로 쓸 때 원시 용량이 30 GiB라면 단순한 비트 수 계산상 SLC 모드는 10 GiB다. 실제 할당량에는 예약 공간, 상태와 정책이 개입한다.

Sandisk nCache 4.0은 SLC 쓰기 캐시를 사용하는 공개 제품 사례다. 나중에 유효 데이터를 고밀도 영역으로 옮기는 일을 folding이라고 부른다. FTL은 그 사이 덮어쓰인 주소를 걸러야 한다. 옛 캐시 사본을 복사한 뒤 최신 매핑을 덮어쓰면 [[06 Race Condition과 GC의 오래된 매핑]]의 문제가 생긴다. 이미 무효화된 데이터를 생략할 수 있으므로 모든 쓰기가 정확히 두 번 발생한다고 단정할 수도 없다.

## 그래프가 꺾인 위치를 계산하기

초기 빈 캐시 12 GiB, 초당 3 GiB 유입, 동시에 초당 1 GiB를 고밀도 영역으로 옮겨 그만큼 즉시 재사용 가능하다고 가정한다. 호스트 데이터가 모두 캐시로 들어가는 모형이다.

```c
#include <assert.h>
#include <stdio.h>
int main(void) {
    unsigned free_gib = 12, host = 0, seconds = 0;
    while (free_gib >= 2) {
        free_gib -= 3u - 1u;
        host += 3;
        ++seconds;
    }
    assert(seconds == 6 && host == 18);
    printf("seconds=%u host_GiB=%u\n", seconds, host);
}
```

6초에 18 GiB를 썼는데 캐시의 초기 빈 공간은 12 GiB였다. 실제 기기에서는 folding과 호스트 쓰기가 채널을 공유하고 블록 회수에도 시간이 든다. 따라서 속도 하락 직전의 누적 쓰기량은 캐시 용량의 직접 측정값이 아니다.

## 스스로 확인하기

1. 같은 캐시가 처음부터 절반만 비어 있다면 위 조건에서 몇 초 뒤 차는가?
2. 이 지연이 호스트 페이지 캐시 때문인지 판단하려면?

> [!answer]- 해설
> 1. 6 GiB / (2 GiB/s) = 3초다.
> 2. 동일한 파일 경로에서 호스트 캐시 정책, 실제 장치 전송량, 초기 여유와 유휴 시간, 온도를 함께 본다. `direct=1`만으로 SSD의 pSLC가 꺼지지는 않는다.

## 출처와 읽을 곳

- [Micron · Choosing the right NAND](https://www.micron.com/products/storage/nand-flash/choosing-the-right-nand) 제조사의 셀당 비트 수와 기술별 특성을 비교한다.
- [Cai 외 · NAND 오류 특성과 복구](https://arxiv.org/pdf/1706.08642) 다중 페이지 프로그램과 판독 과정을 읽는다.
- [Sandisk · nCache 4.0](https://documents.sandisk.com/content/dam/asset-library/en_us/assets/public/sandisk/collateral/solution-brief/solution-brief-ncache-4-bridging-speed-capacity-reliability.pdf) 제품별 쓰기 캐시와 folding 사례다. 위 수치는 가상이다.

개념으로 돌아가기 · [[NAND Flash와 NOR Flash의 차이]] · [[SSD 기본 원리와 구조]]
