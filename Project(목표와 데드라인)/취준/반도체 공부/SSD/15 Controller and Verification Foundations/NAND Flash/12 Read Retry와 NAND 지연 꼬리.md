---
title: 12 Read Retry와 NAND 지연 꼬리
aliases:
  - Read Retry
  - 재감지와 읽기 지연
tags:
  - ssd
  - firmware
  - nand
  - read-retry
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 12 Read Retry와 NAND 지연 꼬리

[[11 LDPC와 Hard Soft Decoding|이전 · LDPC]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NAND Flash|NAND Flash 목차]]  ·  [[13 Bad Block과 BBT 및 대체 블록|다음 · Bad Block과 BBT]]

> [!question] 재시도가 일부 요청에만 생기면 p99는 어떻게 될까?

## 같은 주소를 다시 읽어 다른 결과를 얻는 방법

오래된 페이지의 전압 분포가 이동했다. 처음의 기준에서 잘못 판독한 비트가 많아 복호화하지 못했다면, 부품이 지원하는 다른 기준 조합으로 다시 감지해 오류 수를 줄일 수 있다. 이때 한 번 더 읽었다는 사실과 어떤 전압을 선택했는지는 별도 정보다.

| 행동 | 바뀌는 것 | 필요한 관측 |
|---|---|---|
| 같은 데이터로 복호 반복 | 디코더 내부 추정 | 반복 수와 성공 여부 |
| 추가 기준으로 재감지 | 배열에서 얻은 관측값 | retry 단계, 설정, read trigger |
| 다른 사본으로 복구 | 데이터 출처 | 중복 보호와 검증 결과 |
| 호스트 재시도 | 새 명령 제출 | 큐 세대, CID와 OS 로그 |

## Cosmos+에서 실패한 읽기를 다시 보내는 경로

`request_schedule.c`의 `ExecuteNandReq`를 연다. READ 성공 뒤 상태가 READ_TRANSFER로 바뀐다. 요청이 실패했고 READ 또는 READ_TRANSFER이며 해당 채널과 way에 남은 횟수가 있으면 `retryLimit`을 줄인다. 전송 단계였다면 다시 READ로 되돌린다. 실패 예산이 소진된 뒤의 처리도 같이 본다.

이 코드는 **제한된 재발행**을 보여 준다. 같은 분기만으로는 매번 Vref를 바꿨는지 입증할 수 없다. Park 등의 연구는 3D NAND에서 read-retry 지연을 줄이기 위해 읽기를 겹치고 단계별 감지 시간을 조절하는 방법을 평가했다. 논문의 최적화를 이 공개 펌웨어의 동작으로 혼동하지 않는다.

## 평균과 p99가 놓치는 여섯 건

이미 오름차순인 1000개 표본이 있다. 994개는 80 µs, 마지막 6개는 400 µs다. 재시도가 이 6건의 지연을 만들었다고 가정한다. nearest-rank 방식에서는 1부터 세어 `ceil(p × N)`번째 값을 찾는다.

```c
#include <assert.h>
#include <stdio.h>
static unsigned sample(unsigned rank) {
    return rank <= 994 ? 80u : 400u;
}
int main(void) {
    unsigned sum = 0;
    for (unsigned i = 1; i <= 1000; ++i) sum += sample(i);
    assert(sample(990) == 80 && sample(999) == 400);
    printf("mean=%.2f p99=%u p99.9=%u\n",
           sum / 1000.0, sample(990), sample(999));
}
```

`mean=81.92 p99=80 p99.9=400`이다. 모든 요청이 80 µs였던 경우와 비교하면 p99는 같다. 실제 fio 백분위는 히스토그램 구간을 사용하므로 이 순위 계산과 표시 방식이 다를 수 있다. 1000건에서 999번째 하나에 민감한 통계를 안정적인 제품 수치로 해석하지 않는다.

## SSD Mini Lab으로 돌아가기

rand_write QD32의 높은 p99를 이 예제 하나로 설명해서는 안 된다. 이 노트가 모델링한 것은 읽기다. 쓰기 경로에 이전 데이터 읽기나 GC 복사가 겹쳤다는 가설을 세우려면 내부 read, 재시도와 채널 대기 기록이 해당 시간과 맞아야 한다. 먼저 [[p99 latency]]와 [[NVMe SMART Telemetry]]에서 각 지표가 관찰하는 범위를 확인한다.

## 스스로 확인하기

1. 느린 요청이 10개라면 위 방식의 p99는? 11개라면?
2. 최종 데이터 검증이 성공했다. 내부에서 재시도가 없었다고 해도 될까?

> [!answer]- 해설
> 1. 10개면 990번째까지 빠르므로 80 µs다. 11개면 990번째부터 느려 400 µs다.
> 2. 성공한 재시도는 정상 데이터를 반환할 수 있다. 내부 횟수와 단계 기록이 필요하다.

## 출처와 읽을 곳

- [Cosmos+ · request_schedule.c](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html) 1400~1421행의 단계 변화와 남은 재시도 수를 확인한다.
- [Park 외 · Read-Retry 지연 최적화](https://arxiv.org/abs/2104.09611) 실제 NAND 재시도의 비용과 최적화 가정을 읽는다.
- [Cai 외 · NAND 오류 특성과 복구](https://arxiv.org/pdf/1706.08642) 기준 전압 선택, 추가 감지 및 복호화의 관계를 본다.

개념으로 돌아가기 · [[NAND Flash와 NOR Flash의 차이]] · [[SSD 기본 원리와 구조]]
