---
title: 06 Race Condition과 GC의 오래된 매핑
aliases:
  - Race Condition
  - 경쟁 조건과 매핑 갱신
tags:
  - ssd
  - firmware
  - operating-systems
  - race-condition
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 06 Race Condition과 GC의 오래된 매핑

[[05 Message Queue와 요청 전달|이전 · Message Queue]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#운영체제와 RTOS|운영체제와 RTOS 목차]]  ·  [[07 Mutex와 매핑 보호|다음 · Mutex]]

> [!question] GC 복사가 성공했는데 어떻게 새 데이터가 사라질까?

## ECC도 통과한 옛 데이터

[[SSD FTL-GC White-box Validation Lab|FTL-GC Lab]]의 매핑을 떠올리자. 논리 페이지 X의 현재 위치는 P100이고 값은 A다. GC는 블록을 비우기 위해 A를 P300으로 옮긴다. 같은 시간에 호스트가 X에 새 값 B를 쓰고 P245에 기록한다. 세 페이지 모두 정상적으로 읽힌다. 어떤 페이지가 최신인지 판단하려면 **물리적으로 잘 기록됐는가**와 **현재 논리 주소가 어느 버전을 가리키는가**를 분리해야 한다.

경쟁 조건(race condition)은 허용된 실행 순서에 따라 프로그램이 지켜야 할 조건이 깨질 수 있는 상황이다. 한 코어에서도 작업을 바꾸거나 인터럽트가 끼면 순서가 달라진다. C의 데이터 레이스(data race)는 더 구체적인 개념이다. 서로 다른 스레드의 충돌하는 접근 중 하나 이상이 비원자적이고, 양쪽 사이에 happens-before 관계가 없으면 C11에서 정의되지 않은 동작이 된다. 모든 접근을 원자적으로 바꾸어도 잘못된 판단 순서는 남을 수 있다.

## 공개 GC 코드에서 찾을 두 방향

Cosmos+ `garbage_collection.c` 81~86행에서 희생 블록의 페이지를 가상 슬라이스 주소(VSA)로 바꾼다. 역방향 표로 논리 슬라이스 주소(LSA)를 찾고 다시 정방향 표를 읽어 처음 VSA와 같은지 확인한다. 역방향 정보가 남아 있더라도 정방향 표가 다른 위치를 가리키면 현재 데이터로 취급할 수 없다.

127행 부근에는 GC가 새 목적지를 매핑에 반영하는 코드가 있다. `address_translation.c`의 `AddrTransWrite`도 이전 위치를 무효화하고 두 방향의 표를 쓴다. 두 경로를 병렬 태스크로 나눈다면 이들이 어떤 조건에서 교차할 수 있을지 검토해야 한다. 다음은 병렬화한 가상 설계의 반례다. 원본 펌웨어에서 같은 결함을 재현했다는 주장은 아니다.

## 호스트가 어느 틈에 들어오면 실패할까?

GC가 X를 검사한 뒤 교체하는 순서는 고정한다. 호스트 쓰기 H를 그 전, 그 사이, 그 뒤에 한 번씩 넣는다. GC는 A의 위치만 바꿀 권한이 있고, 새 값 B를 덮어쓸 권한은 없다.

```c
#include <assert.h>
#include <stdio.h>

static unsigned run(unsigned gap) {
    unsigned map = 100;
    if (gap == 0) map = 245;
    int eligible = map == 100;
    if (gap == 1) map = 245;
    if (eligible) map = 300;
    if (gap == 2) map = 245;
    return map;
}

int main(void) {
    assert(run(0) == 245 && run(1) == 300 && run(2) == 245);
    printf("before=%u between=%u after=%u\n", run(0), run(1), run(2));
}
```

출력은 `before=245 between=300 after=245`다. 두 번째 경우 GC가 보관한 `eligible`은 과거의 판단이다. 호스트가 그 뒤에 X를 갱신했는데도 GC가 P300을 공개해 옛값 A를 되살렸다. 단일 스레드로 사건을 나열했으므로 C 데이터 레이스를 실제로 일으키지 않고 논리 오류를 관찰할 수 있다.

## 검증 로그에 남기고 싶은 것

X에 대해 연산 주체, 확인한 이전 주소와 세대, 교체 직전의 현재 주소와 세대, 후보 주소, 교체 성공 여부를 기록한다. 복사한 데이터의 체크섬만으로는 B가 A로 돌아갔는지 판정하기 어렵다. 복구 중에도 최신 상태를 지키려면 별도로 저널과 복구 순서를 확인해야 한다.

## 스스로 확인하기

1. 검사 직전에 매핑을 한 번 더 읽기만 하면 충분할까?
2. X가 P100에서 P245로 갔다가 새 데이터와 함께 다시 P100을 쓴다면?

> [!answer]- 해설
> 1. 마지막 검사와 변경 사이에도 다른 작업이 들어올 수 있다. 두 동작을 같은 보호 범위 안에 두거나 하나의 조건부 교체로 묶는다.
> 2. 주소만 보면 변화가 감춰지는 ABA 문제다. 세대 번호나 물리 위치 재사용 제한이 필요하다.

## 출처와 읽을 곳

- [Cosmos+ · garbage_collection.c](https://freshliver.github.io/ocp-fw/garbage__collection_8c_source.html) 희생 페이지의 정·역방향 확인과 새 위치 등록을 따라간다.
- [Cosmos+ · address_translation.c](https://freshliver.github.io/ocp-fw/address__translation_8c_source.html) `AddrTransWrite` 903~914행을 읽는다.
- [OSTEP · Common Concurrency Problems](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-bugs.pdf) 32.2절에서 쪼개지면 안 되는 동작 사이에 다른 동작이 들어오는 사례를 본다.
- [WG14 · C11 위원회 초안 N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf) 5.1.2.4절의 데이터 레이스 정의를 참고한다.

[학습 주제의 출발점](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63) · C11 예제는 PC에서 실행 순서와 결과를 확인하는 모형이다. 실제 RTOS나 보드의 실행 시간을 측정하지 않는다.
