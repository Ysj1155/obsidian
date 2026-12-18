---
title: 08 Assert와 FTL 불변식
aliases:
  - FTL Assertions
  - 안정 경계와 불변식 검사
tags:
  - ssd
  - firmware
  - ftl
  - debugging
  - assertion
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 08 Assert와 FTL 불변식

[[07 로그와 이벤트 Trace 및 유실 판독|이전 · Event Tracing]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#디버깅|디버깅 목차]]  ·  [[09 Fault Injection과 음성 대조군|다음 · Fault Injection]]

> [!question] 같은 검사식이 정상 동작 중에는 실패하고 진짜 오류 앞에서는 통과할 수 있을까?

## Assert는 "여기까지 왔다면 참이어야 한다"는 약속이다

LPN 7의 새 주소를 먼저 쓰고 다음 줄에서 역방향 표를 바꾸는 중이다. 두 줄 사이에 모든 표가 일치해야 한다고 검사하면 정상 갱신에서도 실패할 수 있다. 반대로 GC가 원본을 지워 버린 뒤에야 검사한다면 결함은 찾아도 복구할 기회는 잃는다. **어떤 조건을 어느 경계에서 검사할 것인가**가 핵심이다.

## White-box에서 검사할 경계 세 곳

1. **이동 전**: victim의 VALID 위치마다 소유자가 존재하고 그 LPN에서 다시 같은 위치로 돌아오는가? 실패하면 이동부터 거절한다.
2. **이동 도중**: 이미 프로그램했지만 매핑되지 않은 목적지가 어느 진행 중 요청의 것인가? 허용되는 임시 상태와 소유자 없는 유실 페이지를 구분한다.
3. **지우기 직전과 완료 뒤**: victim 안에 정방향 소유자가 남아 있는가? 안정 상태에서 매핑 목적지가 VALID이고 역방향이 맞는가?

`test_gc_preflight_refuses_missing_reverse_owner_without_erasing_victim`은 역방향 한 건을 일부러 제거한다. 성공 조건은 예외만이 아니다. `erase_count` 불변, 옛 페이지 VALID, 원래 매핑 유지까지 확인한다. 반대로 같은 개수의 엔트리가 있다고 항목별 대응이 맞는 것은 아니다. [[01 L2P와 P2L 매핑 불변식]]과 연결된다.

## Cosmos+의 assert와 제품 동작 구분

`AddrTransWrite`의 주소 범위 밖 분기나 하위 스케줄러의 예상 밖 요청 종류에서 `assert`를 볼 수 있다. C의 표준 `assert`는 `<assert.h>`를 포함할 때 `NDEBUG`가 정의돼 있으면 평가되지 않는다. 따라서 `assert(erase_block(...))`처럼 반드시 실행할 작업을 식 안에 넣지 않는다. 외부 입력 오류나 매체 실패에 반드시 필요한 처리는 배포 빌드에서도 살아 있는 분기여야 한다.

## C11 실습: 보호 분기와 개발자 검사를 분리한다

```c
#include <assert.h>
#include <stdio.h>
static int erase_if_safe(unsigned owners, unsigned *count) {
    if (owners != 0) return -1;
    assert(owners == 0);
    ++*count;
    return 0;
}
int main(void) {
    unsigned erases = 0;
    int blocked = erase_if_safe(1, &erases);
    int allowed = erase_if_safe(0, &erases);
    printf("blocked=%d allowed=%d erases=%u\n", blocked, allowed, erases);
    return !(blocked == -1 && allowed == 0 && erases == 1);
}
```

`blocked=-1 allowed=0 erases=1`이다. 이 예제만 `-DNDEBUG`를 추가해도 같아야 한다. 실제 동시 실행 경로에서는 검사와 erase 사이에 다른 작성자가 소유자를 만들지 못하도록 접근을 직렬화하는 조건도 필요하다.

> [!answer]- 모든 매핑 무결성 카운터가 0인데 잘못된 내용을 읽을 수 있을까?
> 두 표 모두 같은 과거 버전을 참조할 수 있다. 별도 예상 패턴과 실제 바이트를 비교해야 한다.

## 출처와 읽을 곳

- [WG14 · C11 위원회 초안 N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf) C11 초안 `7.2` Diagnostics와 assert.
- [Cosmos+ · address_translation.c](https://freshliver.github.io/ocp-fw/address__translation_8c_source.html) 허용 범위 밖 논리 주소 분기.
- [Cosmos+ · request_schedule.c](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html) 요청 상태와 종류별 예외 분기.
- [White-box · tests/test_metadata_ordering_faults.py](file:///C:/Users/nei11/venv/venv/GC/tests/test_metadata_ordering_faults.py) 역방향 소유권 누락과 지우기 방어.
- [White-box · ssd_gc_lab/invariants.py](file:///C:/Users/nei11/venv/venv/GC/ssd_gc_lab/invariants.py) 구조적 이상 징후를 반환하는 검사.

[[10 Concepts/FTL|FTL 기본 개념]] · [[SSD FTL-GC White-box Validation Lab|White-box 프로젝트]]
