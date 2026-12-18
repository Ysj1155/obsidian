---
title: 04 Bit Operation과 명령 필드
aliases:
  - Bit Operation
  - 비트 연산
tags:
  - ssd
  - firmware
  - c-language
  - bitwise
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: standard-and-implementation
related_projects:
  - ftl-gc-whitebox-lab
---

# 04 Bit Operation과 명령 필드

[[03 Padding과 구조체 레이아웃|이전 · Padding]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#C 언어|C 심화 목차]]  ·  [[05 Volatile과 장치 레지스터|다음 · Volatile]]

> [!question] 명령 종류만 바꾸고 오류 표시와 요청 번호는 그대로 두려면?

**비트 연산은 한 정수의 일부 비트를 골라 읽거나 고친다.** SSD 펌웨어는 NVMe 명령의 필드를 추출하고 NAND 블록의 유효 페이지를 비트맵으로 기록한다. 두 작업 모두 먼저 0번 비트의 위치와 필드 폭을 정해야 한다.

## 16비트 내부 상태 단어를 설계해 보자

아래는 학습용 형식이다. 가장 오른쪽이 0번 비트다.

```text
비트        15          8   7    6       4   3       0
역할         요청 번호       오류    작업 종류     플래그
0x11A5      0001 0001       1      010         0101
```

작업 종류는 비트 6~4 세 개다. 세 자리 1의 값은 `(1u << 3) - 1u = 7`이다. 이것을 왼쪽으로 네 칸 밀어 마스크 `0x0070`을 만든다.

| 동작 | 계산 | 결과 |
|---|---|---|
| 필요한 비트만 남김 | `0x11A5 & 0x0070` | `0x0020` |
| 오른쪽 정렬 | `0x0020 >> 4` | 2 |
| 기존 종류만 지움 | `0x11A5 & 0xFF8F` | `0x1185` |
| 종류 5를 채움 | `0x1185 \| (5u << 4)` | `0x11D5` |

`&`는 양쪽이 1인 위치를 남기고, `|`는 어느 한쪽이 1이면 켠다. `^`는 다른 비트만 1로 만들어 특정 위치를 토글하며, `~`는 모든 비트를 뒤집는다. 조건식의 `&&`와 `||`는 참과 거짓을 계산한다.

## 한 번에 한 필드만 변경하기

```c
#include <assert.h>
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>

static bool set_kind(uint16_t *word, unsigned kind)
{
    const unsigned mask = 7u << 4;
    if (word == NULL || kind > 7u) return false;
    *word = (uint16_t)(((unsigned)*word & ~mask) | (kind << 4));
    return true;
}

int main(void)
{
    uint16_t word = 0x11A5u;
    unsigned old = word;
    bool ok = set_kind(&word, 5);
    assert(ok && word == 0x11D5u);
    assert(((old ^ word) & ~(7u << 4)) == 0u);
    ok = set_kind(&word, 8);
    assert(!ok && word == 0x11D5u);
    printf("kind=%u word=%04X\n", (word >> 4) & 7u, (unsigned)word);
    return 0;
}
```

결과는 `kind=5 word=11D5`다. XOR로 변경된 자리만 찾아 마스크 바깥이 모두 0인지 확인했다. 입력 8은 세 비트에 들어가지 않는다. 그대로 밀면 오류 표시까지 침범하므로 값을 바꾸기 전에 거부한다.

## 실제 소스에서 주의할 세 가지

1. **정수 승격**. 작은 정수 타입은 연산 전에 흔히 int로 올라간다. `~`로 반전한 뒤 원하는 폭을 정하고, 비트 이동 전에 충분히 넓은 부호 없는 타입을 준비한다. 32비트 unsigned라면 `1u << 32`는 UB다. [[06 Undefined Behavior와 요청 범위 검사]]
2. **비트 번호와 바이트 순서**. 리틀 엔디언 바이트 `A5 11`을 먼저 숫자 `0x11A5`로 해석해야 위 표의 마스크를 적용할 수 있다. [[03 Padding과 구조체 레이아웃]]
3. **레지스터의 쓰기 규칙**. RAM의 값을 읽고 수정해서 쓰는 위 코드를 W1C(1을 쓰면 지워지는 비트) 상태 레지스터에 그대로 쓰면 다른 경고까지 지울 수 있다. 모든 비트가 W1C인 경우 지우려는 비트에만 1을 쓴다. 혼합 필드는 장치 설명서를 따른다.

[Cosmos+ 요청 형식](https://freshliver.github.io/ocp-fw/request__format_8h_source.html)은 `reqType`에 4비트, `reqCode`에 8비트를 할당한다. C 비트 필드 선언에서 첫 필드가 최하위에 놓일지는 구현에 따라 다르다. 하드웨어와 공유하는 형식은 대상 ABI와 실제 바이트를 대조한다.

## 확인 문제

1. `0x11A5`에 기존 종류를 지우지 않고 `5u << 4`를 OR하면 어떤 종류가 나올까?
2. [[PVB Metadata Model]]처럼 한 페이지에 한 비트를 쓰고 한 바이트의 최하위 비트부터 채운다면 0부터 세는 페이지 19는 어디에 있는가?

> [!answer]- 해설
> 1. `010`과 `101`이 합쳐져 `111`, 즉 7이 된다. 값을 교체할 때는 처음에 기존 필드를 지운다.
> 2. `19 / 8 = 2`이므로 세 번째 바이트에 있고, `19 % 8 = 3`이므로 마스크는 `0x08`이다.

## 출처와 읽을 곳

- [WG14 N1570 · C11 위원회 초안](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf) 6.3.1.1의 정수 승격, 6.5.7의 시프트, 6.5.10~12의 비트 연산, 6.7.2.1의 비트 필드 배치를 참고한다.
- [Cosmos+ NVMe I/O 명령 처리](https://freshliver.github.io/ocp-fw/nvme__io__cmd_8c_source.html)에서 PRP 주소의 낮은 비트와 NLB 필드를 어떻게 검사하는지 읽는다.

[펌웨어 공부 추천 대화](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63)에서 주제를 골랐다. 예제는 일반 PC에서 원리를 확인하는 독립된 C11 프로그램이다.
