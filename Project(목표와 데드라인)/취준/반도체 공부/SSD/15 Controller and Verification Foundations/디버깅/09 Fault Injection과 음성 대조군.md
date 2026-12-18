---
title: 09 Fault Injection과 음성 대조군
aliases:
  - Fault Injection
  - 결함 주입과 검출 검증
tags:
  - ssd
  - firmware
  - ftl
  - debugging
  - fault-injection
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 09 Fault Injection과 음성 대조군

[[08 Assert와 FTL 불변식|이전 · FTL Assertions]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#디버깅|디버깅 목차]]  ·  [[10 Core Dump와 장애 사후 분석|다음 · Core Dump Analysis]]

> [!question] 결함을 11개 넣었는데 결과가 모두 PASS인 이유는 무엇일까?

## 결함을 고치기 전에 검사기가 보는지 확인한다

의심되는 오류가 "새 위치를 확정하기 전에 옛 위치를 폐기한다"라고 하자. 보통의 성공 테스트에서는 두 단계가 모두 끝난 뒤 결과만 확인한다. 중간 순서가 잘못돼도 끝까지 성공하면 차이가 사라질 수 있다. 결함 주입은 이 차이가 남는 상태를 의도적으로 만드는 방법이다.

음성 대조군은 결함이 없는 상태다. 여기에서 경보가 울리면 오탐이다. 양성 사례는 어떤 결함을 넣었는지 아는 상태다. 이때 아무 오류나 잡혔다고 만족하지 말고 예상한 종류가 검출됐는지 본다.

## 저장된 Metadata Ordering Fault Probe 읽기

| 사례 | 예상 신호 | 해석 |
|---|---|---|
| overwrite 또는 GC의 정상 전후 4건 | 없음 | 정상 상태를 거절하지 않음 |
| `overwrite_forward_switched_without_reverse` | `dangling_mapping`, `valid_without_reverse` 등 | 새 주소만 공개한 부분 변경 |
| `gc_partial_victim_migration_at_erase_boundary` | `incomplete_metadata_transaction` | 아직 지우지 말아야 함 |
| `gc_victim_erased_before_all_remaps` | `mapped_nonvalid` 등 | 이미 원본을 잃었을 가능성 |

원본의 15건은 정상 4건, overwrite 이상 5건, GC 이상 6건이다. 모두 PASS라는 말은 정상 상태에 불필요한 경보를 내지 않았고 주입한 11건에서 기대한 신호를 검출했다는 뜻이다. 한 결함에서 여러 카운터가 함께 올라가므로 카운터 총합이 독립 결함 수는 아니다. `roll_forward_required`는 필요한 조치의 분류이지 복구 코드가 실행됐다는 증거가 아니다.

## 펌웨어 경로에 적용할 실험 설계

공개 Cosmos+에서 가상 슬라이스 할당과 두 표 대입의 위치를 찾는다. 이 위치를 검토 대상으로 삼되 해당 코드에 위 결함이 존재한다고 추론하지 않는다. 네 프로젝트의 할당 실패 테스트는 `_allocate_page_in_block`이 실패하도록 대체하고 옛 매핑이 살아 있는지 본다. 실제 보드의 무작위 전원 차단과 달리 어떤 호출에서 문제가 생겼는지 알고 재현할 수 있다.

## C11 실습: 검사기 자체를 채점한다

```c
#include <assert.h>
#include <stdio.h>
static int detected(int forward, int reverse_owner, int valid) {
    return forward != -1 && (!valid || reverse_owner != 7);
}
int main(void) {
    const int rows[][4] = {
        {12, 7, 1, 0}, {31, 7, 1, 0},
        {31,-1, 1, 1}, {12, 7, 0, 1}
    };
    int correct = 0;
    for (int i = 0; i < 4; ++i)
        correct += detected(rows[i][0], rows[i][1], rows[i][2]) == rows[i][3];
    printf("detector=%d/4\n", correct);
    assert(correct == 4);
}
```

각 행은 현재 위치, 그 위치의 역방향 소유자, VALID 여부, 기대 경보다. `detector=4/4`다. 마지막 두 행이 모두 이상이지만 원인은 다르다. 다음 단계는 반환값을 오류 종류별로 나눠 반대로 분류한 경우도 잡는 것이다.

> [!answer]- detector가 항상 오류를 반환하면 주입 결함을 모두 잡을 수 있지 않나?
> 결함만 놓고 보면 그렇다. 정상 대조군도 함께 실패하므로 신뢰할 수 없다. 추가로 실제 복구 후 읽기 검사는 별도 테스트에서 확인해야 한다.

## 출처와 읽을 곳

- [Linux · Fault injection](https://docs.kernel.org/fault-injection/fault-injection.html) 실패 대상과 주입 조건을 고르는 일반 기법.
- [Cosmos+ · address_translation.c](https://freshliver.github.io/ocp-fw/address__translation_8c_source.html) 주소 변경 경계를 찾는 비교 소스.
- [White-box · results/metadata_ordering_fault_probe/metadata_ordering_fault_probe.md](file:///C:/Users/nei11/venv/venv/GC/results/metadata_ordering_fault_probe/metadata_ordering_fault_probe.md) 정상 4건과 결함 11건의 저장 결과.
- [White-box · tools/metadata_ordering_fault_probe.py](file:///C:/Users/nei11/venv/venv/GC/tools/metadata_ordering_fault_probe.py) 중간 상태를 만드는 하네스.
- [White-box · tests/test_metadata_ordering_faults.py](file:///C:/Users/nei11/venv/venv/GC/tests/test_metadata_ordering_faults.py) 대조군과 실패 시 보존 검사.
- [White-box · tests/test_controller_recovery_atomicity.py](file:///C:/Users/nei11/venv/venv/GC/tests/test_controller_recovery_atomicity.py) 복구가 실행되는 별도 테스트.

[[10 Concepts/FTL|FTL 기본 개념]] · [[SSD FTL-GC White-box Validation Lab|White-box 프로젝트]]
