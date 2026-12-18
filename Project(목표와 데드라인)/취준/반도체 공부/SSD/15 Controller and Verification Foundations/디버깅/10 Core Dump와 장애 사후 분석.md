---
title: 10 Core Dump와 장애 사후 분석
aliases:
  - Core Dump Analysis
  - 크래시 덤프 판독
tags:
  - ssd
  - firmware
  - ftl
  - debugging
  - postmortem
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 10 Core Dump와 장애 사후 분석

[[09 Fault Injection과 음성 대조군|이전 · Fault Injection]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#디버깅|디버깅 목차]]  ·  [[11 Watchdog과 진행 정지 진단|다음 · Watchdog Timer]]

> [!question] 멈춘 현장만 남았을 때 어디까지 원인을 좁힐 수 있을까?

## 사고 다음 날 받은 파일로 어디까지 말할 수 있을까

실행 중에는 중단점을 걸고 한 단계씩 진행할 수 있다. 이미 종료된 뒤에는 남아 있는 레지스터, 스택, 메모리, 로그로만 가설을 세워야 한다. 코어 덤프는 특정 시점의 상태이지 사건 전체를 녹화한 영상이 아니다. 마지막 PC가 가리키는 함수는 오류를 **발견한 곳**일 수 있고 잘못된 값을 처음 만든 곳과는 다를 수 있다.

Linux에서 호환되는 ELF와 코어 파일이 있다면 `gdb ./firmware-sim ./core`로 열고 `info registers`, `bt full`, `frame 0`, `info locals`를 살핀다. 임베디드 장치는 자동으로 이 형식이 생긴다고 가정하지 않는다. 예를 들어 Zephyr는 덤프할 메모리 범위와 출력 수단을 따로 구성한다. 덤프에 없는 메모리는 값이 0인 것이 아니다. 사용자 데이터가 포함될 수 있으므로 필요한 범위만 수집하고 외부 공유 전에는 내용을 점검한다.

## White-box 사건 파일: 2번이 실패했다는 첫인상

`capacity_fail_closed.json`은 CPU 코어 덤프가 아니라 모델 상태를 직렬화한 JSON이다. 같은 사후 분석 순서를 적용해 보자.

| 원본 필드 | 관찰 | 당장 내릴 수 없는 결론 |
|---|---|---|
| `clock_us=430`, `cursor=11` | 이 지점에서 기록이 끝남 | 물리 SSD가 430 µs에 고장 |
| `finished=true`, `completed=2`, `total=3` | 엔진 정지, 미완료 1건 | 전체 성공 |
| `error.request_id=2` | 예외 처리부가 2를 기록 | 2번의 프로그램 실패 |
| `requests` | 1, 2 완료, 3 대기 | 3번까지 완료 |
| `bytes=null` | 오류 상태라 화면에서 숨김 | 사용자 바이트 전부 소실 |

## 코드에서 모순 풀기

`step_event`가 힙에서 꺼낸 사건은 2번의 `write_complete`다. `_complete`가 2번을 완료하고 LPN 잠금을 푼다. **같은 호출 안에서** `_pump`가 대기 중인 3번을 배치하려 한다. 세 쓰기는 모두 LPN 0이며 자원은 `lpn % resources`로 결정된다. 4블록, 4채널 × 1다이, 블록당 2페이지라 대상 자원에는 블록 0 하나뿐이다. 앞선 두 쓰기가 두 칸을 소비했다. 이전 위치가 INVALID라도 FREE는 아니다. 자동 GC도 꺼져 있어 `_destination`이 실패한다.

예외 처리부는 바깥쪽 `ticket`인 2를 저장한다. 즉 **오류를 만난 이벤트 문맥은 2, 공간을 배정받지 못한 대기 요청은 3**이다. 오류 메시지에 두 ID를 따로 남기면 더 빨리 구분할 수 있다. 이는 진단 개선 제안이며 프로젝트 코드를 바꾼 것은 아니다.

## 실제 펌웨어와 C11 실습

Cosmos+의 하위 요청 큐를 조사할 때도 완료 처리 중인 슬롯과 그 순간 새로 배정하려는 슬롯을 분리해 기록한다. 다음은 한 시점의 기록을 재구성한 예다.

```c
#include <assert.h>
#include <stdio.h>
struct diagnostic { unsigned event_id, dispatch_id, completed, total; int error; };
int main(void) {
    const struct diagnostic d = {2, 3, 2, 3, 1};
    int stopped = d.error || d.completed == d.total;
    int success = !d.error && d.completed == d.total;
    assert(stopped && !success);
    printf("event=%u dispatch=%u success=%d\n", d.event_id, d.dispatch_id, success);
}
```

`event=2 dispatch=3 success=0`이다. 예제는 두 문맥을 별도 필드로 기록하는 방법을 보여준다.

> [!answer]- 3번 배치 실패가 아니라 2번 program 실패라는 가설을 반박하는 근거는?
> trace에 2번의 map_commit, write_complete, request_complete가 있고 3번만 waiting이다. 코드상 다음 배치 시점에 대상 다이의 FREE 페이지가 없다는 예외가 발생한다.

## 출처와 읽을 곳

- [Zephyr · Core Dump](https://docs.zephyrproject.org/latest/services/debugging/coredump.html) 장치 덤프의 수집 범위와 분석 도구.
- [GDB · Files](https://sourceware.org/gdb/current/onlinedocs/gdb/Files.html) 실행 파일 및 core-file 해석.
- [Cosmos+ · request_schedule.c](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html) 하위 요청 상태와 큐 처리 지점.
- [White-box · results/parallel_nand_mvp/capacity_fail_closed.json](file:///C:/Users/nei11/venv/venv/GC/results/parallel_nand_mvp/capacity_fail_closed.json) 오류 ID, 요청 배열, trace, 마지막 블록 상태.
- [White-box · ssd_gc_lab/parallel_nand.py](file:///C:/Users/nei11/venv/venv/GC/ssd_gc_lab/parallel_nand.py) `_destination → _pump → step_event` 예외 전파와 `view`.
- [White-box · tests/test_parallel_nand.py](file:///C:/Users/nei11/venv/venv/GC/tests/test_parallel_nand.py) `test_capacity_fault_is_preserved_and_cannot_continue`.

[[10 Concepts/FTL|FTL 기본 개념]] · [[SSD FTL-GC White-box Validation Lab|White-box 프로젝트]]
