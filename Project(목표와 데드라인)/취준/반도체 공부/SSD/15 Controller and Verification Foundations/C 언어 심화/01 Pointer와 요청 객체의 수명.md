---
title: 01 Pointer와 요청 객체의 수명
aliases:
  - Pointer
  - 포인터
tags:
  - ssd
  - firmware
  - c-language
  - pointer
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: standard-and-implementation
related_projects:
  - ftl-gc-whitebox-lab
---

# 01 Pointer와 요청 객체의 수명

[[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#C 언어|C 심화 목차]]  ·  [[02 Memory Alignment와 DMA 버퍼 정렬|다음 · Memory Alignment]]

> [!question] 주소가 그대로인데 어떻게 다른 요청을 가리킬 수 있을까?

**포인터는 특정 타입의 객체나 함수를 가리킬 수 있는 값**이다. SSD가 호스트 쓰기 한 건을 처리하는 동안 여러 함수가 같은 요청의 상태를 갱신한다. 이때 포인터로 큰 구조체를 매번 복사하는 비용을 줄일 수 있다. 대신 그 주소의 객체를 **언제까지, 누가, 몇 개까지** 써도 되는지 정해야 한다.

## 선언부터 천천히 읽기

`struct request *p = &slots[1];`을 오른쪽부터 읽어 보자. 두 번째 칸을 선택하고, `&`로 그 주소를 얻어, 요청 한 건을 가리키는 포인터 p에 담는다.

| 표현 | 뜻 |
|---|---|
| `p` | 요청을 가리키는 포인터 값 |
| `*p` | 그 위치의 요청 객체. 읽거나 대입할 수 있다. |
| `p->cid` | `(*p).cid`와 같다. 괄호가 필요한 이유는 `.`이 단항 `*`보다 먼저 결합하기 때문이다. |
| `p + 1` | 같은 배열의 다음 요청 위치. 한 요청 크기만큼 이동한다. |
| `const struct request *p` | p를 통해 요청을 수정할 수 없다. 다른 코드가 그 객체를 바꿀 수는 있다. |
| `struct request * const p` | p가 가리키는 대상을 바꿀 수 없다. 대상 필드는 수정할 수 있다. |

`void *`는 객체 포인터를 범용으로 전달할 때 쓴다. 원래 타입과 수명을 아는 쪽에서 다시 올바른 타입으로 받아 접근한다. 표준 C에서 `void *`에 산술을 적용할 수 없다. 바이트 단위로 객체 표현을 보려면 `unsigned char *`를 쓴다.

## 같은 주소를 두 번 읽어 보기

두 칸짜리 요청 풀이 있다. CID는 호스트가 붙인 명령 번호, 세대 번호는 펌웨어가 슬롯을 다시 빌려줄 때 바꾸는 값이다.

```c
#include <assert.h>
#include <stddef.h>
#include <stdio.h>

struct request { unsigned cid, generation; };

static struct request *lookup(struct request *base, size_t n, size_t i)
{
    if (base == NULL || i >= n) return NULL;
    return &base[i];
}

int main(void)
{
    struct request slots[2] = {{9, 1}, {17, 4}};
    const size_t n = sizeof slots / sizeof slots[0];
    struct request *p = lookup(slots, n, 1);
    assert(p != NULL && lookup(slots, n, 2) == NULL);
    unsigned saved = p->generation;
    printf("before=%u ", p->cid);
    slots[1] = (struct request){23, 5};
    printf("after=%u stale=%d\n", p->cid, p->generation != saved);
    assert(p->cid == 23 && p->generation != saved);
    return 0;
}
```

결과는 `before=17 after=23 stale=1`이다. `p`는 계속 같은 배열 칸을 가리킨다. **17번 요청의 완료 처리**를 하려고 p를 보관했다면 23번에 성공 표시를 남길 뻔했다. 4세대라는 사실을 별도로 복사해 두었기 때문에 뒤늦게 온 완료를 구분할 수 있다.

`lookup`은 포인터 값을 복사해서 받는다. 호출자의 배열 크기 정보는 이때 전달되지 않으므로 n도 함께 넘긴다. 함수 안에서 `sizeof base`를 쓰면 포인터 자체의 크기가 나온다. n이 정말로 확보된 칸 수인지는 호출자가 책임진다.

## 세 가지 실패를 구분하기

1. **경계 초과**. `slots + 2`는 끝을 표시할 수 있지만 역참조할 수 없다. `slots + 3`은 이 배열에서 계산하는 것부터 허용 범위를 벗어난다. 그래서 인덱스를 검사한 뒤 포인터를 만든다.
2. **객체 수명 종료**. 함수 지역 변수의 주소를 콜백에 넘기고 함수가 반환하면, 나중에 그 주소로 객체를 읽는 동작은 정의되지 않는다. [[06 Undefined Behavior와 요청 범위 검사]]
3. **논리적인 소유권 종료**. 위 예제의 배열은 계속 살아 있다. 따라서 잘못된 요청을 건드려도 메모리 검사기가 조용할 수 있다. 슬롯과 세대를 함께 검증한다. [[08 Memory Pool과 요청 슬롯 관리]]

## SSD 소스에서 따라갈 곳

[Cosmos+ 요청 할당 코드](https://freshliver.github.io/ocp-fw/request__allocation_8c_source.html)에서 `InitReqPool`을 찾자. `reqPoolPtr`는 풀 구조체를 가리키고 `reqSlotTag`는 그 안의 배열 칸을 고른다. `reqPoolPtr->reqPool[reqSlotTag]`를 읽을 때 화살표와 대괄호가 맡은 역할을 구분해 보자. 위 세대 번호는 이 노트가 추가한 검증 예시다.

[[NVMe]] 명령의 PRP는 호스트 메모리 전송 위치를 기술한다. 컨트롤러 CPU가 자기 주소 공간에서 역참조하는 p와 용도가 다르다. [[LBA LPN PPN]]의 LBA는 저장할 논리 위치다. 세 값이 숫자로 인쇄돼도 서로 대입할 수 있다고 가정하면 안 된다.

## 확인 문제

1. 완료 시점에 `p->generation == slots[1].generation`만 검사하면 요청 재사용을 잡을 수 있을까?
2. `p = &slots[1]`일 때 `p[-1]`과 `p[1]` 중 읽어도 되는 것은 무엇인가?

> [!answer]- 해설
> 1. 두 표현이 같은 칸을 다시 읽는다. 제출할 때 세대를 독립적으로 기록해야 한다. 동시 실행이라면 확인과 사용 사이의 재할당도 막아야 한다.
> 2. `p[-1]`은 첫 칸이다. `p[1]`은 배열 끝 다음 위치의 값을 읽으므로 허용되지 않는다.

## 출처와 읽을 곳

- [WG14 N1570 · C11 위원회 초안](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf) 6.2.4에서 수명, 6.3.2.1에서 배열 변환, 6.5.2.1과 6.5.6에서 인덱싱과 포인터 산술을 확인할 수 있다.
- [Linux DMA 가이드](https://docs.kernel.org/core-api/dma-api-howto.html)는 CPU 가상 주소와 장치에서 보는 주소를 그림으로 설명한다.

[펌웨어 공부 추천 대화](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63)에서 주제를 골랐다. 예제는 일반 PC에서 원리를 확인하는 독립된 C11 프로그램이다.
