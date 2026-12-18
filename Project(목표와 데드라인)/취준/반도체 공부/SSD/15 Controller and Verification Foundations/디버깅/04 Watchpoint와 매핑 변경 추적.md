---
title: 04 Watchpoint와 매핑 변경 추적
aliases:
  - Data Watchpoint
  - 주소 변경 감시
tags:
  - ssd
  - firmware
  - ftl
  - debugging
  - watchpoint
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 04 Watchpoint와 매핑 변경 추적

[[03 GDB 조건부 Breakpoint|이전 · Conditional Breakpoint]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#디버깅|디버깅 목차]]  ·  [[05 Call Stack과 비동기 요청 추적|다음 · Call Stack]]

> [!question] LPN 7의 주소를 바꾼 주체가 호스트 쓰기인지 GC인지 어떻게 찾을까?

## 범인을 모르면 주소가 아니라 값을 따라간다

3편에서는 표를 바꾸는 함수 이름을 알고 있었다. 이번에는 읽기 직전의 매핑이 예상과 다르다는 사실만 안다. 쓰기 경로, GC, 마모 평준화 중 어디에 중단점을 걸어야 할까? 서로 다른 경로가 **같은 엔트리를 수정한다면** 그 엔트리의 값이 바뀌는 순간을 잡는 쪽이 빠르다.

GDB의 `watch expr`은 표현식 값의 변화, `rwatch`는 읽기, `awatch`는 읽기 또는 쓰기 접근을 겨냥한다. 뒤의 두 명령은 하드웨어 지원이 필요하다. 같은 값을 다시 저장한 경우 일반 watch는 조용할 수 있다. 하드웨어 감시 자원은 개수, 정렬, 폭에 제약이 있고 소프트웨어 방식은 실행 속도를 크게 바꿀 수 있다.

## C11 실습: 두 작성자를 구분한다

```c
#include <assert.h>
#include <stdio.h>
static unsigned l2p[8] = { [7] = 12 };
static void overwrite(void) { l2p[7] = 31; }
static void migrate(void) { l2p[7] = 48; }
int main(void) {
    overwrite();
    migrate();
    printf("L7=%u\n", l2p[7]);
    assert(l2p[7] == 48);
}
```

`gcc -O0 -g demo.c -o demo` 후 GDB에서 실행할 순서다.

```gdb
start
watch -location l2p[7]
info breakpoints
continue
bt
continue
bt
continue
```

예상 변화는 `12 → 31 → 48`이다. 첫 정지에서는 호스트 덮어쓰기를 흉내 낸 `overwrite`, 두 번째에서는 이동을 흉내 낸 `migrate` 주변을 본다. 대상에 따라 감시 중단 시 PC가 저장 명령 뒤를 가리킬 수 있다. 마지막 값 48만 봤을 때는 중간에 31을 거쳤는지조차 알 수 없었다.

## Cosmos+에 적용하기

`InitAddressMap`이 끝난 뒤 테이블이 유효한지 확인한다. `watch logicalSliceMapPtr`는 테이블을 가리키는 **포인터 자체**를 감시한다. 찾는 것은 보통 `watch -location logicalSliceMapPtr->logicalSlice[7].virtualSliceAddr`다. 버전별 필드 타입과 디버거의 지원 폭을 먼저 확인한다. 같은 주소가 이후 다른 객체에 재사용되면 감시 대상을 다시 잡아야 한다. CPU의 감시점만으로 모든 DMA 접근까지 포착한다고 가정하지 않는다.

## White-box에서 대응하는 증거

Python 딕셔너리의 한 키를 고정 메모리 주소로 간주하지 않는다. `_map_lpn`의 `cause`를 본다. 새 항목은 `map_create`, 기존 항목은 원인에 따라 `map_update`, `gc_remap`, `wear_leveling_remap`으로 갈린다. 삭제는 `_unmap_lpn`이라는 별도 경로다. 정상 API를 우회한 변경은 이벤트를 남기지 않을 수 있으니 마지막에는 실제 표와 대조한다.

> [!answer]- GC가 주소를 바꿨다면 데이터 손상인가?
> 아니다. GC는 위치를 바꾸되 같은 최신 내용을 보존해야 한다. 바뀌기 전후의 LPN, 원본 버전, 목적지 내용과 그 사이의 호스트 갱신 여부를 확인한다.

## 출처와 읽을 곳

- [GDB · Set-Watchpoints](https://sourceware.org/gdb/current/onlinedocs/gdb/Set-Watchpoints.html) 위치 감시와 하드웨어 한계.
- [Cosmos+ · address_translation.c](https://freshliver.github.io/ocp-fw/address__translation_8c_source.html) `InitAddressMap`과 논리 슬라이스 엔트리.
- [White-box · ssd_gc_lab/models.py](file:///C:/Users/nei11/venv/venv/GC/ssd_gc_lab/models.py) `_map_lpn`과 `_unmap_lpn`, 세 호출 원인.
- [White-box · tests/test_ftl_mapping_lifecycle.py](file:///C:/Users/nei11/venv/venv/GC/tests/test_ftl_mapping_lifecycle.py) 생성, 갱신, TRIM, GC별 기대 사건.

[[10 Concepts/FTL|FTL 기본 개념]] · [[SSD FTL-GC White-box Validation Lab|White-box 프로젝트]]
