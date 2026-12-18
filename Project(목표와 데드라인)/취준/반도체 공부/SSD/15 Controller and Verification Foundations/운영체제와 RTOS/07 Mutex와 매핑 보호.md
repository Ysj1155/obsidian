---
title: 07 Mutex와 매핑 보호
aliases:
  - Mutex
  - 뮤텍스와 상호 배제
tags:
  - ssd
  - firmware
  - operating-systems
  - mutex
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 07 Mutex와 매핑 보호

[[06 Race Condition과 GC의 오래된 매핑|이전 · Race Condition]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#운영체제와 RTOS|운영체제와 RTOS 목차]]  ·  [[08 Semaphore와 요청 슬롯 수|다음 · Semaphore]]

> [!question] 매핑을 보호할 때 어디서 잠그고 어디서 풀어야 할까?

## 보호할 문장을 먼저 적기

뮤텍스(mutex)는 한 번에 한 소유자만 보호된 구간을 수행하도록 조율하는 잠금이다. 누가 획득했는지가 중요하고, 소유한 태스크가 해제한다. 이미 사용 중인 뮤텍스를 기다리면 RTOS는 기다리는 태스크를 실행 후보에서 빼고 다른 일을 시킬 수 있다. 시간 제한이나 즉시 실패 방식도 가능하므로 획득 실패 뒤에 보호 대상에 접근하지 않게 해야 한다.

GC가 X의 데이터를 옮길 때 보호할 문장은 이렇다. **내가 복사한 버전이 아직 X의 최신 버전일 때만 새 위치를 공개한다.** 호스트 쓰기와 GC를 포함해 그 조건을 바꿀 수 있는 모든 경로가 같은 보호 규칙을 따라야 한다.

## 잠금을 얼마나 오래 잡을까?

한 가지 방법은 복사 시작부터 NAND 완료까지 잠그는 것이다. 단순하지만 같은 보호 범위를 쓰는 요청은 플래시가 끝날 때까지 기다린다. 완료를 처리할 작업도 그 잠금이 필요하면 서로 기다리게 된다. 다음은 긴 복사를 보호 구간 밖으로 옮기는 설계다.

1. 잠금 안에서 X의 현재 위치와 버전을 읽고, 복사 중 원본이 지워지지 않도록 참조를 확보한다. 잠금을 푼다.
2. 원본을 읽고 새 위치에 프로그램한다. 실패하면 후보를 공개하지 않고 자원을 정리한다.
3. 다시 잠그고 처음의 위치와 버전을 현재 값과 비교한다. 같으면 관련 매핑을 일관되게 갱신한다. 다르면 새 후보를 폐기 대상으로 남긴다.
4. 원본 참조와 임시 자원을 정리한다. 다른 사용자가 남아 있는 위치는 바로 지우지 않는다.

논리 주소별 잠금만으로 역방향 표, 블록별 유효 수, 여유 목록을 함께 보호할 수 있는지는 추가 설계가 필요하다. 전원 손실 시 복구 순서도 별개의 문제다.

## 실제 펌웨어는 어떻게 소유자를 정할까?

DeepFlash의 ILOCK 작업자는 주소에 따른 잠금과 소유자 정보를 관리한다. 같은 LBA가 이미 잠겼으면 기존 소유자의 ID를 돌려주어 해당 작업자에게 일을 넘길 수 있게 한다. 요청자가 플래시 작업이 끝날 때까지 계속 기다리는 비용을 줄이려는 설계다. 이것은 메시지를 통해 소유권을 조율하는 사례다. 일반 RTOS의 `k_mutex_lock` 호출과 구현이 같다고 볼 수는 없다.

## 재검사와 변경을 한 구간으로 묶기

아래 프로그램은 C11 스레드 라이브러리의 실제 뮤텍스를 사용한다. 순서를 고정하려고 호스트 갱신은 같은 실행 흐름에서 두 잠금 구간 사이에 호출한다. 물리 페이지 수명과 역방향 표는 생략했다.

```c
#include <assert.h>
#include <stdio.h>
#include <threads.h>
#include <stdlib.h>

static mtx_t lock;
static unsigned page = 100, version = 7;

static void check(int rc) {
    if (rc != thrd_success) exit(EXIT_FAILURE);
}

int main(void) {
    check(mtx_init(&lock, mtx_plain));
    check(mtx_lock(&lock));
    unsigned source = page, seen = version;
    check(mtx_unlock(&lock));

    check(mtx_lock(&lock));
    page = 245;
    ++version;
    check(mtx_unlock(&lock));

    check(mtx_lock(&lock));
    int publish = page == source && version == seen;
    if (publish) {
        page = 300;
        ++version;
    }
    check(mtx_unlock(&lock));
    assert(!publish && page == 245);
    printf("published=%d page=%u\n", publish, page);
    mtx_destroy(&lock);
}
```

`published=0 page=245`다. 한 스레드인 이 실행에서 결과를 바꾼 것은 재검사다. 여러 스레드에서는 마지막 재검사와 변경을 같은 뮤텍스로 보호해야 그 사이에 다시 끼어드는 일을 막을 수 있다. C11 스레드를 지원하는 환경에서 `-pthread`로 빌드한다.

## 스스로 확인하기

1. GC만 잠금을 사용하고 호스트 쓰기는 그대로 둬도 안전할까?
2. A가 잠근 뒤 완료 ISR이 대신 해제해도 될까?

> [!answer]- 해설
> 1. 보호 규칙에 참여하지 않는 쓰기를 막을 수 없다. 공통 잠금이나 단일 소유자 경로가 필요하다.
> 2. 소유자가 해제하는 뮤텍스의 규칙과 맞지 않는다. ISR에서는 허용된 이벤트 전달 수단을 사용하고 태스크가 자신의 잠금을 정리한다.

## 출처와 읽을 곳

- [Zephyr · Mutexes](https://docs.zephyrproject.org/latest/kernel/services/synchronization/mutexes.html) 소유자, 대기와 우선순위 상속을 확인한다.
- [Zhang 등 · DeepFlash, FAST 2020](https://files.usenix.org/s3fs-public/cdn/fast20-zhang_jie.pdf) 5.2절에서 잠금 소유자 ID와 요청 전달 방식을 본다.
- [Cosmos+ · garbage_collection.c](https://freshliver.github.io/ocp-fw/garbage__collection_8c_source.html) 검사할 원본 위치와 갱신할 대상 표를 찾는다.
- [WG14 · C11 위원회 초안 N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf) 7.26.4절의 C11 mutex 함수를 참고한다.

[학습 주제의 출발점](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63) · C11 예제는 PC에서 실행 순서와 결과를 확인하는 모형이다. 실제 RTOS나 보드의 실행 시간을 측정하지 않는다.
