---
title: 12 가상 시간 Trace로 매핑 지연 디버깅
aliases:
  - Mapping Latency Debug Lab
  - 매핑 지연 원인 분석 실습
tags:
  - ssd
  - firmware
  - ftl
  - debugging
  - case-study
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 12 가상 시간 Trace로 매핑 지연 디버깅

[[11 Watchdog과 진행 정지 진단|이전 · Watchdog Timer]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#디버깅|디버깅 목차]]

> [!question] 425 us의 AA와 430 us의 BB 사이에는 어떤 증거가 빠져 있을까?

## 사건: 새 위치에는 BB, 논리 주소에는 AA

이 실습의 목표는 두 장의 화면만 보고 결함을 선언하지 않는 것이다. 먼저 [원본 JSON](file:///C:/Users/nei11/venv/venv/GC/results/parallel_nand_mvp/program_mapping_boundary.json)을 열어 `middle`과 `final`을 분리한다. `plan.expected_final_bytes`는 workload가 요구하는 **마지막 정답**이다. 중간 시점에 관찰한 데이터는 `middle.bytes`다. 두 필드를 섞는 순간 정상 실행을 실패로 분류하게 된다.

### 원본에서 직접 두 표 뽑기

Windows PowerShell에서 아래를 실행하면 저장된 JSON만 읽는다. 첫 표는 각 시점의 주소와 논리 내용, 둘째 표는 마지막 다섯 사건이다. 숫자 키 `'0'`은 LPN 0을 뜻한다.

```powershell
$file = 'C:\Users\nei11\venv\venv\GC\results\parallel_nand_mvp\program_mapping_boundary.json'
$p = Get-Content -LiteralPath $file -Raw -Encoding UTF8 | ConvertFrom-Json
$p.middle, $p.final | ForEach-Object {
    [pscustomobject]@{
        us = $_.clock_us
        done = $_.completed
        ppn = $_.mapping.'0' -join ','
        hex = $_.bytes.'0'
    }
} | Format-Table
$p.final.trace | Where-Object { $_.time_us -ge 425 } |
    Select-Object time_us, kind, request_id | Format-Table
```

먼저 첫 표만 보고 값이 바뀐 구간을 적는다. 그다음 둘째 표에서 그 구간에 들어 있는 사건을 찾는다. 같은 시각의 사건은 이름순으로 재정렬하지 않는다.

## 1. 증거를 시간 순서로 맞추기

첫 쓰기는 LPN 0에 AA를, 두 번째는 같은 주소에 BB를 쓴다. 각 값은 16바이트 반복이고 아래 단위는 모델의 가상 µs다.

| 시간 | 두 번째 쓰기의 상태 | 무엇이 사실인가 |
|---|---|---|
| 0~215 | 같은 주소의 앞 요청 대기 | 첫 요청이 215에 완료된다 |
| 215~225 | `data_in` | 전송 10 |
| 225~425 | `program_array` | 프로그램 200 |
| 425~430 | `mapping_pending` | 새 위치에 BB가 있지만 현재 주소는 옛 위치 |
| 430 | `map_commit → write_complete → request_complete` | 새 대응이 적용되고 완료됨 |

따라서 두 번째 요청의 도착부터 완료까지는 430이고, 시작부터 완료까지는 215다. 430을 NAND 프로그램 시간으로 보고하면 앞선 요청 대기와 전송, 매핑 반영까지 포함해 버린다. 마지막 세 사건의 시각이 같아도 trace 순서는 다르다. `middle.segments`에 끝 시각 430이 적혀 있다는 사실만으로 425에 이미 완료됐다고 볼 수도 없다.

## 2. 서로 다른 세 관찰 위치를 대조한다

| 증거 | 425 | 430 |
|---|---|---|
| `mapping["0"]` | [0, 0] | [0, 1] |
| `bytes["0"]` | AA × 16 | BB × 16 |
| 블록 0의 앞 두 칸 | VALID, PROGRAMMED_UNMAPPED | INVALID, VALID |
| 완료 수 | 1/2 | 2/2 |

`program_done`에서 `_page_data.program`이 실제 모델 바이트를 넣는다. 내부 페이지 상태에는 일시적으로 `INVALID`를 쓰고 `view`는 진행 중인 목적지 집합에 있으면 `PROGRAMMED_UNMAPPED`로 보여 준다. 그래서 화면에 나온 단어를 그대로 enum에서 찾으면 헷갈린다. `map_commit`에서 새 위치를 VALID로 바꾸고 양방향을 갱신한 뒤 `_invalidate(old)`를 호출한다.

## 3. 한 가지 관찰을 더해 가설을 가른다

- **BB를 쓰지 못했다**: `test_program_and_mapping_are_distinct_real_boundaries`는 중간에 목적지 주소를 직접 읽어 BB를 확인한다. 이 테스트는 읽기를 추가한 별도 실행이다.
- **매핑이 영원히 바뀌지 않는다**: `final.mapping`과 `final.bytes`가 모두 바뀌었다. 이 저장 사례에서는 기각한다.
- **진짜 결함을 넣어도 같은 화면인가**: `test_canonical_qc_detects_corrupt_programmed_bytes_and_freezes`는 대기 중인 목적지의 바이트를 제거한다. 다음 사건에서 무결성 오류로 멈추고 바이트 표시를 숨긴다. 정상 대기와 구별된다.

## 4. 공개 펌웨어로 되돌아가기

Cosmos+에서는 `AddrTransWrite`의 두 표 갱신과 하위 NAND 요청 완료 검사에 각각 관찰 지점을 둔다. 요청 태그와 주소를 연결하고 둘의 실제 순서를 수집한다. 이 모델처럼 반드시 프로그램 후 5 µs 뒤에 표가 바뀐다고 예측하지 않는다. 특히 이 사례의 `map_commit`은 RAM에서 현재 주소를 바꾼 사건이다. [[10 Payload Checkpoint와 재시작]]의 영속적인 COMMIT과 다르다.

## C11 실습: 원인을 분해하는 계산

```c
#include <assert.h>
#include <stdio.h>
struct times { unsigned arrival, start, data_done, program_done, done; };
int main(void) {
    const struct times t = {0, 215, 225, 425, 430};
    unsigned wait = t.start - t.arrival;
    unsigned data = t.data_done - t.start;
    unsigned nand = t.program_done - t.data_done;
    unsigned map = t.done - t.program_done;
    assert(wait + data + nand + map == t.done - t.arrival);
    printf("wait=%u transfer=%u program=%u mapping=%u\n", wait, data, nand, map);
}
```

`wait=215 transfer=10 program=200 mapping=5`다. 이 합은 한 요청 안에서 단계가 직렬인 조건에 대한 계산이다. 서로 다른 요청의 중첩 구간을 단순 합산해 장치 전체 경과 시간으로 보고하지 않는다.

> [!answer]- 이 사건을 검증 보고서 세 문장으로 쓰면?
> 425 µs에 두 번째 프로그램이 끝났지만 매핑 반영 전이라 조회값은 AA였다. 430 µs에 주소가 [0,1]로 바뀌고 BB가 확인되어 이 실행의 최종 값은 기대와 일치한다. 이 결과만으로 재부팅 후 영속성이나 실제 SSD의 지연을 입증하지는 못한다.

## 출처와 읽을 곳

- [Cosmos+ · address_translation.c](https://freshliver.github.io/ocp-fw/address__translation_8c_source.html) 주소 갱신 위치.
- [Cosmos+ · request_schedule.c](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html) 하위 요청 완료 처리.
- [White-box · results/parallel_nand_mvp/program_mapping_boundary.json](file:///C:/Users/nei11/venv/venv/GC/results/parallel_nand_mvp/program_mapping_boundary.json) 중간과 최종 상태 및 시각.
- [White-box · ssd_gc_lab/parallel_nand.py](file:///C:/Users/nei11/venv/venv/GC/ssd_gc_lab/parallel_nand.py) `step_event`와 `view`의 상태명 변환.
- [White-box · tests/test_parallel_nand.py](file:///C:/Users/nei11/venv/venv/GC/tests/test_parallel_nand.py) 중간 바이트 확인과 의도적 손상 사례.

[[10 Concepts/FTL|FTL 기본 개념]] · [[SSD FTL-GC White-box Validation Lab|White-box 프로젝트]]
