---
title: 04 TRIM과 무효화 이후의 복구
aliases:
  - Deallocation Recovery
  - 해제된 주소의 복구
tags:
  - ssd
  - firmware
  - ftl
  - recovery
  - trim
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 04 TRIM과 무효화 이후의 복구

[[03 DFTL과 주소 변환 캐시|이전 · Translation Cache]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#FTL과 복구|FTL과 복구 목차]]  ·  [[05 OP와 GC 예비 공간|다음 · GC Reserve]]

> [!question] TRIM 후 재시작했을 때 옛 바이트가 남아 있어도 정답일 수 있을까?

## 주소를 지우는 일과 셀을 지우는 일

LPN 0과 1이 같은 블록에 있다. 0의 데이터가 더 이상 필요 없다고 알려도 1까지 버릴 수는 없다. FTL은 먼저 0을 가리키는 연결을 끊고, 나중에 GC가 1을 옮긴 뒤 블록을 지울 수 있다. 이 시간 차이 때문에 **주소 해제 성공은 매체에서의 안전한 삭제를 보증하지 않는다.**

## 펌웨어가 복구할 때 놓치기 쉬운 음의 정보

예전 체크포인트에 `0 → A`가 남아 있다. 그 뒤의 변경 로그에 새 쓰기만 남기고 해제를 생략하면 재부팅 때 0이 A로 돌아온다. 그래서 해제까지 보존하기로 한 설계에서는 "여기에는 매핑이 없다"는 변경 기록(tombstone)을 재생하거나, 그 결과를 새 체크포인트에 반영하고 나서 옛 기록을 버린다. 두 방식 모두 가능한 설계다.

[[TRIM]]은 흔히 쓰는 이름이고 NVMe에서는 Dataset Management의 Deallocate와 관련된다. 해제 후 읽기는 네임스페이스의 DLFEAT와 DULBE 지원 및 설정을 확인한다. 무조건 0으로 읽혀야 한다는 테스트는 이식할 수 없다. 보안 삭제와도 구분한다.

## White-box 저장 결과: trim_restart

각 패턴은 한 바이트를 16번 반복한 작은 시험 페이지다. 실제 NAND 페이지 크기가 아니다.

| 단계 | 동작과 결과 | 잡아낼 수 있는 오류 |
|---|---|---|
| 1~5 | 0=AA, 1=BB, 0 해제, 저장, 재시작 | 해제 정보 유실을 검사할 준비 |
| 6~7 | 0 unmapped, 1 BB | 삭제 부활 또는 이웃 주소 손상 |
| 8 | 블록 6에서 1개 이동, 옛 (6,0)의 내용 제거 확인 | 논리 해제와 물리 모델 정리의 혼동 |
| 9~13 | 0=CC, 저장과 재시작 후 0 CC, 1 BB | 옛 해제 기록이 새 쓰기까지 덮는 오류 |

모델의 `read_page`에서 매핑 부재는 `KeyError`다. 6단계에서 이미 주소는 사라졌고 8단계에서 옛 저장 위치가 정리됐다. 8단계만 보면 둘 사이의 차이를 놓친다.

## C11 실험: 해제도 순서가 있는 변경

```c
#include <assert.h>
#include <stdio.h>
int main(void) {
    enum { NONE = -1, A = 0, C = 1 };
    int restored = A;
    const int log[] = {NONE, C};
    restored = log[0];
    assert(restored == NONE);
    restored = log[1];
    assert(restored == C);
    printf("after rewrite=%d\n", restored);
}
```

`after rewrite=1`은 새 물리 위치 C다. 로그 종류별로 모아 모든 해제를 마지막에 재생하면 정답이 달라진다.

> [!answer]- 0이 unmapped라는 검사 하나면 충분할까?
> 블록 전체를 버리는 잘못된 구현도 그 검사만 통과한다. 1의 BB와 0 재사용 후 CC까지 확인해야 한다.

## 출처와 읽을 곳

- [NVM Express · NVM Command Set 1.2](https://nvmexpress.org/wp-content/uploads/NVM-Express-NVM-Command-Set-Specification-Revision-1.2-2025.08.01-Ratified.pdf) Dataset Management, DLFEAT, Deallocated or Unwritten Logical Block Error.
- [SPDK · 소프트웨어 FTL](https://spdk.io/doc/ftl.html) 별도 소프트웨어 구현에서의 Trim과 복구 메타데이터.
- [White-box · results/recovery_scenarios_mvp/trim_restart/scenario.json](file:///C:/Users/nei11/venv/venv/GC/results/recovery_scenarios_mvp/trim_restart/scenario.json) 6~8단계와 12~13단계 비교.
- [White-box · ssd_gc_lab/models.py](file:///C:/Users/nei11/venv/venv/GC/ssd_gc_lab/models.py) `read_page`의 매핑 부재 처리.

[[10 Concepts/FTL|FTL 기본 개념]] · [[SSD FTL-GC White-box Validation Lab|White-box 프로젝트]]
