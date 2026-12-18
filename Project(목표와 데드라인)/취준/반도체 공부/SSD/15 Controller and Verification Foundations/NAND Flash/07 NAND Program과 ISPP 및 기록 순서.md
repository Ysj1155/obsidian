---
title: 07 NAND Program과 ISPP 및 기록 순서
aliases:
  - Program과 ISPP
  - 페이지 프로그램과 검증
tags:
  - ssd
  - firmware
  - nand
  - ispp
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 07 NAND Program과 ISPP 및 기록 순서

[[06 NAND Read와 감지 및 데이터 전송|이전 · NAND Read]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NAND Flash|NAND Flash 목차]]  ·  [[08 NAND Erase와 PE Cycle 및 블록 회수|다음 · Erase와 P/E Cycle]]

> [!question] 새 데이터를 쓸 때 왜 이전 페이지를 그대로 고치지 않을까?

## 데이터를 보낸 뒤에도 NAND가 바쁜 이유

호스트 Write로 받은 바이트가 SSD 버퍼에 도착했다. 컨트롤러가 목적지와 데이터를 NAND에 전달하면 칩 내부에서는 셀 집합을 목표 전압 상태에 가깝게 만드는 작업이 이어진다. 이 시간을 단순히 “버스에 바이트를 쓰는 시간”으로 보면 버스를 다 비웠는데도 왜 대상이 busy인지 설명할 수 없다.

### ISPP: 조금씩 올리고 검사하기

Incremental Step Pulse Programming은 프로그램 펄스와 검증을 반복한다. 목표 상태에 도달한 셀은 더 진행되지 않도록 억제하고, 미달한 셀을 계속 프로그램한다. 한 번에 큰 변화를 주면 목표 구간을 지나칠 위험이 있고, 더 잘게 조정하려면 반복이 늘 수 있다. 실제 칩의 펄스와 문턱전압 변화는 선형 관계가 아니다.

검증 전압은 기록이 목표에 도달했는지 확인하는 기준이다. 저장 데이터를 나중에 읽을 때 이웃 상태를 구별하는 판독 기준과 역할이 다르다. 이 내부 반복은 보통 NAND가 수행한다. SSD 코어가 ISPP 반복마다 새 NVMe Write를 받는 구조가 아니다.

## 펌웨어의 기록 순서

Cosmos+ `CheckRowAddrDep`의 WRITE 분기는 대상 `pageNo`와 `permittedProgPage`가 같으면 다음 허용 번호를 전진시킨다. `IssueNandReq`에서 실제 하드웨어에 넘기는 호출은 `V2FProgramPageAsync`다. 의존성 검사 통과, 프로그램 발행, NAND 상태 성공은 각각 다른 사건이다.

이미 쓴 페이지의 일부를 자유롭게 변경할 수 없는 이유도 여기에 있다. 기존 전압 상태를 원하는 새 조합으로 되돌리는 데에는 블록 소거가 필요할 수 있다. 일부 부품이 제한된 횟수와 순서의 부분 프로그램을 허용해도 일반적인 제자리 덮어쓰기를 허용하는 것은 아니다.

## 세 셀의 프로그램 억제 모형

목표 검사값을 2, 4, 3으로 잡는다. 매 단계 아직 도달하지 않은 셀만 한 단위씩 전진시킨다.

```c
#include <assert.h>
#include <stdio.h>
int main(void) {
    unsigned value[3] = {0}, target[3] = {2,4,3}, steps = 0;
    for (;;) {
        unsigned active = 0;
        for (unsigned i = 0; i < 3; ++i)
            if (value[i] < target[i]) {
                ++value[i];
                ++active;
            }
        if (!active) break;
        ++steps;
    }
    assert(steps == 4 && value[0] == 2 && value[2] == 3);
    printf("steps=%u states=%u,%u,%u\n", steps, value[0], value[1], value[2]);
}
```

`steps=4 states=2,4,3`이다. 첫 셀은 두 번째 단계 이후 멈춘다. 이 장난감 모형의 단계 수로 실제 tPROG나 수명을 추정할 수 없다.

## 4 KiB 덮어쓰기의 나머지 12 KiB

16 KiB 전체를 하나의 매핑으로 교체하고 나머지 12 KiB가 유효하다면 보존할 데이터가 필요하다. 버퍼에 있으면 합칠 수 있고 없으면 이전 데이터 읽기가 필요할 수 있다. 더 작은 단위로 매핑하거나 여러 요청을 모으면 경로가 달라진다. 모든 쓰기가 반드시 옛 페이지 전체를 먼저 읽는 것은 아니다.

## 스스로 확인하기

1. 새 페이지의 프로그램이 실패했을 때 옛 위치를 이미 폐기했다면?
2. 프로그램 성공만으로 전원 복구 후 새 값이 선택된다고 확정할 수 있나?

> [!answer]- 해설
> 1. 다른 유효 사본이 없으면 복구가 어려워진다. 실패 시 원본과 후보를 어떻게 관리하는지 확인한다.
> 2. 새 위치를 다시 찾을 매핑과 복구 기록의 커밋 조건도 필요하다. [[15 Flush와 FUA 및 쓰기 영속성]]과 연결한다.

## 출처와 읽을 곳

- [Cai 외 · NAND 오류 특성과 복구](https://arxiv.org/pdf/1706.08642) 3절에서 step-pulse, verify, inhibit를 구별한다.
- [Cosmos+ · request_transform.c](https://freshliver.github.io/ocp-fw/request__transform_8c_source.html) `CheckRowAddrDep` 494~500행을 읽는다.
- [Cosmos+ · request_schedule.c](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html) 1045~1049행에서 프로그램 인자를 본다.
- [ONFI · Open NAND Flash Interface 5.1](https://onfi.org/files/onfi_5_1_final_1%2C-d-%2C0%20%281%29.pdf) Page Program과 부품별 프로그램 제약을 대조한다.

개념으로 돌아가기 · [[NAND Flash와 NOR Flash의 차이]] · [[SSD 기본 원리와 구조]]
