---
title: 08 NAND Erase와 PE Cycle 및 블록 회수
aliases:
  - Erase와 P/E Cycle
  - 블록 소거와 마모
tags:
  - ssd
  - firmware
  - nand
  - erase
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 08 NAND Erase와 PE Cycle 및 블록 회수

[[07 NAND Program과 ISPP 및 기록 순서|이전 · Program과 ISPP]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NAND Flash|NAND Flash 목차]]  ·  [[09 NAND Retention과 데이터 보존|다음 · Retention]]

> [!question] 소거 횟수가 증가했다면 실제 소거도 성공했을까?

## 지울 수 있는 것과 지워도 되는 것

지울 수 있는 물리 단위는 블록이다. 지워도 되는 시점은 그 블록의 유효 데이터와 진행 중인 요청이 결정한다. 예를 들어 8페이지 블록에서 6페이지가 무효이고 2페이지가 최신이라면, 그 둘을 보존할 위치와 매핑 전환을 확보하지 않은 채 소거하면 최신 데이터까지 잃는다.

1. 희생 블록을 고르고 역방향 표로 각 후보의 논리 주소를 찾는다.
2. 정방향 매핑이 여전히 그 위치를 가리키는지 검증한다. 필요한 데이터를 다른 위치에 보존하고 복구 가능한 상태로 만든다.
3. 아직 이 블록을 읽어야 하는 요청과 기록 의존성이 해소되었는지 확인한다.
4. 소거를 발행하고 결과에 따라 정상 재사용 또는 불량 처리 경로로 간다.

위 순서는 검증해야 할 의존성이다. 펌웨어는 물리 동작이 끝나기 전에 다음 작업을 큐에 넣을 수 있다. 실제로 위험한 것은 필요한 의존성이 풀리기 전에 매체를 재사용하는 것이다.

## Cosmos+의 두 파일을 함께 읽기

`address_translation.c`의 `EraseBlock`은 `REQ_CODE_ERASE`를 준비하고 `SelectLowLevelReqQ`로 넘긴 뒤 `free`, `eraseCnt`, `currentPage`와 여유 목록을 갱신한다. 따라서 **소프트웨어의 eraseCnt가 증가한 순간을 물리적 성공 시각으로 쓰면 안 된다**.

`request_transform.c`의 `CheckRowAddrDep`는 소거 전 허용 프로그램 위치와 요청에 저장한 페이지 수가 맞는지, `blockedReadReqCnt`가 0인지 살핀다. 하드웨어 발행은 `request_schedule.c`의 `V2FEraseBlockAsync`다. 실패 처리까지 보고 카운터가 어느 사건을 세는지 결정한다.

## 회수량과 WAF를 같이 계산하기

가상 블록 한 개를 소거하면 8칸이 생긴다. 그전에 다른 블록의 2칸을 복사에 썼으므로 순증가량은 6칸이다. 그 6칸을 같은 크기의 호스트 쓰기 6건으로 채우고 메타데이터 비용은 제외한다.

```c
#include <assert.h>
#include <stdio.h>
int main(void) {
    unsigned pages = 8, moved = 2, net = pages - moved;
    unsigned host = net, programs = host + moved;
    assert(net == 6 && programs == 8);
    printf("free_gain=%u WAF=%.3f\n", net, (double)programs / host);
}
```

`free_gain=6 WAF=1.333`이다. 새로 소거한 블록의 빈칸 수와 전체 시스템에서 늘어난 빈칸 수를 구별한다. 이전에 소비한 공간을 이미 차감한 시점에서 중복해서 빼지 않도록 관측 구간을 정한다.

P/E cycle은 프로그램과 소거를 반복해 사용한 정도를 나타낸다. 페이지 8개를 한 번씩 채우고 블록을 한 번 소거한 것을 블록 소거 8회로 세지 않는다. [[SSD Wear Leveling]]에서 평균과 최대 마모를 비교하고 [[Write Amplification Factor]]에서 내부 기록량을 본다.

## 스스로 확인하기

1. 같은 모형에서 유효 페이지가 6개라면 순회수와 WAF는?
2. 소거 실패 시 목록에 free가 보인다면 어디를 추적할까?

> [!answer]- 해설
> 1. 2칸을 얻고 2건의 호스트 기록에 총 8번 프로그램하므로 WAF는 4다.
> 2. 실패한 물리 블록에 새 쓰기가 실제로 나가는지, 격리와 대체 매핑이 적용되는지, 재시작 뒤 상태가 유지되는지 확인한다.

## 출처와 읽을 곳

- [Cosmos+ · address_translation.c](https://freshliver.github.io/ocp-fw/address__translation_8c_source.html) `EraseBlock` 1122~1152행을 읽는다.
- [Cosmos+ · request_transform.c](https://freshliver.github.io/ocp-fw/request__transform_8c_source.html) 503~512행의 지연 조건을 본다.
- [Cosmos+ · request_schedule.c](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html) 1051~1055행의 발행과 1412행 이후 실패 분기를 비교한다.
- [Cosmos+ · garbage_collection.c](https://freshliver.github.io/ocp-fw/garbage__collection_8c_source.html) 81~86행의 유효성 검사와 이동 경로를 확인한다.

개념으로 돌아가기 · [[NAND Flash와 NOR Flash의 차이]] · [[SSD 기본 원리와 구조]]
