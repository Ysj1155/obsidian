---
title: 07 Function Pointer와 완료 콜백
aliases:
  - Function Pointer
  - 함수 포인터
tags:
  - ssd
  - firmware
  - c-language
  - callback
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: standard-and-implementation
related_projects:
  - ftl-gc-whitebox-lab
---

# 07 Function Pointer와 완료 콜백

[[06 Undefined Behavior와 요청 범위 검사|이전 · Undefined Behavior]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#C 언어|C 심화 목차]]  ·  [[08 Memory Pool과 요청 슬롯 관리|다음 · Memory Pool]]

> [!question] DMA가 끝났을 때 누구의 어떤 함수를 호출해야 할까?

**함수 포인터는 호출할 함수를 값으로 저장하는 방법**이다. 펌웨어가 다른 일을 하다가 나중에 완료 이벤트를 받는 경우, 요청 안에 후속 처리 함수와 그 함수가 사용할 상태를 함께 보관할 수 있다. 나중에 호출하도록 전달한 함수를 콜백(callback)이라고 부른다.

## 선언을 읽는 순서

- `int *finish(int status)`는 int를 받아 int 포인터를 반환하는 함수다.
- `int (*finish)(int status)`는 int를 받아 int를 반환하는 함수를 가리키는 포인터다. 이름을 감싼 괄호가 차이를 만든다.
- `typedef void (*done_fn)(void *, int);`는 인자 두 개를 받고 반환값이 없는 함수의 포인터 타입에 done_fn이라는 이름을 붙인다.

`req.done = on_dma;`는 호출할 함수를 등록한다. `req.done(req.ctx, 0);`에서 비로소 실행한다. `ctx`는 어떤 요청의 상태를 바꿀지 정한다. 같은 함수를 수백 개의 요청이 공유해도 맥락은 각각 다를 수 있다.

## 쓰기 요청 17의 완료 이벤트

호스트 데이터를 가져온 뒤 NAND 기록을 준비하는 단순 모델이다. 콜백은 **DMA 단계의 결과**를 처리한다. 여기서 성공해도 호스트에 쓰기 성공을 보고할 시점은 더 검토해야 한다.

```c
#include <assert.h>
#include <stdbool.h>
#include <stdio.h>

typedef void (*done_fn)(void *ctx, int status);
struct pending { done_fn done; void *ctx; };
struct request { unsigned cid; unsigned calls; bool can_program; };

static void on_dma(void *ctx, int status)
{
    struct request *r = ctx;
    ++r->calls;
    r->can_program = (status == 0);
}

static bool dispatch(struct pending *p, int status)
{
    done_fn fn = p->done;
    void *ctx = p->ctx;
    if (fn == NULL) return false;
    p->done = NULL;
    p->ctx = NULL;
    fn(ctx, status);
    return true;
}

int main(void)
{
    struct request a = {17, 0, false}, b = {18, 0, false};
    struct pending first = {on_dma, &a}, second = {on_dma, &b};
    bool ok_b = dispatch(&second, -1);
    bool ok_a = dispatch(&first, 0);
    bool duplicate = dispatch(&first, 0);
    assert(ok_a && ok_b && !duplicate);
    assert(a.calls == 1 && a.can_program);
    assert(b.calls == 1 && !b.can_program);
    printf("cid=%u program=%d duplicate=%d\n",
           a.cid, a.can_program, duplicate);
    return 0;
}
```

먼저 제출한 17번보다 18번을 먼저 완료시켰다. 18번은 실패해도 17번에는 영향이 없다. 각 콜백이 자기 ctx만 갱신하기 때문이다. 출력은 `cid=17 program=1 duplicate=0`이다.

**함수를 호출하기 전에 등록을 지운 이유**도 중요하다. 콜백 안에서 같은 이벤트 처리를 다시 호출하거나 다음 단계를 등록할 수 있다. 먼저 지우면 같은 등록을 두 번 소비하거나 새 등록을 뒤늦게 지우는 실수를 피할 수 있다. 이 예제는 단일 실행 흐름을 가정한다. 두 코어가 동시에 `p->done`을 읽을 수 있으면 별도의 동기화가 필요하다.

## 소스 두 곳을 비교해 읽기

[Cosmos+의 handle_nvme_io_cmd](https://freshliver.github.io/ocp-fw/nvme__io__cmd_8c_source.html)는 명령 종류를 보고 Read와 Write 처리 함수로 분기한다. 이처럼 **명령에 따라 실행할 작업을 고르는 시점**과 **먼저 맡긴 작업의 결과가 돌아오는 시점**을 구분해 보자. 전자는 switch나 함수 포인터 표로, 후자는 이벤트와 콜백으로 구현할 수 있다.

[SPDK의 spdk_nvme_cmd_cb](https://spdk.io/doc/nvme_8h.html)는 등록할 때 전달한 문맥과 명령 완료 정보를 받는다. 호스트 측 NVMe 라이브러리에서 볼 수 있는 실제 콜백 예다. 위 코드에서는 같은 패턴을 SSD 내부의 DMA 완료에 적용했다.

## 잘못된 호출을 막는 규칙

1. **호환되는 함수 타입**을 사용한다. 인자 수나 타입이 다른 함수를 강제로 캐스트해 호출하면 UB가 된다. 규격이 다르면 올바른 시그니처의 작은 중간 함수를 작성한다.
2. **문맥의 수명**을 지킨다. `void *`에는 타입 정보가 없다. 콜백이 끝날 때까지 해당 객체가 같은 요청의 소유인지 확인한다. [[01 Pointer와 요청 객체의 수명]]
3. **실행 위치**를 확인한다. 인터럽트 문맥에서 호출되는지 이벤트 루프에서 호출되는지에 따라 기다리는 작업이나 잠금을 쓸 수 있는 범위가 달라진다.
4. **슬롯을 재등록한 뒤의 중복**은 별도 문제다. 옛 완료가 새 함수를 호출하지 않도록 [[08 Memory Pool과 요청 슬롯 관리|세대 번호]]를 확인한다.

## 확인 문제

1. 예제에서 두 번째 등록도 `&a`로 잘못 지정하면 어떤 검사에서 실패할까?
2. `dispatch`가 true를 반환했는데도 NAND 기록을 진행할 수 없는 경우는?

> [!answer]- 해설
> 1. a는 두 번 호출되고 b는 한 번도 호출되지 않는다. 최종 성공 여부만 보면 a의 마지막 성공이 첫 실수를 숨긴다. 호출 횟수도 검사한 이유다.
> 2. 18번처럼 실패 결과를 정상적으로 전달한 경우다. dispatch 반환값은 콜백 전달 성공을, status는 DMA 결과를 표현한다.

## 출처와 읽을 곳

- [WG14 N1570 · C11 위원회 초안](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf) 6.3.2.3 문단 1과 8, 6.5.2.2, 6.7.6.3에서 객체 포인터 변환과 함수 타입, 호출 규칙을 읽는다.
- [GCC 경고 옵션](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html)에서 `-Wcast-function-type`의 탐지 범위를 확인한다.

[펌웨어 공부 추천 대화](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63)에서 주제를 골랐다. 예제는 일반 PC에서 원리를 확인하는 독립된 C11 프로그램이다.
