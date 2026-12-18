---
title: 05 Call Stack과 비동기 요청 추적
aliases:
  - Call Stack
  - 호출 스택과 요청 계보
tags:
  - ssd
  - firmware
  - ftl
  - debugging
  - stack
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 05 Call Stack과 비동기 요청 추적

[[04 Watchpoint와 매핑 변경 추적|이전 · Data Watchpoint]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#디버깅|디버깅 목차]]  ·  [[06 JTAG와 레지스터 및 메모리 관찰|다음 · JTAG Debugging]]

> [!question] NAND 완료 처리의 호출 스택에는 왜 최초 쓰기 함수가 없을까?

## 스택이 알려주는 것은 현재까지 남아 있는 호출이다

C 함수가 다른 함수를 부르면 돌아갈 위치와 실행에 필요한 일부 값이 보존된다. 디버거는 이 정보를 바탕으로 프레임을 복원한다. `bt`에서 #0은 현재 실행 중인 함수, #1은 그 호출자다. `frame 1`은 조사 대상을 바꿀 뿐 프로그램을 과거로 되돌리지 않는다. 최적화, 인라인, 손상된 스택 때문에 기대한 프레임이 다 보이지 않을 수도 있다.

완료 처리 중 `bt`를 봤는데 쓰기를 제출한 함수가 없다. 꼭 스택이 깨진 것은 아니다. 제출 함수가 요청을 큐에 넣고 이미 반환했다면 나중에 완료를 처리하는 경로는 **다른 호출 사슬**이다.

## C11 실습: 반환된 함수 대신 남는 것

```c
#include <assert.h>
#include <stdio.h>
struct req { int parent, slot, lpn; };
static struct req queue[2];
static void submit(int parent) {
    queue[0] = (struct req){parent, 3, 7};
    queue[1] = (struct req){parent, 4, 8};
}
static void complete(const struct req *r) {
    printf("parent=%d slot=%d lpn=%d\n", r->parent, r->slot, r->lpn);
}
static void poll(void) {
    complete(&queue[1]);
    complete(&queue[0]);
}
int main(void) {
    submit(50);
    poll();
    assert(queue[0].parent == queue[1].parent);
}
```

`-O0 -g` 빌드에서 `break complete`, `run`, `bt`, `print *r`, `up`, `info locals`, `down` 순으로 본다. 예상 호출 관계는 `complete ← poll ← main`이다. `submit`은 이미 반환했다. 먼저 끝나는 슬롯은 4지만 둘 모두 부모 50에 속한다. 예제는 큐의 논리만 재현하며 실제 인터럽트를 사용하지 않는다.

## 공개 펌웨어에서 부모 요청 찾기

Cosmos+의 `nvme_main.c`에서 `get_nvme_cmd`가 얻는 큐와 명령 슬롯을 확인한다. `request_transform.c`에서는 분할한 하위 요청을 `reqSlotTag`로 찾아 `nvmeCmdSlotTag`와 `logicalSliceAddr`를 채운다. 하위 요청 번호와 상위 명령 슬롯을 구분해야 한 명령에서 생긴 여러 작업을 연결할 수 있다. 슬롯은 재사용되므로 분석 범위를 같은 부팅과 요청 수명으로 제한하고 순번도 함께 기록한다.

## White-box에서 호출 스택을 대신할 연결 키

`test_cross_source_overwrite_order_and_multi_page_request_identity`는 두 페이지 쓰기, 같은 범위 덮어쓰기, 읽기를 차례로 보낸다. `request_ref=2`라고만 필터링하면 LPN 0과 1의 이벤트가 섞인다. 그 안에서 `details.lpn`을 다시 고르면 각 페이지의 할당 → 매핑 갱신 → 옛 위치 무효화가 보인다. 수동 GC에는 `request_ref=None`일 수도 있다. 식별자가 없다는 이유만으로 사건을 누락 처리하지 않는다.

> [!answer]- 슬롯 4가 먼저 끝나면 부모 요청도 끝났나?
> 두 조각 모두 필요하다면 아니다. 남은 조각 수와 오류, 데이터 전송 완료, 상위 응답 조건을 따로 조사한다.

## 출처와 읽을 곳

- [GDB · Backtrace](https://sourceware.org/gdb/current/onlinedocs/gdb/Backtrace.html) 프레임 번호와 인자 해석.
- [Cosmos+ · nvme_main.c](https://freshliver.github.io/ocp-fw/nvme__main_8c_source.html) 명령 슬롯과 큐 식별자.
- [Cosmos+ · request_transform.c](https://freshliver.github.io/ocp-fw/request__transform_8c_source.html) 153~157행 주변의 상위 태그와 조각 정보.
- [White-box · tests/test_observation.py](file:///C:/Users/nei11/venv/venv/GC/tests/test_observation.py) 다중 페이지와 수동 GC 비교.

[[10 Concepts/FTL|FTL 기본 개념]] · [[SSD FTL-GC White-box Validation Lab|White-box 프로젝트]]
