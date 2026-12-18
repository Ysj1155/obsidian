---
title: 03 Padding과 구조체 레이아웃
aliases:
  - Padding
  - 구조체 패딩
tags:
  - ssd
  - firmware
  - c-language
  - padding
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: standard-and-implementation
related_projects:
  - ftl-gc-whitebox-lab
---

# 03 Padding과 구조체 레이아웃

[[02 Memory Alignment와 DMA 버퍼 정렬|이전 · Memory Alignment]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#C 언어|C 심화 목차]]  ·  [[04 Bit Operation과 명령 필드|다음 · Bit Operation]]

> [!question] 필드 크기를 더하면 7바이트인데 왜 배열에서는 12바이트씩 이동할까?

**패딩(padding)은 컴파일러가 구조체 멤버 사이 또는 끝에 둘 수 있는 빈 바이트**다. [[02 Memory Alignment와 DMA 버퍼 정렬|정렬]]이 시작 위치의 조건이라면, 패딩은 그 조건을 만족시키면서 다음 필드나 다음 객체를 배치하는 데 쓰이는 공간이다.

## 펌웨어가 요청 4096개를 기억한다면

예시 요청에 명령 종류(opcode) 1바이트, 논리 페이지 번호(lpn) 4바이트, 명령 번호(cid) 2바이트가 있다. 각 타입의 정렬이 1, 4, 2이고 구조체 정렬이 4인 일반적인 ABI를 가정하자. ABI는 컴파일된 코드끼리 객체 배치나 호출 방식에 관해 따르는 약속이다.

```text
바이트 위치   00 01 02 03 04 05 06 07 08 09 10 11
원래 순서     OP  .  .  .  L  L  L  L  C  C  .  .
순서 변경      L  L  L  L  C  C OP  .
```

첫 줄의 1~3번은 lpn을 4번에 맞추는 **내부 패딩**이다. 10~11번은 두 번째 구조체도 4의 배수에서 시작하도록 두는 **꼬리 패딩**이다. 점은 사용하지 않는 위치를 뜻하고, 그 안의 값이 0이라고 가정할 수 없다.

원래 순서는 4096 × 12 = 48 KiB, 변경 후에는 4096 × 8 = 32 KiB다. 이 예에서 차이는 **16 KiB**다. 실제 SRAM 절약량은 해당 타깃에서 빌드한 결과로 계산한다.

## 직접 측정하고 기록 형식 분리하기

```c
#include <assert.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>

struct req { uint8_t op; uint32_t lpn; uint16_t cid; };
struct compact { uint32_t lpn; uint16_t cid; uint8_t op; };

int main(void)
{
    struct req r = {1, 0x12345678u, 17};
    printf("lpn=%zu cid=%zu size=%zu compact=%zu\n",
           offsetof(struct req, lpn), offsetof(struct req, cid),
           sizeof r, sizeof(struct compact));
    uint8_t record[7] = {r.op};
    for (unsigned i = 0; i < 4; ++i)
        record[1 + i] = (uint8_t)(r.lpn >> (8u * i));
    record[5] = (uint8_t)r.cid;
    record[6] = (uint8_t)(r.cid >> 8);
    assert(record[1] == 0x78 && record[4] == 0x12);
    for (size_t i = 0; i < sizeof record; ++i)
        printf("%02X ", (unsigned)record[i]);
    puts("");
    return 0;
}
```

첫 줄은 현재 ABI에서 측정한 배치다. 두 번째 줄은 직접 정한 **리틀 엔디언 기록 형식**으로 `01 78 56 34 12 11 00`이 나온다. 최하위 바이트를 먼저 기록하므로 호스트 CPU의 바이트 순서가 달라도 같은 결과를 의도한다. 7바이트는 수업용 메타데이터 형식이다.

## 실제 SSD에서 생기는 두 가지 버그

**체크포인트 검증 실패**. 멤버 값이 같아도 패딩의 바이트가 다를 수 있다. 구조체 전체를 `memcmp`하거나 원시 바이트로 CRC를 만들면 논리적으로 같은 내용이 다르게 보일 수 있다. 파일 형식에 맞게 필드와 예약 영역 값을 명시하고 그 결과에 CRC를 계산한다. [[FTL Metadata Recovery and Bad Block Handling]]

**하드웨어가 다른 필드를 읽음**. 하드웨어가 4번 위치에서 주소를 읽는데 C 구조체가 8번에 놓으면 다른 값을 소비한다. 외부 인터페이스의 필드 순서는 규격에 맞추고, `_Static_assert(offsetof(struct req, lpn) == 4, "layout");`처럼 필요한 오프셋을 빌드 시 검사한다. 크기만 같아도 필드 배치는 다를 수 있다.

`packed` 확장은 빈 공간을 줄일 때 쓸 수 있다. 그 대가로 멤버가 비정렬 위치에 놓일 수 있다. 그 주소를 일반 정수 포인터로 넘길 때 특히 주의한다. 바이트 순서도 별도로 처리해야 한다.

## 소스 읽기와 확인 문제

[Cosmos+의 SSD_REQ_FORMAT](https://freshliver.github.io/ocp-fw/request__format_8h_source.html)에서 요청 필드와 비트 필드를 찾아보자. 앞의 표는 일반 멤버만 사용했다. 비트 필드의 저장 단위와 배치 방향까지 이 표로 예측할 수는 없다.

1. `op, cid, lpn` 순서라면 위 ABI에서 각 오프셋과 전체 크기는 얼마일까?
2. 내부 요청 구조체를 줄인 뒤 기존 저널을 여전히 읽을 수 있으려면 무엇을 보존해야 할까?

> [!answer]- 해설
> 1. 0, 2, 4이고 전체 8바이트다. op 뒤 한 바이트가 빈다.
> 2. 저널 버전별 필드 위치, 크기, 바이트 순서, CRC 범위를 보존한다. 예전 형식에서 새 내부 구조체로 해석하는 코드를 두고 과거 기록 샘플로 복구를 점검한다.

## 출처와 읽을 곳

- [WG14 N1570 · C11 위원회 초안](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf) 6.2.6.1 문단 6의 패딩 값, 6.7.2.1의 구조체 배치, 7.19의 offsetof, 7.24.4.1의 memcmp를 참고한다.
- [GCC 경고 옵션](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html)에서 `-Wpadded`와 `-Waddress-of-packed-member`를 찾아보자.
- [SPDK FTL](https://spdk.io/doc/ftl.html)의 메타데이터 보존과 복구 절에서 실제로 유지할 정보의 예를 볼 수 있다.

[펌웨어 공부 추천 대화](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63)에서 주제를 골랐다. 예제는 일반 PC에서 원리를 확인하는 독립된 C11 프로그램이다.
