---
title: 03 GDB 조건부 Breakpoint
aliases:
  - Conditional Breakpoint
  - 조건부 중단점
tags:
  - ssd
  - firmware
  - ftl
  - debugging
  - breakpoint
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 03 GDB 조건부 Breakpoint

[[02 ELF와 디버그 심볼 및 최적화|이전 · Debug Symbols]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#디버깅|디버깅 목차]]  ·  [[04 Watchpoint와 매핑 변경 추적|다음 · Data Watchpoint]]

> [!question] 수천 번 호출되는 함수에서 LPN 7의 첫 덮어쓰기 직전에만 멈출 수 있을까?

## 실행 위치와 정지 조건을 분리한다

브레이크포인트는 코드가 특정 위치에 도달했을 때 실행을 멈춘다. 핵심은 멈춘 **줄이 이미 끝난 줄인지 앞으로 실행할 줄인지**다. 소스 수준에서는 보통 표시된 줄을 실행하기 전이다. 최적화된 빌드라면 명령어 주소도 확인한다.

같은 주소에 여러 번 쓰는 예에서 `lpn == 7`만 쓰면 최초 생성에도 멈춘다. 새 값을 보기 직전이 목적이라면 이전 매핑의 존재도 조건에 포함하자. 조건식에서 큐를 꺼내거나 카운터를 증가시키는 함수를 호출하면 조사하다가 상태를 바꾼다.

## C11 실습: 첫 번째 갱신만 잡기

```c
#include <assert.h>
#include <stdio.h>
static int l2p[8] = { [7] = -1 };
static void install(int lpn, int ppn) {
    l2p[lpn] = ppn;
}
int main(void) {
    install(7, 12);
    install(1, 20);
    install(7, 31);
    printf("L7=%d\n", l2p[7]);
    assert(l2p[7] == 31);
}
```

`gcc -g -O0 -std=c11 demo.c -o demo`로 빌드하고 `gdb ./demo`에서 아래 순서로 관찰한다. 이 편의 "두 번째"는 LPN 7에 대한 두 번째 쓰기, 즉 첫 덮어쓰기다.

```gdb
break install if lpn == 7 && l2p[7] == 12
info breakpoints
run
print l2p[7]
print ppn
next
print l2p[7]
continue
```

정지 직전 표의 값은 12이고 인자는 31이다. `next` 뒤 대입문을 지났는지 확인하면 31이 보인다. `step`은 호출 안으로 들어가고 `next`는 현재 프레임에서 다음 줄까지 진행한다. `finish`는 현재 함수가 반환할 때까지 진행한다. 다른 중단점이 먼저 걸릴 수도 있다.

## 공개 펌웨어에서 어디를 멈출까

해당 빌드의 Cosmos+ 심볼을 불러온 개발 환경이라면 `break AddrTransWrite if logicalSliceAddr == 7`로 진입을 찾는다. 공개 소스 909행의 `InvalidateOldVsa` **전**에 이전 VSA를 적는다. 911행의 할당 뒤 새 후보를 보고 913~914행의 두 대입이 끝난 뒤 왕복을 검사한다. 913행만 지난 상태로 오류 판정을 내리지 않는다. 여기서 7은 LSA이며 호스트 LBA 7이라는 뜻이 아니다.

## White-box: Python에서는 pdb를 쓴다

GC 루트에서 pytest가 설치된 환경을 가정한 선택 실습이다. `--trace`는 테스트 시작 시 멈추며 일반적인 `--pdb`는 예상하지 않은 실패를 조사할 때 쓴다.

```sh
python -m pytest -q --trace tests/test_ftl_mapping_lifecycle.py::test_mapping_lifecycle_tracks_create_and_overwrite_update
```

```text
(Pdb) b ssd_gc_lab/models.py:1851, lpn == 7 and old_ppn is not None
(Pdb) c
(Pdb) p (lpn, old_ppn, new_ppn, cause)
(Pdb) p self.mapping.get(lpn)
(Pdb) n
(Pdb) p self.mapping.get(lpn)
(Pdb) c
```

1851은 확인한 소스의 `self.mapping[lpn] = new_ppn` 위치다. 파일이 바뀌면 먼저 해당 줄을 찾아 바꾼다. 여기서 멈춘 뒤 다음 줄은 역방향 대입이다. GDB 예제의 PPN 12와 31은 설명용이고 Python의 실제 주소는 튜플이다.

> [!answer]- 조건이 맞는데도 한 번도 멈추지 않는다면?
> 함수가 실제 실행 경로에 있는지부터 확인한다. 병렬 엔진을 실행해 놓고 일반 모델의 갱신 함수에만 중단점을 건 것은 아닌지, 줄과 심볼이 현재 빌드와 맞는지도 본다.

## 출처와 읽을 곳

- [GDB · Set-Breaks](https://sourceware.org/gdb/current/onlinedocs/gdb/Set-Breaks.html) 조건부 중단점과 정지 위치.
- [Python · pdb](https://docs.python.org/3/library/pdb.html) `break filename:lineno, condition`.
- [pytest · Managing failures](https://docs.pytest.org/en/stable/how-to/failures.html) 테스트 진입과 실패 시 디버거 구분.
- [Cosmos+ · address_translation.c](https://freshliver.github.io/ocp-fw/address__translation_8c_source.html) `AddrTransWrite` 903~919행.
- [White-box · ssd_gc_lab/models.py](file:///C:/Users/nei11/venv/venv/GC/ssd_gc_lab/models.py) `_map_lpn`의 연속된 두 대입.
- [White-box · tests/test_ftl_mapping_lifecycle.py](file:///C:/Users/nei11/venv/venv/GC/tests/test_ftl_mapping_lifecycle.py) LPN 7의 생성과 갱신.

[[10 Concepts/FTL|FTL 기본 개념]] · [[SSD FTL-GC White-box Validation Lab|White-box 프로젝트]]
