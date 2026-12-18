---
title: 11 PBBT 두 사본과 Torn Write
aliases:
  - PBBT Torn Write
  - 손상된 블록 표 복구
tags:
  - ssd
  - firmware
  - ftl
  - recovery
  - pbbt
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 11 PBBT 두 사본과 Torn Write

[[10 Payload Checkpoint와 재시작|이전 · Payload Checkpoint Recovery]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#FTL과 복구|FTL과 복구 목차]]  ·  [[12 유효 페이지 손실과 미러 복구|다음 · Mirror Recovery]]

> [!question] 이전 표로 돌아가면 이미 퇴역한 블록까지 다시 쓰지 않을까?

## 이전 표는 단서이지 쓰기 허가가 아니다

PBBT는 이 프로젝트에서 재시작을 넘어 유지하는 불량 블록 표다. 블록 6이 고장 나 대체 블록으로 바뀌었다고 하자. 세대 8에는 6이 정상이고 세대 9에는 퇴역이다. 9를 기록하다 멈추거나 9의 내용이 손상되면 8을 읽을 수 있을지도 모른다. 하지만 그 사실만으로 6이 다시 건강해지지는 않는다.

## 펌웨어가 분리해서 검사할 것

Torn write는 의도한 갱신이 통째로 남지 않은 상황을 말한다. 읽을 수 있는 헤더가 있어도 본문까지 완전하다는 보장은 없다. 그래서 사본을 선택할 때 형식과 무결성, 커밋 여부를 확인하고 **검사를 통과한 사본 사이에서** 최신 세대를 찾는다. 그 다음 별도의 매체 증거로 누락된 퇴역 정보를 보충할 수 있는지 본다.

Cosmos+에서는 부팅 시 bad block table을 읽거나 구성하고 대체 주소를 설정하는 경로를 찾을 수 있다. Linux raw NAND의 mirrored BBT도 버전 관리의 비교 사례다. 어느 쪽도 아래 Python의 두 슬롯 규칙과 동일하다고 가정하지 않는다. [[13 Bad Block과 BBT 및 대체 블록]]에서 매체 표식과 관리 표의 차이를 먼저 봐도 좋다.

## White-box: 두 종류의 실패를 따로 읽기

| 조건 | `test_pbbt_two_copy.py`에서 확인할 결정 |
|---|---|
| 새 사본을 쓰던 중 미확정 | 앞선 유효 커밋 유지 |
| 슬롯 커밋 뒤 중단 | 새 세대 선택 |
| 최신 사본 손상, 이전 사본 유효 | 이전 유효 사본 선택 가능 |
| 두 사본 모두 손상 | 정상 복구 거절 |
| 이전 사본 선택 후 매체 스캔 | 누락된 상태를 반영한 대체 세대 확정 |

마지막 행은 사본 선택 함수가 혼자 보장하는 일이 아니다. 컨트롤러 복원 단계까지 살펴봐야 한다. 10편과 비교하자. 사용자 데이터 BB가 손상됐을 때 매체에서 "블록이 나쁘다"는 사실만 보고 BB를 재구성할 수는 없다. 그래서 payload 경로의 fallback 금지와 모순되지 않는다.

## C11 실험: 오래된 표의 위험한 허용을 줄이기

```c
#include <assert.h>
#include <stdio.h>
int main(void) {
    const unsigned old_bad = 1u << 2;
    const unsigned scan_bad = 1u << 6;
    unsigned quarantine = old_bad | scan_bad;
    assert(!(old_bad & (1u << 6)));
    assert(quarantine & (1u << 6));
    printf("exclude=0x%02X\n", quarantine);
}
```

`exclude=0x44`. 보수적으로 두 위치 모두 제외하는 예다. 실제 대체 관계의 충돌이나 이미 사용 중인 spare의 소유권까지 OR로 해결할 수는 없다.

> [!answer]- 두 사본이 서로 일치하면 충분할까?
> 같은 오래된 시점의 두 사본일 수 있다. 최신 퇴역 증거와 대체 위치의 중복 사용 여부도 봐야 한다.

## 출처와 읽을 곳

- [Cosmos+ · address_translation.c](https://freshliver.github.io/ocp-fw/address__translation_8c_source.html) bad block table과 remapping 경로.
- [Linux · Raw NAND MTD](https://docs.kernel.org/driver-api/mtdnand.html) raw NAND에서 mirrored bad block table과 version 관리.
- [White-box · ssd_gc_lab/pbbt_redundancy.py](file:///C:/Users/nei11/venv/venv/GC/ssd_gc_lab/pbbt_redundancy.py) 유효한 커밋 사본 선택.
- [White-box · tests/test_pbbt_two_copy.py](file:///C:/Users/nei11/venv/venv/GC/tests/test_pbbt_two_copy.py) 손상 조합과 매체 스캔 뒤 replacement generation.

[[10 Concepts/FTL|FTL 기본 개념]] · [[SSD FTL-GC White-box Validation Lab|White-box 프로젝트]]
