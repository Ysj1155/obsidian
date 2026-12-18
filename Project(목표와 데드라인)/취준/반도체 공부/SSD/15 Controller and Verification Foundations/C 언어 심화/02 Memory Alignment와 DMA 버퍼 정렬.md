---
title: 02 Memory Alignment와 DMA 버퍼 정렬
aliases:
  - Memory Alignment
  - 메모리 정렬
tags:
  - ssd
  - firmware
  - c-language
  - alignment
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: standard-and-implementation
related_projects:
  - ftl-gc-whitebox-lab
---

# 02 Memory Alignment와 DMA 버퍼 정렬

[[01 Pointer와 요청 객체의 수명|이전 · Pointer]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#C 언어|C 심화 목차]]  ·  [[03 Padding과 구조체 레이아웃|다음 · Padding]]

> [!question] 버퍼를 4096바이트 확보하면 주소도 4096의 배수가 될까?

**정렬(alignment)은 객체의 시작 주소가 만족해야 하는 경계 조건**이다. 4 KiB 전송을 위해 4096바이트를 확보했다는 말은 길이를 설명한다. 첫 바이트의 위치는 별도로 정한다.

## 주소를 손으로 계산해 보기

보통의 바이트 주소 시스템에서 4바이트 정렬을 만족하는 주소는 4로 나누어떨어진다. 주소 `0x1000`에 4바이트 값이 시작하면 `0x1000~0x1003`에 들어간다. `0x1001`에서 시작하면 두 개의 4바이트 경계 구간에 걸친다. CPU에 따라 추가 접근이 필요하거나 예외가 날 수 있다.

| 시작 주소 | 4바이트 정렬 | 16바이트 정렬 | 판단 근거 |
|---|---|---|---|
| `0x1000` | 만족 | 만족 | 하위 네 비트가 모두 0 |
| `0x1004` | 만족 | 불만족 | 하위 두 비트만 0 |
| `0x1010` | 만족 | 만족 | 16의 배수 |

경계 A가 2의 거듭제곱일 때 주소의 하위 비트를 `addr & (A - 1)`로 검사한다. 결과가 0이면 정렬 조건을 만족한다. [[04 Bit Operation과 명령 필드]]

## 펌웨어에서 따로 확인할 세 조건

- **C 타입**. `_Alignof(uint32_t)`로 컴파일 대상이 요구하는 정렬을 확인한다. C11에서는 변환 결과가 대상 타입의 정렬을 어기는 객체 포인터 변환 자체가 UB일 수 있다. CPU가 비정렬 로드를 지원해도 C 규칙은 남는다.
- **하드웨어**. DMA 엔진이 요구하는 시작 주소, 길이 단위, 넘으면 안 되는 경계를 명세에서 확인한다. CPU 쪽 주소와 DMA 주소가 다를 수 있다.
- **캐시**. 비일관성 DMA 환경에서 CPU가 수정하는 다른 객체와 캐시 라인을 공유하면 한쪽을 위한 캐시 관리가 다른 쪽 데이터에 영향을 줄 수 있다. 정렬, 끝부분 격리, 동기화 절차를 함께 본다.

## 예제에서 시작점과 간격을 따로 보기

내부 요청마다 데이터 20바이트가 필요하고 시작 주소가 16의 배수여야 한다고 가정하자. 아래는 8비트 바이트와 16바이트 정렬을 지원하는 컴파일 환경용이다.

```c
#include <assert.h>
#include <stdint.h>
#include <stdio.h>
#include <string.h>

struct slot { _Alignas(16) unsigned char data[20]; };
_Static_assert(_Alignof(struct slot) >= 16, "slot alignment");
_Static_assert(sizeof(struct slot) % 16 == 0, "slot stride");

int main(void)
{
    struct slot slots[2] = {0};
    unsigned char raw[] = {0xff, 0x34, 0x12, 0, 0};
    uint32_t word;
    memcpy(&word, raw + 1, sizeof word);
    assert(memcmp(&word, raw + 1, sizeof word) == 0);
    printf("align=%zu stride=%zu payload=%zu\n",
           _Alignof(struct slot), sizeof slots[0], sizeof slots[0].data);
    return 0;
}
```

흔한 결과는 `align=16 stride=32 payload=20`이다. 배열에서 다음 원소로 이동하는 간격(stride)은 구조체 크기다. 20바이트 다음에 12바이트를 비우면 두 번째 칸도 16바이트 정렬을 만족한다. [[03 Padding과 구조체 레이아웃]]

`_Alignas(16) unsigned char buf[2][20]`처럼 배열 전체의 시작만 맞추면 두 번째 행은 첫 주소에서 20바이트 뒤다. 시작 주소가 `0x1000`이면 둘째 행은 `0x1014`다. 요청 0은 성공하고 요청 1은 실패한다면 **배열의 각 원소 주소**를 확인할 이유가 생긴다.

## 왜 memcpy를 썼을까?

`raw + 1`에는 4바이트가 있지만 `uint32_t` 객체가 그곳에 올바르게 배치됐다고 가정할 근거는 없다. 일반 메모리라면 바이트를 정렬된 지역 변수로 복사해서 읽을 수 있다. 복사는 바이트 순서를 변환하지 않는다. 예제는 바이트가 같은지만 검사한다. 리틀 엔디언 값을 숫자로 해석하는 일은 다음 노트에서 다룬다. 장치 레지스터에는 명세가 정한 접근 함수를 사용한다.

## 실제 SSD 코드와 확인 문제

[Cosmos+ NVMe I/O 처리 코드](https://freshliver.github.io/ocp-fw/nvme__io__cmd_8c_source.html)에서 PRP 하위 주소에 `0x3`과 `0xF`를 적용하는 검사를 찾아보자. 해당 코드 경로가 어떤 입력을 기대하는지 보여준다. 다른 컨트롤러에 적용할 때는 그 장치의 규격을 다시 확인한다.

1. 바로 위 두 마스크는 각각 어느 정렬을 검사할까?
2. DMA 시작 주소는 정렬됐지만 버퍼가 금지된 경계를 넘어가는 예를 만들어 보자.

> [!answer]- 해설
> 1. 결과가 0일 때 각각 4바이트와 16바이트 정렬을 만족한다.
> 2. 예를 들어 4 KiB 경계를 넘지 못하는 엔진이라면 `0x1FF0`에서 32바이트를 전송할 때 시작은 16바이트 정렬이지만 마지막 바이트가 `0x200F`다. 분할이 필요하다.

## 출처와 읽을 곳

- [WG14 N1570 · C11 위원회 초안](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf) 6.2.8, 6.3.2.3 문단 7, 6.5.3.4, 6.7.5에서 정렬 및 포인터 변환 규칙을 확인한다.
- [Linux 비정렬 접근 설명](https://docs.kernel.org/core-api/unaligned-memory-access.html)은 CPU별 차이와 안전한 접근 예를 제공한다.
- [Linux DMA 매핑 가이드](https://docs.kernel.org/core-api/dma-api-howto.html)의 DMA pool과 캐시 라인 주의사항을 함께 읽는다.

[펌웨어 공부 추천 대화](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63)에서 주제를 골랐다. 예제는 일반 PC에서 원리를 확인하는 독립된 C11 프로그램이다.
