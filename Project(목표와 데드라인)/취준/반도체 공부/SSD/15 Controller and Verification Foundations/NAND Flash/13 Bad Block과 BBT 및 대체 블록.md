---
title: 13 Bad Block과 BBT 및 대체 블록
aliases:
  - Bad Block과 BBT
  - 공장 불량과 사용 중 불량
tags:
  - ssd
  - firmware
  - nand
  - bad-block
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 13 Bad Block과 BBT 및 대체 블록

[[12 Read Retry와 NAND 지연 꼬리|이전 · Read Retry]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NAND Flash|NAND Flash 목차]]

> [!question] 불량 블록을 교체하면 데이터도 복구될까?

## 여유 블록을 배정했는데 왜 데이터는 돌아오지 않을까?

공장에서 이미 부적합한 블록과 사용 중 문제가 생긴 블록은 발견 시점이 다르다. 제조사가 지정한 위치의 불량 표식은 초기 가용 블록을 정하는 근거다. 위치와 판정 규칙은 부품 문서에서 확인한다. 공장 표식을 읽기도 전에 전체를 소거하면 초기 정보를 잃을 수 있다.

사용 중에는 프로그램 및 소거 실패, 읽기 복구 결과와 경고 등을 보고 해당 블록을 계속 쓸지 결정한다. 한 번의 정정 가능한 오류만으로 무조건 블록을 폐기한다는 공통 규칙은 없다. BBT(Bad Block Table)는 불량 위치를 기억한다. 어느 LBA의 최신 값이 어디 있는지 나타내는 L2P와 역할이 다르다.

## 공개 펌웨어의 세 지점

1. `address_translation.c`의 `RecoverBadBlockTable`에서 저장된 정보로 물리 블록 상태를 채우는 흐름을 본다. 필요할 때 `FindBadBlock`과 `SaveBadBlockTable`을 호출한다.
2. `request_schedule.c`에는 실패 경로와 ECC 경고 처리에서 `UpdatePhyBlockMapForGrownBadBlock`을 호출하는 지점이 있다. 조건을 확인하고 다른 제품에도 같은 폐기 기준이 적용된다고 가정하지 않는다.
3. `nvme_main.c`의 shutdown 경로는 `UpdateBadBlockTableForGrownBadBlock`을 호출한다. 정상 종료에 저장 동작이 있다는 사실만으로 갑작스러운 전원 손실에도 최신 정보가 남는다고 할 수 없다.

## 장애 지점별로 결과를 따로 매기기

가상 블록 B에 최신 페이지 X, Y, Z가 있었다. X와 Y는 다른 위치에 복사하고 매핑을 복구할 수 있다. Z는 끝내 읽지 못했고 다른 사본이 없다. 예약 블록 하나를 B 대신 배정했다.

| 검증 질문 | 이 사례의 답 |
|---|---|
| 오류가 난 B에 새 작업을 보내지 않는가 | 격리 기록과 재시작 후 할당을 봐야 함 |
| 사용할 블록 수가 회복됐는가 | 대체 블록 하나가 정상 배정됐다면 가능 |
| X, Y, Z가 모두 복구됐는가 | Z의 원본을 만들 근거가 없음 |
| 장애 직후 전원을 잃어도 같은 결과인가 | 각 기록의 지속성과 선택 규칙을 확인해야 함 |

## 코드로 복구 조건 나누기

세 페이지를 하위 3비트로 표시한다. spare가 있으면 서비스 용량을 유지한다고 단순화하고 실제 사본이 있는 페이지만 복구 가능하다고 본다.

```c
#include <assert.h>
#include <stdio.h>
int main(void) {
    unsigned required = 7u, moved = 3u, mirror = 0u;
    unsigned spare = 1u;
    unsigned missing = required & ~(moved | mirror);
    assert(spare && missing == 4u);
    printf("spare=%u missing=%#x\n", spare, missing);
    mirror = 4u;
    assert((required & ~(moved | mirror)) == 0);
}
```

`spare=1 missing=0x4`에서 세 번째 페이지가 빠졌다. 마지막 검사는 최신 Z 사본이 별도 장애 영역에 살아 있고 정확히 식별된다는 가정이다. 오래된 세대의 사본이나 동일하게 손상된 사본은 이 근거가 될 수 없다.

## 스스로 확인하기

1. 새 BBT를 쓴 직후 재부팅했는데 옛 매핑이 불량 위치를 가리킨다. 무엇을 검사할까?
2. 교체 가능한 여유 블록이 많으면 접근할 수 없는 최신 값을 재생성할 수 있나?

> [!answer]- 해설
> 1. BBT 세대와 매핑 세대, 유효한 이동 완료 기록과 실제 데이터의 조합을 본다. [[FTL Metadata Recovery and Bad Block Handling]]의 모델 경계와 연결한다.
> 2. 빈 공간만으로는 불가능하다. 정상 사본, 패리티 등 복구할 정보가 필요하다.

## 출처와 읽을 곳

- [ONFI · Open NAND Flash Interface 5.1](https://onfi.org/files/onfi_5_1_final_1%2C-d-%2C0%20%281%29.pdf) Defective Block과 초기 불량 표시 규칙을 읽는다.
- [Linux · Raw NAND MTD](https://docs.kernel.org/driver-api/mtdnand.html) 불량 표시와 flash-based BBT의 구현 비교 자료다.
- [Cosmos+ · address_translation.c](https://freshliver.github.io/ocp-fw/address__translation_8c_source.html) `RecoverBadBlockTable`과 `SaveBadBlockTable`을 찾는다.
- [Cosmos+ · request_schedule.c](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html) 1452행과 1468행 직전의 조건을 비교한다.
- [Cosmos+ · nvme_main.c](https://freshliver.github.io/ocp-fw/nvme__main_8c_source.html) 164~165행의 정상 종료 처리를 확인한다.

개념으로 돌아가기 · [[NAND Flash와 NOR Flash의 차이]] · [[SSD 기본 원리와 구조]]
