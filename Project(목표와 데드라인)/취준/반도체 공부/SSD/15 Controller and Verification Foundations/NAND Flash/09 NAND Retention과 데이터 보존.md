---
title: 09 NAND Retention과 데이터 보존
aliases:
  - Retention
  - 데이터 보존과 리프레시
tags:
  - ssd
  - firmware
  - nand
  - retention
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 09 NAND Retention과 데이터 보존

[[08 NAND Erase와 PE Cycle 및 블록 회수|이전 · Erase와 P/E Cycle]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NAND Flash|NAND Flash 목차]]  ·  [[10 Read Disturb와 Program Interference|다음 · Read Disturb와 Program Interference]]

> [!question] 읽지 않고 둔 데이터에서도 왜 오류가 늘까?

## 전원을 끄는 순간부터만 시간을 세면 될까?

Retention은 프로그램한 상태를 시간이 지나도 올바르게 판독할 수 있는 성질이다. 전하가 이동하거나 빠져나가면 전압 분포가 변하고 같은 판독 기준으로 구분했을 때 오류가 늘 수 있다. 상태와 소자에 따라 이동의 방향과 폭은 다르다.

예를 들어 파일을 쓴 지 90일, 전원을 끈 지 10일이어도 마지막 물리 프로그램이 언제인지는 모른다. GC가 전원을 끄기 하루 전 새 위치에 옮겼다면 새 사본의 기록 경과 시간은 11일이다. 반대로 파일의 접근 시각이 최근이어도 캐시에서 읽었거나 원본을 다시 쓰지 않았다면 셀의 기록 나이는 그대로다.

## 논문 두 편의 조건을 분리해 읽기

Cai 등의 MLC 연구는 기록 후 경과 시간에 따라 최적의 판독 기준이 달라지는 현상을 다룬다. Luo 등의 3D NAND 연구에서는 초기 보존 손실과 층별 공정 차이가 관찰됐다. 여기서 얻을 수 있는 실무적 질문은 “모든 블록에 같은 기준과 검사 주기를 적용해도 될까?”다. 특정 세대의 보존 기간이나 수치를 다른 SSD의 보증값으로 옮길 근거는 없다.

| 함께 기록할 조건 | 필요한 이유 |
|---|---|
| 마지막 프로그램 시각과 재배치 이력 | 실제 사본이 보관된 시간을 구한다 |
| 블록 P/E 이력, 위치와 층 | 마모 및 위치에 따른 차이를 분리한다 |
| 보관 온도와 판독 온도 | 보관 중 변화와 읽는 시점의 영향을 구분한다 |
| 누적 물리 읽기 수 | 반복 측정이 만든 교란을 추적한다 |

## 검사와 재배치를 구별하기

SSD가 켜져 있을 때 펌웨어는 배경 읽기로 상태를 살피고, 복호화 가능한 데이터가 취약해졌다고 판단하면 새 위치에 기록할 수 있다. 검사만 하면 보관 시간이 초기화되지 않는다. 재배치는 여유 블록과 채널 시간을 소비하므로 너무 자주 하면 내부 쓰기와 지연이 늘어난다. 전원이 완전히 끊긴 동안에는 해당 펌웨어가 순회 검사를 계속할 수 없다.

다음은 날짜 기준만으로 후보를 고르는 가상 정책이다. 30일은 계산을 위한 값이며 실제 수명 기준이 아니다.

```c
#include <assert.h>
#include <stdio.h>
int main(void) {
    unsigned now = 90, last_program[] = {0,79,65}, selected = 0;
    for (unsigned i = 0; i < 3; ++i) {
        assert(last_program[i] <= now);
        unsigned age = now - last_program[i];
        if (age >= 30) selected |= 1u << i;
    }
    assert(selected == 1u);
    printf("check_mask=%#x\n", selected);
}
```

`check_mask=0x1`이다. 두 번째 블록의 나이는 11일이다. 초기 손실이 큰 부품이나 마모가 심한 블록은 30일 이전에도 검사 대상일 수 있다. Cosmos+ `CheckEccErrorInfo`의 최악 조각 오류 경고는 읽은 결과에 대한 신호다. 그 코드만으로 보존 시간 기반 순회 정책이 있다고 말할 수 없다.

## 스스로 확인하기

1. 같은 페이지를 매시간 읽어 본 실험에서 오류가 늘었다. 보존 열화만 남겼나?
2. 배경 재배치 뒤 오류가 줄었지만 WAF가 늘었다. 모순인가?

> [!answer]- 해설
> 1. 읽기 노출도 늘었다. 비슷한 사본을 여러 그룹으로 나눠 각 시점에 처음 읽는 대조군이 필요하다.
> 2. 재기록에 따른 상태 개선과 추가 프로그램 비용은 함께 나타날 수 있다.

## 출처와 읽을 곳

- [Cai 외 · MLC 보존 오류 실험](https://arxiv.org/abs/1805.02819) MLC의 retention age와 최적 판독 기준 변화를 읽는다.
- [Luo 외 · 3D NAND 초기 보존 손실과 층별 차이](https://arxiv.org/abs/1807.05140) 3D NAND의 초기 보존 손실과 층별 변동을 본다.
- [Cai 외 · NAND 오류 특성과 복구](https://arxiv.org/pdf/1706.08642) 보존 오류 완화와 refresh 비용을 비교한다.
- [Cosmos+ · request_schedule.c](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html) 1321~1340행에서 펌웨어가 받는 신호의 범위를 본다.

개념으로 돌아가기 · [[NAND Flash와 NOR Flash의 차이]] · [[SSD 기본 원리와 구조]]
