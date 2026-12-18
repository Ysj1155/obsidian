---
title: 10 Payload Checkpoint와 재시작
aliases:
  - Payload Checkpoint Recovery
  - 페이지 내용 복구
tags:
  - ssd
  - firmware
  - ftl
  - recovery
  - payload
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 10 Payload Checkpoint와 재시작

[[09 페이지 이동과 커밋 마커|이전 · Relocation Commit Marker]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#FTL과 복구|FTL과 복구 목차]]  ·  [[11 PBBT 두 사본과 Torn Write|다음 · PBBT Torn Write]]

> [!question] 같은 주소에 AA, BB, CC를 썼는데 재시작 후에는 왜 AA, AA, CC일까?

## 먼저 읽기 결과부터 예측하기

LPN 0에 AA를 썼다. 체크포인트를 저장하고 다시 시작하니 AA다. 이번에는 BB를 쓰고 새 이미지 파일까지 썼다. 그 순간 멈추면? 다음에는 CC를 쓰고 커밋 파일까지 교체한 뒤 정리 직전에 멈춘다. 이번에는? 세 번 모두 가장 최근에 쓴 파일을 고르면 두 번째에서 틀린다.

## White-box 원본: overwrite_restart 12단계

10블록 × 4페이지, 논리 페이지 16개, seed 17이다. 패턴 AA는 `0xAA`를 16바이트 반복한다. 표의 번호는 저장된 시나리오의 단계다.

| 단계 | 저장 시점 | 재시작 판정 | 읽기 |
|---|---|---|---|
| 1~4 | AA, 정상 저장, 세대 1 | `load_committed` | AA |
| 5~8 | BB, `after_image`, COMMIT은 여전히 1 | `rollback_uncommitted_prepare` | AA |
| 9~12 | CC, `after_commit`, COMMIT이 2 | `rollforward_committed_prepare` | CC |

BB의 세대 2는 **제안**에 그쳤다. 다시 시작한 기준은 1이라 CC도 2를 시도한다. 세 번째 쓰기가 세대 3이 아닌 이유다. 이 사례의 차단은 파일 저장 단계에 주입한 예외다. 실제 전원선 차단이나 NAND 부분 프로그램 실험이 아니다.

## 파일을 여는 순서가 곧 복구 규칙이다

`save`는 기존 상태를 검증하고 다음 세대 번호와 슬롯(세대 % 2), 내용의 SHA-256을 정한다. `prepare.json → image-{slot}.json → commit.json → prepare 정리` 순이다. 새 COMMIT이 기록됐는데 정리가 안 됐다면 PREPARE가 남아 있는 것은 정상적인 중단 상태일 수 있다.

`load`는 COMMIT이 지정한 슬롯에서 세대와 해시가 일치하고 schema 2 이미지가 복원 가능한지 확인한다. 같은 세대 PREPARE가 다른 해시를 주장하거나 최신 이미지가 손상되면 실패한다. 최초 저장 직전의 제한된 예외를 제외하고 COMMIT 유실을 빈 장치로 취급하지도 않는다. 해시는 내용 일치 검사이고 **어느 이미지가 확정됐는지**는 COMMIT이 알려준다.

## SSD 펌웨어와 비교

SCFTL의 체크포인트 처리와 공통인 질문은 "중단 뒤 유효한 변경의 끝을 무엇으로 찾는가"다. 실제 SSD의 NAND 쓰기 단위, 캐시 보호, 순서 보장과 이 Python 파일 교체는 다르다. BB가 사라진 사실만으로 Flush 위반을 판정하려면 근거가 부족하다. BB에 대해 어떤 성공 응답과 영속성 약속이 있었는지부터 확인한다.

## C11 실험: 같은 슬롯을 다시 쓰는 두 번의 시도

```c
#include <assert.h>
#include <stdio.h>
static unsigned read_committed(const unsigned slot[2], unsigned gen) {
    return slot[gen % 2u];
}
int main(void) {
    unsigned slot[] = {0, 0xAA}, gen = 1;
    unsigned a = read_committed(slot, gen);
    slot[0] = 0xBB;
    unsigned b = read_committed(slot, gen);
    slot[0] = 0xCC;
    ++gen;
    unsigned c = read_committed(slot, gen);
    assert(a == 0xAA && b == a && c == 0xCC);
    printf("%02X %02X %02X\n", a, b, c);
}
```

출력은 `AA AA CC`다. 선택 규칙만 남겼다. 실제 코드에는 세대 충돌, 해시, 단독 writer, 이미지 내부 일관성 검사도 있다.

> [!answer]- 정리되지 않은 PREPARE가 있으면 항상 rollback인가?
> 아니다. 같은 세대의 유효한 COMMIT과 슬롯, 해시가 맞으면 이미 채택된 변경이다.

## 출처와 읽을 곳

- [Chang 외 · SCFTL](https://www.usenix.org/conference/osdi20/presentation/chang) 장애 이후 데이터 계약을 정의하는 연구 사례.
- [Zheng 외 · 전원 장애 실험](https://www.usenix.org/conference/fast13/technical-sessions/presentation/zheng) 실제 장치 전원 장애 실험과 비교.
- [White-box · results/recovery_scenarios_mvp/overwrite_restart/scenario.json](file:///C:/Users/nei11/venv/venv/GC/results/recovery_scenarios_mvp/overwrite_restart/scenario.json) 4, 8, 12단계의 패턴과 직전 복구 동작.
- [White-box · ssd_gc_lab/payload_checkpoint.py](file:///C:/Users/nei11/venv/venv/GC/ssd_gc_lab/payload_checkpoint.py) `save`와 `load`를 역순으로 대조.
- [White-box · tests/test_payload_checkpoint.py](file:///C:/Users/nei11/venv/venv/GC/tests/test_payload_checkpoint.py) 초기 저장 예외와 손상된 최신 기록 거절.

[[10 Concepts/FTL|FTL 기본 개념]] · [[SSD FTL-GC White-box Validation Lab|White-box 프로젝트]]
