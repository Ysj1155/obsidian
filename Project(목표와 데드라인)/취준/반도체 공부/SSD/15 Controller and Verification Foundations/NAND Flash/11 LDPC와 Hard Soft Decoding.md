---
title: 11 LDPC와 Hard Soft Decoding
aliases:
  - LDPC
  - 희소 패리티 검사와 연판정
tags:
  - ssd
  - firmware
  - nand
  - ldpc
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 11 LDPC와 Hard Soft Decoding

[[10 Read Disturb와 Program Interference|이전 · Read Disturb와 Program Interference]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NAND Flash|NAND Flash 목차]]  ·  [[12 Read Retry와 NAND 지연 꼬리|다음 · Read Retry]]

> [!question] 같은 비트 판정인데 신뢰도가 왜 필요할까?

## 정답 후보뿐 아니라 확신의 크기도 보낸다

어떤 셀 두 개가 모두 판독 기준의 오른쪽에 있다. 첫 셀은 경계 바로 옆이고 둘째는 멀리 떨어져 있다. hard decision으로는 같은 비트지만 같은 신뢰도를 줄 필요는 없다. 인접한 기준으로 추가 판독하면 어느 구간에 들어 있는지 더 세밀하게 알 수 있다. 보정된 확률 모형은 그 구간을 디코더가 사용할 정보로 바꾼다.

[[ECC]]에서 다룬 Hamming 코드의 검사식을 더 큰 그래프로 생각하자. LDPC(Low-Density Parity-Check)는 검사 행렬 H에서 대부분이 0이고 각 검사가 일부 비트만 연결한다. 수신 후보 r에 대해 `H × rᵀ`를 2로 나눈 나머지 벡터가 syndrome이다. 1인 행은 불일치한 검사다. 실패한 검사 개수가 곧 틀린 비트 수인 것은 아니다.

## 비트 노드와 검사 노드 사이의 왕복

가상의 검사식을 세 개 둔다. A는 b0, b1, b3을, B는 b1, b2, b4를, C는 b0, b2, b5를 XOR한다. 각 결과가 0이어야 한다. 수신값이 `010000`이면 A와 B가 어긋나고 C는 맞는다. A와 B에 공통으로 등장하는 b1이 의심스럽다. 하지만 b3과 b4가 함께 틀린 경우도 같은 syndrome을 만든다.

실제 반복 디코더는 각 비트의 초기 신뢰도와 다른 검사에서 전달된 정보를 합쳐 추정을 갱신한다. LLR을 `ln(P(0|관측)/P(1|관측))`로 정의하면 양수는 0, 음수는 1 쪽이며 절댓값은 확신의 크기다. 구현마다 부호 규약을 확인한다. 한도 안에서 성공하지 못하면 더 자세한 판독이나 복구 정책을 검토한다.

## 같은 검사 결과를 만드는 두 오류

아래는 작은 패리티 행렬을 확인하는 예제다. LDPC 반복 복호기 전체를 구현하지 않는다.

```c
#include <assert.h>
#include <stdio.h>
static unsigned check(const unsigned b[6]) {
    unsigned a = b[0] ^ b[1] ^ b[3];
    unsigned d = b[1] ^ b[2] ^ b[4];
    unsigned c = b[0] ^ b[2] ^ b[5];
    return a | (d << 1) | (c << 2);
}
int main(void) {
    unsigned x[] = {0,1,0,0,0,0}, y[] = {0,0,0,1,1,0};
    assert(check(x) == 3 && check(y) == 3);
    for (unsigned i = 0; i < 6; ++i) x[i] ^= y[i];
    assert(check(x) == 0 && x[1] == 1);
    printf("combined_syndrome=%u\n", check(x));
}
```

`combined_syndrome=0`인데 모든 비트가 0인 원래 코드워드와 다르다. 검사식을 만족하는 다른 코드워드가 있기 때문이다. CRC와 주소·세대 검증을 별도로 고려하는 이유다.

## 실제 펌웨어에서 찾을 경계

Cosmos+ `CheckEccErrorInfo`에는 `V2FCrcValid`, 최악 조각의 오류 수, 경고 조건이 보인다. `V2FPageDecodeSuccess` 검사는 이 버전에서 주석이다. 이 함수는 오류 정보를 해석하는 사례이지 해당 보드가 위 LDPC 알고리즘을 사용한다는 증거가 아니다. 펌웨어 검증에서는 하드웨어의 성공 표시 의미, 조각별 분포, 반복 횟수와 소요 시간, 최종 반환 데이터까지 연결한다.

## 스스로 확인하기

1. LLR이 −0.1과 −7이면 어느 판정이 더 약한가?
2. syndrome이 0이면 올바른 LBA에서 읽었다는 뜻인가?

> [!answer]- 해설
> 1. 둘 다 1 쪽이지만 −0.1의 확신이 약하다.
> 2. 다른 주소의 정상 코드워드도 검사를 통과할 수 있다. 매핑과 데이터 식별 검사가 필요하다.

## 출처와 읽을 곳

- [Cai 외 · NAND 오류 특성과 복구](https://arxiv.org/pdf/1706.08642) 6.2절의 LDPC와 단계별 soft decoding을 본다.
- [Park 외 · Read-Retry 지연 최적화](https://arxiv.org/abs/2104.09611) 추가 판독 비용을 SSD 읽기 경로와 연결한다.
- [Cosmos+ · request_schedule.c](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html) `CheckEccErrorInfo`에서 실제 실행 조건과 주석을 구분한다.

개념으로 돌아가기 · [[NAND Flash와 NOR Flash의 차이]] · [[SSD 기본 원리와 구조]]
