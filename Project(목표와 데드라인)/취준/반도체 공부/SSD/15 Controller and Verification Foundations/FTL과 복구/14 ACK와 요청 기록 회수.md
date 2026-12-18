---
title: 14 ACK와 요청 기록 회수
aliases:
  - Replay Ledger Reclamation
  - 확인 응답과 세션 전환
tags:
  - ssd
  - firmware
  - ftl
  - recovery
  - ack
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 14 ACK와 요청 기록 회수

[[13 요청 재시도와 중복 실행 방지|이전 · Request Deduplication]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#FTL과 복구|FTL과 복구 목차]]  ·  [[15 컨트롤러 소유권과 외부 펜싱|다음 · Controller Ownership]]

> [!question] 완료 기록을 지운 다음에도 옛 요청을 구별할 수 있을까?

## 잊기 전에 무엇을 남겨야 할까

완료된 요청마다 응답을 영원히 보관할 수는 없다. 그렇다고 오래된 순으로 지우면 사라진 ID가 새 요청처럼 보인다. 이 프로젝트는 상세 결과가 필요 없다고 확인한 범위는 더 작은 기록으로 대체한다. 여기서 ACK는 **요청 결과를 더 보관할 필요가 없다는 모델의 확인**이다. 장치가 보내는 성공 응답 자체와 방향도 목적도 다르다.

## White-box에서 2번만 늦게 확인했다면

`test_request_selective_ack.py`는 용량 8의 원장과 창 크기 4를 설정한다. 1~4의 쓰기 결과가 모두 있다. 확인이 1, 3, 4 순으로 먼저 도착한다.

| 시점 | 연속 확인 상한(floor) | 별도 확인 집합 | 상세 결과가 남은 ID |
|---|---:|---|---|
| 시작 | 0 | 없음 | 1, 2, 3, 4 |
| 1, 3, 4 확인 | 1 | 3, 4 | 2 |
| 2도 확인 | 4 | 없음 | 없음 |

첫 ACK 뒤 3을 재시도하면 `RequestAlreadyAcknowledged`로 거절한다. 반면 2는 기록이 남아 있어 결과를 재전달한다. 둘 다 호스트 쓰기 수와 장치 쓰기 수가 증가하지 않는다. 2의 ACK가 도착하면 연속 구간이 4까지 확장되고 별도 집합이 비워진다. 가장 큰 ACK 번호를 무조건 floor로 사용하면 2에 대한 약속을 너무 일찍 버린다.

## 펌웨어에서 참고할 경계

일반 NVMe CQ의 소비 위치 갱신은 완료 큐 공간을 재사용하기 위한 절차다. 이 모델의 재시도 원장 삭제 허가와 같지 않다. 비휘발성 재시도 계층을 설계한다면 "이미 확인했다"는 증거를 먼저 보호하고 그 뒤 상세 결과를 없애야 한다. 반대 순서에서 전원이 끊기면 중복 실행의 빈틈이 생긴다.

세션까지 교체할 때는 번호가 다시 1부터 시작할 수 있다. `test_request_session_rollover.py`에서 이전 세션을 먼저 fence하고 새 세션으로 넘어가는 이유다. 옛 세션의 1과 새 세션의 1을 같은 쓰기로 취급하지 않는다.

## C11 실험: 구멍이 메워지면 연속 범위 늘리기

```c
#include <assert.h>
#include <stdio.h>
int main(void) {
    unsigned floor = 0, mask = 0;
    const unsigned order[] = {1, 3, 4, 2};
    for (unsigned i = 0; i < 4; ++i) {
        mask |= 1u << (order[i] - 1);
        while (floor < 4 && (mask & (1u << floor))) {
            mask &= ~(1u << floor);
            ++floor;
        }
        if (i == 2) assert(floor == 1 && mask == 12);
        printf("%u:%u\n", floor, mask);
    }
    assert(floor == 4 && mask == 0);
}
```

끝 두 출력은 `1:12`와 `4:0`이다. 예제는 번호 1~4 고정이며 실제 창 이동, 세대 비교, 저장 중단 처리는 생략했다.

> [!answer]- 2가 끝내 오지 않으면 무조건 4까지 전진해도 될까?
> 아니다. 확인되지 않은 결과를 지우려면 이전 세션의 요청이 더 들어올 수 없도록 하는 별도 종료 계약이 필요하다.

## 출처와 읽을 곳

- [NVM Express · Base 2.3](https://nvmexpress.org/wp-content/uploads/NVM-Express-Base-Specification-Revision-2.3-2025.08.01-Ratified.pdf) CQ Head Doorbell과 큐 소비의 의미.
- [Lee 외 · RIFL](https://web.stanford.edu/~ouster/cgi-bin/papers/rifl.pdf) 완료 기록 회수의 시스템 설계 비교.
- [White-box · tests/test_request_checkpoint.py](file:///C:/Users/nei11/venv/venv/GC/tests/test_request_checkpoint.py) 연속 확인 범위의 복구.
- [White-box · tests/test_request_selective_ack.py](file:///C:/Users/nei11/venv/venv/GC/tests/test_request_selective_ack.py) 비순차 확인과 gap retry.
- [White-box · tests/test_request_session_rollover.py](file:///C:/Users/nei11/venv/venv/GC/tests/test_request_session_rollover.py) 이전 세션 차단과 중단 후 정리.

[[10 Concepts/FTL|FTL 기본 개념]] · [[SSD FTL-GC White-box Validation Lab|White-box 프로젝트]]
