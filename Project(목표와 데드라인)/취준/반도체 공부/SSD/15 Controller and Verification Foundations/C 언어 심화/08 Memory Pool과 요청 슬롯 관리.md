---
title: 08 Memory Pool과 요청 슬롯 관리
aliases:
  - Memory Pool
  - 메모리 풀
tags:
  - ssd
  - firmware
  - c-language
  - memory-pool
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: standard-and-implementation
related_projects:
  - ftl-gc-whitebox-lab
---

# 08 Memory Pool과 요청 슬롯 관리

[[07 Function Pointer와 완료 콜백|이전 · Function Pointer]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#C 언어|C 심화 목차]]

> [!question] 두 칸이 모두 사용 중일 때 세 번째 요청을 받으면 어떻게 할까?

**메모리 풀은 일정량의 저장 공간을 먼저 확보해 두고 필요할 때 빌려주고 돌려받는 구조**다. 여기서는 크기가 같은 요청 객체를 담는 고정 크기 풀을 다룬다. 메모리 예산과 동시에 보관할 수 있는 요청 수가 코드에 드러난다.

## 풀과 큐는 무엇을 기억할까?

책상 두 개를 빌려 쓰는 작업장을 생각해 보자. 책상은 작업 내용을 펼쳐 두는 공간이고 대기표에는 다음에 쓸 책상 번호만 적혀 있다.

| 구성 | SSD 예시 | 확인할 질문 |
|---|---|---|
| 요청 풀 | CID, LPN, 상태, 버퍼 번호가 든 객체 배열 | 지금 이 칸은 어느 요청의 것인가? |
| 빈 슬롯 큐 | 빌릴 수 있는 슬롯 번호들 | 새 요청에 어느 칸을 줄 수 있는가? |
| 작업 큐 | DMA를 기다리는 요청 번호들 | 다음 처리 순서는 어떻게 되는가? |
| 데이터 버퍼 풀 | 실제 4 KiB 데이터를 담을 공간 | DMA와 NAND 엔진이 모두 사용을 끝냈는가? |

한 호스트 명령이 여러 내부 요청으로 나뉠 수 있다. 요청 객체와 데이터 버퍼도 서로 다른 시점에 해제될 수 있다. 그래서 [[Queue Depth|호스트 QD]]만으로 필요한 슬롯 수를 확정하기 어렵다.

## 실제 펌웨어에서 먼저 찾을 함수

[Cosmos+ request_allocation.c](https://freshliver.github.io/ocp-fw/request__allocation_8c_source.html)를 열고 아래 순서대로 검색한다.

1. `InitReqPool`에서 풀의 위치와 빈 요청 목록을 어떻게 초기화하는지 본다.
2. `GetFromFreeReqQ`에서 처음 꺼내려는 번호가 어디서 오는지, 빈 경우 `SyncAvailFreeReq` 호출 뒤 무엇을 다시 읽는지 본다.
3. `PutToFreeReqQ`에서 반납한 번호가 목록 어디에 연결되는지 확인한다.

아래 예제는 빈 칸을 앞에서부터 찾는 단일 이벤트 루프다. 실제 코드의 큐 구현을 단순화하고 세대 검사에 초점을 뒀다. 탐색 비용은 최악의 경우 슬롯 수에 비례한다.

## 직접 실행해 보는 슬롯 재사용

```c
#include <assert.h>
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>

enum { CAP = 2 };
struct slot { bool busy; unsigned cid; uint32_t gen; };
struct ticket { size_t index; uint32_t gen; };
static struct slot pool[CAP];

static bool take(unsigned cid, struct ticket *out)
{
    for (size_t i = 0; i < CAP; ++i) {
        struct slot *s = &pool[i];
        if (s->busy || s->gen == UINT32_MAX) continue;
        ++s->gen;
        s->busy = true;
        s->cid = cid;
        *out = (struct ticket){i, s->gen};
        return true;
    }
    return false;
}

static bool release(struct ticket t)
{
    if (t.index >= CAP) return false;
    struct slot *s = &pool[t.index];
    if (!s->busy || s->gen != t.gen) return false;
    s->busy = false;
    return true;
}

int main(void)
{
    struct ticket a, b, c;
    bool ok = take(17, &a);
    assert(ok);
    ok = take(18, &b);
    assert(ok);
    ok = take(19, &c);
    assert(!ok);
    ok = release(a);
    assert(ok);
    ok = release(a);
    assert(!ok);
    ok = take(19, &c);
    assert(ok && c.index == a.index && c.gen != a.gen);
    ok = release(a);
    assert(!ok && pool[c.index].busy && pool[c.index].cid == 19);
    printf("slot=%zu cid=%u old_release=%d\n", c.index, pool[c.index].cid, ok);
    ok = release(b);
    assert(ok);
    ok = release(c);
    assert(ok && !pool[0].busy && !pool[1].busy);
    return 0;
}
```

출력은 `slot=0 cid=19 old_release=0`이다. `take`가 실패하면 호출자는 출력 티켓을 사용하지 않고 요청을 대기시키거나 재시도 정책을 적용해야 한다.

| 사건 | 슬롯 0 | 슬롯 1 | 결과 |
|---|---|---|---|
| 17과 18 접수 | 17, 1세대 | 18, 1세대 | 빈 칸 0 |
| 19 접수 시도 | 그대로 | 그대로 | 고갈을 알림 |
| 17 반납 후 재반납 | 비어 있음 | 18, 1세대 | 두 번째 반납은 busy 검사로 거부 |
| 19 재시도 | 19, 2세대 | 18, 1세대 | 같은 주소를 다시 사용 |
| 17의 옛 티켓 도착 | 19, 2세대 | 18, 1세대 | 세대 검사로 거부 |

## 예제가 보장하는 범위

- **세대 번호를 따로 전달해야 한다.** 완료 이벤트에 옛 세대가 남아 있어야 비교할 수 있다. 이벤트가 슬롯 번호만 준다면 재사용 전 완료를 모두 회수하는 등 다른 대책이 필요하다.
- **반납은 실제 접근 종료 뒤에 한다.** 세대 검사는 늦은 소프트웨어 반납을 막는다. 이미 시작한 DMA가 재사용된 메모리에 쓰는 물리적 동작은 막지 못한다.
- **세대 소진과 리셋을 구분한다.** 예제는 최댓값에 도달한 슬롯을 다시 빌려주지 않아 가용량이 줄 수 있다. 리셋 후 번호가 처음부터 시작하면 옛 티켓이 겹칠 수 있다. [[Durable Request Replay]]에서 재시도와 요청 식별 문제를 더 살펴보자.
- **동시 실행에는 보호가 필요하다.** 두 코어가 같은 빈 칸을 고르지 않도록 할당과 반납을 직렬화하거나 보호한다. `volatile`만으로는 해결되지 않는다.

## SSD 검증으로 연결하기

요청 슬롯이 128개이고 한 칸이 64 B라면 8 KiB다. 각 칸에 4 KiB 데이터 버퍼까지 고정으로 붙이면 데이터만 512 KiB가 추가된다. 별도 풀로 두면 두 자원의 최대 사용량을 각자 정할 수 있다. 이때 한쪽만 확보하고 다른 쪽을 무한정 기다리지 않도록 실패 시 반납 규칙도 정한다.

**검증할 성질**은 매 처리 경계에서 사용 중인 칸, 대여 가능한 칸, 세대가 소진돼 제외한 빈 칸의 합이 CAP와 같고 같은 칸에 유효한 소유자가 두 명 생기지 않는 것이다. 풀 고갈 횟수, 최대 동시 사용량, 대기 시간, 잘못된 반납 횟수를 함께 기록한다. [[Resource Contention MVP]]의 자원 대기와 비교해 보자.

## 확인 문제

1. `release`에서 세대 비교를 빼고 busy만 확인하면 표의 어느 줄에서 오류가 날까?
2. 호스트가 모든 슬롯을 사용하고 있고 완료를 위해서는 GC가 필요한데, GC도 슬롯을 빌려야 한다. 어떤 정책을 시험할까?

> [!answer]- 해설
> 1. 마지막 줄이다. 19번의 busy가 참이라 17번의 옛 티켓으로 새 요청을 반납해 버린다.
> 2. GC용 예약 슬롯이나 호스트 접수 상한을 시험한다. 예약량에 따라 호스트 처리량, GC 진행 여부, 최장 대기 시간이 어떻게 달라지는지 비교한다. GC가 필요로 하는 다른 자원도 확인한다.

## 출처와 읽을 곳

- [WG14 N1570 · C11 위원회 초안](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf) 6.2.4의 객체 수명과 6.7.9의 정적 저장 기간 객체 초기화 규칙이 예제에 쓰였다. 풀의 할당 및 반납 정책은 설계자가 정한다.
- [Zephyr Memory Slabs](https://docs.zephyrproject.org/latest/kernel/memory_management/slabs.html)는 고정 크기 블록과 빈 목록을 이용하는 RTOS 구현 사례다.
- [Cosmos+ 요청 풀 정의](https://freshliver.github.io/ocp-fw/struct__REQ__POOL.html)에서 배열에 실제로 무엇을 저장하는지 확인한다.

[펌웨어 공부 추천 대화](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63)에서 주제를 골랐다. 예제는 일반 PC에서 원리를 확인하는 독립된 C11 프로그램이다.
