---
title: 03 DFTL과 주소 변환 캐시
aliases:
  - Translation Cache
  - 주소 변환 캐시
tags:
  - ssd
  - firmware
  - ftl
  - recovery
  - translation
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 03 DFTL과 주소 변환 캐시

[[02 Out-of-place Update와 덮어쓰기|이전 · Out-of-place Update]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#FTL과 복구|FTL과 복구 목차]]  ·  [[04 TRIM과 무효화 이후의 복구|다음 · Deallocation Recovery]]

> [!question] 데이터를 읽기 전에 주소부터 읽어야 할 때는 언제일까?

## 1 TiB를 찾아가는 데 드는 메모리

1 TiB의 논리 공간을 4 KiB씩 나누면 2²⁸개다. 위치 하나를 4 B로 표현해도 정방향 표만 **1 GiB**다. 8 B 엔트리라면 2 GiB다. 역방향 정보, 유효성 비트, 복구 기록, 데이터 버퍼는 아직 포함하지 않았다. 주소를 세밀하게 관리하면 작은 쓰기에 유리하지만 표가 커진다.

DFTL의 발상은 주소표 자체도 플래시에 두고 자주 쓰는 매핑만 빠른 메모리에 두는 것이다. CMT는 캐시된 매핑, GTD는 필요한 매핑 묶음이 저장된 위치를 가리키는 디렉터리다. 예컨대 묶음당 4개면 LPN 9는 묶음 2의 오프셋 1이다. 캐시 미스라면 디렉터리로 해당 묶음을 찾아 매핑을 얻은 다음 사용자 데이터를 찾는다.

## 펌웨어의 비용은 미스 한 번으로 끝나지 않는다

바뀐 매핑을 dirty라고 한다. 캐시가 꽉 찼을 때 깨끗한 항목은 버릴 수 있지만 dirty 항목은 다른 복구 가능한 곳에 반영해야 한다. 같은 묶음의 변경을 모으면 쓰기를 줄일 수 있다. 반대로 데이터 읽기 앞에 변환 읽기가 직렬로 끼면 지연이 길어질 수 있다. Cosmos+의 직접 인덱싱과 DFTL 논문의 수요 적재는 비교 대상이지 같은 구현이 아니다.

## White-box에서 손으로 맞추는 LRU

`test_translation_cache.py`의 용량 2, 묶음 크기 4 예다. 왼쪽이 가장 오래된 항목이고 별표는 dirty다. W의 조회와 그 뒤 갱신을 따로 센다.

| 요청 | 최초 조회 | 처리 후 캐시 | 밀려난 항목 |
|---|---|---|---|
| W0 | miss | 0* | 없음 |
| W1 | miss | 0*, 1* | 없음 |
| R0 | hit | 1*, 0* | 없음 |
| W2 | miss | 0*, 2* | 1* |
| R1 | miss | 2*, 1 | 0* |

조회 hit 1, miss 4, 갱신 hit 3, dirty 퇴출 2다. `translation_page_read_candidates=4`는 모델이 세는 후보 수다. 모든 주소가 같은 묶음에 있어도 엔트리별 캐시라면 서로 밀어낸다. 실제 NAND read가 4회였다는 측정값은 아니다.

## C11 실험: 묶음 수와 미스 수 구분

```c
#include <assert.h>
#include <stdio.h>
int main(void) {
    unsigned misses[] = {0, 1, 2, 1};
    unsigned groups = 0;
    for (unsigned i = 0; i < 4; ++i)
        groups |= 1u << (misses[i] / 4u);
    assert(groups == 1u);
    printf("misses=4 group_mask=%u\n", groups);
}
```

마스크의 0번 비트 하나만 켜졌다. 묶음 단위로 보관한다면 재사용할 여지가 있다는 뜻이지 실제 읽기 수의 보장은 아니다.

> [!answer]- lookup hit와 update hit를 합쳐 4/5로 발표해도 될까?
> 아니다. 한 쓰기가 두 종류의 접근을 만든다. 조회 적중률은 1/5다.

## 출처와 읽을 곳

- [Gupta 외 · DFTL](https://cs.uwaterloo.ca/~brecht/courses/856-Topics-In-Computer-Systems-2009/Possible-Readings/io/dftl-flash-asplos-2009.pdf) CMT, GTD와 dirty 엔트리 퇴출 처리.
- [Cosmos+ · address_translation.c](https://freshliver.github.io/ocp-fw/address__translation_8c_source.html) Cosmos+의 슬라이스 맵 직접 접근.
- [White-box · ssd_gc_lab/translation.py](file:///C:/Users/nei11/venv/venv/GC/ssd_gc_lab/translation.py) 엔트리 조회와 갱신 집계.
- [White-box · ssd_gc_lab/translation_page.py](file:///C:/Users/nei11/venv/venv/GC/ssd_gc_lab/translation_page.py) 묶음 단위 모델.
- [White-box · tests/test_translation_cache.py](file:///C:/Users/nei11/venv/venv/GC/tests/test_translation_cache.py) LRU 순서와 후보 카운터 기대값.

[[10 Concepts/FTL|FTL 기본 개념]] · [[SSD FTL-GC White-box Validation Lab|White-box 프로젝트]]
