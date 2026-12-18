---
title: 06 Undefined Behavior와 요청 범위 검사
aliases:
  - Undefined Behavior
  - 정의되지 않은 동작
tags:
  - ssd
  - firmware
  - c-language
  - undefined-behavior
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: standard-and-implementation
related_projects:
  - ftl-gc-whitebox-lab
---

# 06 Undefined Behavior와 요청 범위 검사

[[05 Volatile과 장치 레지스터|이전 · Volatile]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#C 언어|C 심화 목차]]  ·  [[07 Function Pointer와 완료 콜백|다음 · Function Pointer]]

> [!question] 디버그 빌드에서는 통과하던 코드가 최적화 뒤에만 실패한다면?

**Undefined Behavior(UB, 정의되지 않은 동작)**는 해당 실행에 대해 C 표준이 어떤 결과도 요구하지 않는 경우다. 즉시 죽을 수도 있고, 정상처럼 보일 수도 있다. 컴파일러는 정의된 실행에서는 UB가 없다고 가정해 코드를 최적화할 수 있다. 최적화에 따라 증상이 달라지는 현상은 조사 단서다. 타이밍 문제도 비슷하게 보일 수 있다.

## 서로 다른 네 가지 경우

| 분류 | 예시 | 점검할 것 |
|---|---|---|
| 정의된 동작 | 32비트 unsigned 연산에서 최댓값에 1을 더하면 0으로 돌아간다. | 의도한 계산인가? |
| 구현 정의 | C11에서 음수인 signed 정수의 오른쪽 시프트 결과 | 컴파일러가 어떻게 정의했는가? |
| 미지정 | 서로 영향을 주지 않는 함수 인자들의 평가 순서 | 허용된 순서 중 어느 것으로도 동작하는가? |
| UB | 표현 범위를 넘는 signed 덧셈, 배열 밖 읽기, 0으로 정수 나눗셈 | 연산하기 전에 잘못된 입력을 배제했는가? |

`int end = start + length;`에서 signed 오버플로가 발생한 다음 `end < start`로 탐지하려 하면 이미 늦었다. unsigned로 바꿔도 위험은 남는다. 이번엔 계산 결과가 규칙대로 작아지면서 경계 검사를 통과할 수 있다.

## SSD 예제 1. 너무 긴 DMA 요청

내부 버퍼 길이가 4096바이트일 때 `offset + length <= capacity`만 검사한다고 하자. 64비트 size_t 환경에서 `offset = SIZE_MAX - 3`이고 `length = 8`이면 합이 4로 돌아온다. 덧셈은 정의된 unsigned 연산이지만 잘못된 포인터를 만들거나 범위를 넘어 복사하면 UB로 이어진다.

## SSD 예제 2. 끝 LBA를 넘는 NVMe 쓰기

[[NVMe]]에서 NLB는 블록 수에서 1을 뺀 필드다. `nlb = 0xffff`는 65,536블록을 뜻한다. 블록 수를 다시 16비트 unsigned 변수에 넣으면 0이 된다. 계산과 저장에 충분한 폭을 선택한다.

```c
#include <assert.h>
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>

static bool fits(size_t cap, size_t off, size_t len)
{
    return off <= cap && len <= cap - off;
}

static bool valid_write(uint64_t ns_blocks, uint64_t slba, uint16_t nlb)
{
    uint64_t count = (uint64_t)nlb + 1u;
    return slba < ns_blocks && count <= ns_blocks - slba;
}

int main(void)
{
    assert(fits(4096, 4092, 4));
    assert(!fits(4096, 4092, 5));
    assert(!fits(4096, SIZE_MAX - 3, 8));
    assert(fits(4096, 4096, 0));
    assert(valid_write(208, 200, 7));
    assert(!valid_write(208, 200, 8));
    assert(valid_write(65536, 0, UINT16_MAX));
    assert(!valid_write(65535, 0, UINT16_MAX));
    puts("8 boundary checks passed");
    return 0;
}
```

`&&`는 왼쪽이 거짓이면 오른쪽을 평가하지 않는다. 따라서 뺄셈은 시작점이 유효할 때만 일어난다. `fits`는 길이 0인 빈 구간을 허용한다. 그 위치를 역참조해도 된다는 뜻은 아니다. 실제 명령에는 최대 전송 길이, 주소 형식, 정렬, 권한 검사도 필요하다. 블록 수를 바이트로 바꿀 때는 블록 크기가 0보다 큰지 확인하고 `count <= SIZE_MAX / block_size`를 먼저 검사한다.

## 코드 리뷰에서 찾을 다섯 줄

| 위험한 형태 | 이유와 대안 |
|---|---|
| `slots[tag]`를 읽은 뒤 tag 확인 | 접근 전에 칸 수와 비교한다. [[01 Pointer와 요청 객체의 수명]] |
| `*(uint32_t *)(raw + 1)` | 정렬과 타입 규칙이 모두 문제될 수 있다. 길이 확인 후 memcpy와 바이트 순서 변환을 쓴다. |
| `1u << bit` | bit가 음수이거나 승격된 왼쪽 피연산자 폭 이상이면 UB다. |
| 콜백 타입을 캐스트로 맞춘 뒤 호출 | 실제 함수 타입과 호환되지 않으면 호출 시 UB다. [[07 Function Pointer와 완료 콜백]] |
| C 스레드가 같은 일반 정수를 동기화 없이 읽고 씀 | 한쪽 이상이 쓰는 충돌하는 비원자 접근에 필요한 순서 관계가 없다면 데이터 경쟁으로 UB가 된다. |

## 검증과 확인 문제

PC 모델은 경고 옵션과 최적화 수준을 바꿔 보고, 가능한 환경에서 `-fsanitize=undefined,address`를 켜서 경계를 시험한다. 검사기는 실행한 경로와 지원하는 오류만 잡는다. `assert`는 테스트용이며 `NDEBUG`에서 빠질 수 있으므로 외부 요청 거부는 실제 분기에서 처리한다.

1. 길이 208블록인 namespace에서 시작 LBA가 200이면 가능한 최대 NLB는?
2. 16비트 unsigned에 65,536을 저장하고 0을 얻었다. 이 변환은 UB인가?

> [!answer]- 해설
> 1. 200~207까지 8블록이므로 NLB는 7이다.
> 2. unsigned 변환 규칙에 따른 결과다. 요청 길이가 0이 되는 논리 오류와 이후 발생할 수 있는 메모리 오류를 나눠서 본다.

## 출처와 읽을 곳

- [WG14 N1570 · C11 위원회 초안](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf) 3.4, 6.2.5, 6.3.1.3, 6.5, 6.5.13과 부속서 J.2를 참고한다. 부속서의 목록은 본문 규칙을 찾는 색인으로 활용한다.
- [Clang UBSan](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html)은 기본 검사와 별도 옵션을 구분한다.
- [Cosmos+ NVMe 처리 코드](https://freshliver.github.io/ocp-fw/nvme__io__cmd_8c_source.html)의 시작 LBA와 NLB 추출부가 예제의 출발점이다. 위 범위 검사는 독립적인 학습용 설계다.

[펌웨어 공부 추천 대화](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63)에서 주제를 골랐다. 예제는 일반 PC에서 원리를 확인하는 독립된 C11 프로그램이다.
