---
title: 10 Read Disturb와 Program Interference
aliases:
  - Read Disturb와 Program Interference
  - 읽기 교란과 프로그램 간섭
tags:
  - ssd
  - firmware
  - nand
  - disturb
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 10 Read Disturb와 Program Interference

[[09 NAND Retention과 데이터 보존|이전 · Retention]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NAND Flash|NAND Flash 목차]]  ·  [[11 LDPC와 Hard Soft Decoding|다음 · LDPC]]

> [!question] 반복해서 읽지 않은 페이지가 왜 영향을 받을까?

## 내가 읽은 페이지와 영향을 받은 페이지가 다르다

한 스트링에서 워드라인 A를 반복 판독한다. B는 지금 읽으려는 대상이 아니지만 전류 경로를 만들어야 하므로 통과 전압에 노출된다. 이런 노출이 누적되면 B의 문턱전압 분포가 바뀌어 나중에 B를 읽을 때 오류가 늘 수 있다. 이것이 read disturb를 이해하는 출발점이다.

Program interference는 이웃 셀을 프로그램하면서 생긴 전하와 전기적 결합 등의 영향으로 기존 셀의 판정 여유가 바뀌는 현상이다. 프로그램 중 비선택 셀에 생기는 의도하지 않은 변화인 program disturb도 있다. 측정 결과를 보고 세 현상을 전부 읽기 교란으로 부르면 원인과 대응을 섞게 된다.

| 의심 현상 | 변화시킬 조건 | 비슷하게 맞출 조건 |
|---|---|---|
| Retention | 마지막 기록 이후 시간 | 물리 읽기 노출, 온도와 P/E |
| Read disturb | 이웃에 가한 실제 read 횟수 | 기록 나이, 위치, 프로그램 패턴 |
| Program interference | 이웃 프로그램 전후와 상태 조합 | 판독 횟수, 경과 시간, 마모 |

## 펌웨어가 셀 수 있는 것

호스트의 hot LBA 요청 100만 건과 NAND의 실제 읽기 100만 회는 다르다. 캐시 적중이면 NAND를 생략할 수 있고 반대로 한 번의 호스트 읽기가 여러 재시도를 부를 수 있다. [[04 Cache와 FTL 데이터 버퍼]]의 적중 위치와 함께 보자.

Cosmos+에서 계측 후보는 `IssueNandReq`의 `V2FReadPageTriggerAsync`다. 단순 호스트 명령 수보다 배열 읽기 발행에 가깝다. 그러나 발행 실패, 내부 재감지, 명령 모드와 물리 주소 재매핑까지 고려해야 셀 노출에 가까워진다. `READ_TRANSFER`까지 같은 방식으로 더하면 한 동작을 중복할 수 있다.

## 두 집단의 변화량을 비교하기

동일한 길이의 코드워드 표본을 각각 같은 수만큼 읽었다고 가정한다. 실험군에는 중간에 이웃 페이지 판독을 추가한다. 오류 수는 가상이다.

```c
#include <assert.h>
#include <stdio.h>
int main(void) {
    int control_before = 4, control_after = 7;
    int stress_before = 5, stress_after = 15;
    int extra = (stress_after - stress_before)
              - (control_after - control_before);
    assert(extra == 7);
    printf("additional_errors=%d\n", extra);
}
```

실험군은 10개, 대조군은 3개 늘어 차이는 7개다. 이 한 쌍으로 원인을 확정할 수는 없다. 여러 블록에서 반복하고 물리 위치와 보관 시간을 맞춘 뒤 반복 간 편차를 확인해야 한다.

대응 방법에는 블록별 읽기 노출을 추적해 위험한 데이터를 옮기는 정책이 있다. Vpass 조정도 연구되지만 너무 낮추면 통과 경로가 닫힐 수 있다. 외장 SSD의 호스트 파일 시험으로 내부 전압을 제어했다고 해석하지 않는다.

## 스스로 확인하기

1. 파일 A와 B가 논리적으로 인접하면 같은 스트링에 놓인 것인가?
2. 읽기만 했는데 NAND 내부 프로그램 횟수가 늘 수 있나?

> [!answer]- 해설
> 1. FTL의 물리 배치와 재배치 이력이 필요하다. 연속 LBA만으로 알 수 없다.
> 2. 교란이나 다른 신뢰성 문제를 완화하는 내부 재배치가 발생할 수 있다. 실제 증가 원인은 별도 로그로 확인한다.

## 출처와 읽을 곳

- [Cai 외 · MLC 읽기 교란 실험](https://arxiv.org/abs/1805.03283) MLC에서 read count, 마모, 통과 전압의 관계를 본다.
- [Cai 외 · NAND 오류 특성과 복구](https://arxiv.org/pdf/1706.08642) 셀 간 프로그램 간섭과 읽기 교란의 발생 원인을 비교한다.
- [Cosmos+ · request_schedule.c](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html) 1026~1043행에서 trigger와 transfer를 구분한다.

개념으로 돌아가기 · [[NAND Flash와 NOR Flash의 차이]] · [[SSD 기본 원리와 구조]]
