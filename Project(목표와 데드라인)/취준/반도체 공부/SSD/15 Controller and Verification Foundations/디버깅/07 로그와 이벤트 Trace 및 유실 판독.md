---
title: 07 로그와 이벤트 Trace 및 유실 판독
aliases:
  - Event Tracing
  - 관찰 로그와 누락 검사
tags:
  - ssd
  - firmware
  - ftl
  - debugging
  - trace
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 07 로그와 이벤트 Trace 및 유실 판독

[[06 JTAG와 레지스터 및 메모리 관찰|이전 · JTAG Debugging]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#디버깅|디버깅 목차]]  ·  [[08 Assert와 FTL 불변식|다음 · FTL Assertions]]

> [!question] 로그에 완료가 없으면 정말 요청이 끝나지 않은 걸까?

## 로그 한 줄에는 세 종류의 순서가 있다

FTL에서 `page_alloc`과 `map_update`가 같은 시각에 찍혔다. 둘이 동시에 일어났을까? 타이머 해상도가 부족하거나 같은 모델 스텝을 공유할 수 있다. 반대로 다른 코어가 모아 출력하면 화면에 찍힌 순서가 발생 순서와 다를 수도 있다. 먼저 **기록 순서**, **요청 사이의 선후 관계**, **실제 또는 가상 시간**을 구분한다.

| White-box 필드 | 답하는 질문 | 답하지 못하는 질문 |
|---|---|---|
| `sequence` | 이 기록기에 어떤 순으로 전달됐나 | 몇 µs 걸렸나 |
| `request_ref` | 관찰 중인 어느 요청과 연결되나 | 재시작 후 중복 요청인가 |
| `model_step` | 어느 모델 단계인가 | 같은 단계 사건의 내부 순서 |
| `kind`와 `details` | 무엇이 어느 주소에 일어났나 | 기록하지 않은 경로의 존재 여부 |

## 네 프로젝트에서 완료 로그가 사라지는 두 이유

`ObservationJournal.record`는 먼저 순번을 증가시키고, 한도에 도달하면 유실 수를 올린다. 이 구현은 오래된 로그를 덮어쓰는 원형 큐가 아니다. **처음 부분만 보존**하므로 마지막으로 보이는 이벤트와 마지막으로 발생한 이벤트가 다를 수 있다.

`test_limits_are_explicit_and_do_not_stop_ssd_execution`에서 이벤트 2개, 스냅샷 1개만 허용한다. 입력은 `[0, 1, 0]`이다. 세 번 모두 쓰기를 처리했는데 저장된 이벤트는 둘뿐이고 스냅샷 세 개가 탈락한다. 반면 `test_failed_request_propagates_error_without_success_checkpoint`는 정책 함수가 예외를 던져 `request_error`가 끝에 남고 `request_end`가 없다. 이때 성공 경계의 스냅샷도 없다. 두 경우에 "마지막 성공 로그가 없다"는 증상만 같다.

## SSD 펌웨어에서는 무엇을 기록할까

Cosmos+의 시작 메시지에는 `xil_printf`가 쓰인다. 이를 매 요청마다 복사하면 출력 대기 때문에 재현하려던 지연이 달라질 수 있다. 자주 타는 경로에서는 고정 길이로 사건 번호, 명령과 자식 슬롯, LSA, 이전과 새 VSA, 상태를 기록하고 출력은 뒤로 미루는 방법을 고려한다. Zephyr의 deferred logging은 이 분리의 참고 사례다. 여러 코어를 합칠 때는 코어 ID와 시계 기준도 남긴다.

## C11 실습: 이벤트가 없는지 공간이 없는지

```c
#include <assert.h>
#include <stdio.h>
struct journal { unsigned seq, saved[2], used, dropped; };
static void record(struct journal *j) {
    ++j->seq;
    if (j->used == 2) { ++j->dropped; return; }
    j->saved[j->used++] = j->seq;
}
int main(void) {
    struct journal j = {0};
    for (int i = 0; i < 5; ++i) record(&j);
    assert(j.seq == j.used + j.dropped);
    printf("last saved=%u emitted=%u lost=%u\n",
           j.saved[j.used-1], j.seq, j.dropped);
}
```

`last saved=2 emitted=5 lost=3`이다. 이 예의 다섯 사건은 설명용이다. 프로젝트에서는 `complete`, `dropped_events`, `dropped_snapshots`를 먼저 확인하고 기록 범위 안에서만 순서를 해석한다.

> [!answer]- 남은 이벤트의 순번이 1, 2로 연속이면 완전한가?
> 뒤가 통째로 잘려도 앞부분은 연속이다. 최종 발행 순번과 탈락 카운터가 필요하다.

## 출처와 읽을 곳

- [Cosmos+ · nvme_main.c](https://freshliver.github.io/ocp-fw/nvme__main_8c_source.html) 초기화 메시지와 명령 처리 루프.
- [Zephyr · Logging](https://docs.zephyrproject.org/latest/services/logging/index.html) 지연 출력과 버퍼 비용.
- [White-box · ssd_gc_lab/observation.py](file:///C:/Users/nei11/venv/venv/GC/ssd_gc_lab/observation.py) `record`의 순번과 제한 처리.
- [White-box · tests/test_observation.py](file:///C:/Users/nei11/venv/venv/GC/tests/test_observation.py) 기록 제한, 예외, 다중 페이지 처리 비교.

[[10 Concepts/FTL|FTL 기본 개념]] · [[SSD FTL-GC White-box Validation Lab|White-box 프로젝트]]
