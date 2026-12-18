---
title: 11 Watchdog과 진행 정지 진단
aliases:
  - Watchdog Timer
  - 타임아웃과 진행성
tags:
  - ssd
  - firmware
  - ftl
  - debugging
  - watchdog
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 11 Watchdog과 진행 정지 진단

[[10 Core Dump와 장애 사후 분석|이전 · Core Dump Analysis]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#디버깅|디버깅 목차]]  ·  [[12 가상 시간 Trace로 매핑 지연 디버깅|다음 · Mapping Latency Debug Lab]]

> [!question] 루프가 계속 실행되는데 장치는 왜 응답하지 않을까?

## 실행 중이라는 증거와 진행 중이라는 증거

SSD가 명령을 하나 받았고 완료 응답이 없다. CPU는 매초 수백만 번 같은 루프를 돌고 있다. 루프마다 watchdog을 갱신하면 장치는 영원히 살아 있는 것으로 보일 수 있다. 반대로 완료 수가 변하지 않을 때마다 리셋하면 일이 없는 유휴 장치까지 재시작한다. 감시할 대상은 **해야 할 일이 있는 경로가 허용된 시간 내에 진행하는가**다.

| 상황 | 먼저 볼 증거 | 판정 |
|---|---|---|
| 미처리 작업 없음 | 큐와 진행 중 수 | 유휴일 수 있음 |
| 하나의 긴 NAND 작업 | 단계, 시작 시각, 허용 지연 | 해당 단계의 시간 예산과 비교 |
| 다른 큐만 계속 완료 | 가장 오래된 요청의 마지막 변화 | 특정 요청의 기아 가능성 |
| 즉시 오류로 종료 | 에러 코드, 남은 자원 | 진행 정지와 다른 실패 |

## Cosmos+의 대기 루프를 읽어 보자

`SyncAllLowLevelReqDone`의 while 조건은 NVMe DMA 큐가 비어 있지 않거나, `notCompletedNandReqCnt` 또는 `blockedReqCnt`가 남았는지 본다. 내부에서 `CheckDoneNvmeDmaReq`와 `SchedulingNandReq`를 호출한다. 반복 횟수보다 어느 조건이 계속 참인지 기록하는 편이 낫다. 예컨대 DMA 큐는 비고 NAND 미완료 수도 0인데 blocked만 남는다면 어떤 선행 작업이 그 요청을 깨워야 했는지부터 추적한다.

이 함수가 watchdog을 구현했다는 뜻은 아니다. 감시를 설계한다면 요청별 단계 전환과 마지막 진행 시각을 모으고 별도 감시자가 검사하게 할 수 있다. Zephyr의 task watchdog과 선택적인 하드웨어 fallback은 비교할 수 있는 구현이다. 호스트 명령 타임아웃, 내부 요청 기한, 하드웨어 리셋 기한은 서로 다른 사건이다.

## White-box에서 분류하는 두 정지 조건

`step_event`는 처리 후 남은 이벤트가 없는데 작업이 끝나지도 않은 경우 scheduler deadlock으로 보고한다. 이산 사건 모델에서는 다음 상태를 만들 사건 자체가 없다는 강한 증거다. 실제 보드에서는 외부 인터럽트가 올 수 있으므로 같은 결론을 즉시 내리지 않는다.

반면 [[10 Core Dump와 장애 사후 분석|용량 오류 사례]]는 다음 동작을 시도하다 명시적인 예외가 발생했다. `finished`가 참이라고 성공도 아니고 watchdog이 동작했다는 뜻도 아니다. 이 모델에 실제 하드웨어 watchdog이 있다는 주장과 구분한다.

## C11 실습: 다른 요청의 진전에 속지 않기

```c
#include <assert.h>
#include <stdio.h>
struct job { unsigned last_progress, budget; int pending; };
static int overdue(struct job j, unsigned now) {
    return j.pending && now - j.last_progress >= j.budget;
}
int main(void) {
    struct job a = {99, 20, 1}, b = {80, 20, 1}, idle = {0, 20, 0};
    assert(!overdue(a, 100) && overdue(b, 100) && !overdue(idle, 100));
    printf("A=%d B=%d idle=%d\n", overdue(a,100), overdue(b,100), overdue(idle,100));
}
```

`A=0 B=1 idle=0`이다. 이 예에서는 경계값 20부터 경보이며 숫자는 가상의 tick이다. 시계가 단조롭게 진행하고 관측 간격이 카운터 한 바퀴보다 짧다고 가정한다. 실제 기한은 erase, read-retry, 복구 단계의 허용 지연을 고려해 정한다.

> [!answer]- 리셋 뒤 정상이라면 원인까지 해결된 걸까?
> 아니다. 리셋 전 큐 상태, 마지막 진행 사건, 정지 사유와 재시작 뒤 복구 결과가 있어야 같은 장애가 반복되는지 검증할 수 있다.

## 출처와 읽을 곳

- [Cosmos+ · request_schedule.c](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html) 135~140행의 대기 조건과 진행 함수.
- [Zephyr · Task Watchdog](https://docs.zephyrproject.org/latest/services/task_wdt/index.html) 채널별 task watchdog과 하드웨어 fallback.
- [Zephyr · Watchdog API](https://docs.zephyrproject.org/latest/doxygen/html/group__watchdog__interface.html) 장치 watchdog의 feed와 설정.
- [White-box · ssd_gc_lab/parallel_nand.py](file:///C:/Users/nei11/venv/venv/GC/ssd_gc_lab/parallel_nand.py) `step_event`의 힙 고갈 검사와 `finished`의 의미.
- [White-box · results/parallel_nand_mvp/capacity_fail_closed.json](file:///C:/Users/nei11/venv/venv/GC/results/parallel_nand_mvp/capacity_fail_closed.json) 명시적 용량 실패 사례.

[[10 Concepts/FTL|FTL 기본 개념]] · [[SSD FTL-GC White-box Validation Lab|White-box 프로젝트]]
