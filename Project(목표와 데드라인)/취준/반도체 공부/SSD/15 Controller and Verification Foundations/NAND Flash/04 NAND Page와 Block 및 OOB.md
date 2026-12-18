---
title: 04 NAND Page와 Block 및 OOB
aliases:
  - Page와 Block 및 OOB
  - 페이지 크기와 여분 영역
tags:
  - ssd
  - firmware
  - nand
  - oob
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 04 NAND Page와 Block 및 OOB

[[03 NAND Channel과 Die 및 Plane 병렬성|이전 · Channel과 Die 및 Plane]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NAND Flash|NAND Flash 목차]]  ·  [[05 ONFI와 NAND 명령 및 주소 사이클|다음 · ONFI와 주소]]

> [!question] 4 KiB 한 건이 왜 내부 요청 둘로 갈라질까?

## 4 KiB, 16 KiB, 4 MiB가 모두 맞는 경우

호스트의 논리 블록, FTL의 매핑 단위, NAND의 물리 페이지를 따로 적어 보자. 아래 실습은 512 B 논리 블록, 16 KiB 슬라이스, 페이지당 16 KiB 데이터와 1 KiB 여분 영역, 블록당 256페이지인 가상 장치다. 슬라이스 하나를 물리 페이지 하나에 대응시킨다.

- 호스트 4 KiB는 논리 블록 8개다.
- 슬라이스 하나에 논리 블록 32개가 들어간다.
- 한 블록의 사용자 데이터 영역 합은 16 KiB × 256 = 4 MiB다. 1 KiB × 256 = 256 KiB의 여분 영역은 따로 센다.

페이지는 배열에서 감지하거나 프로그램하는 대표적인 단위다. 이미 감지한 데이터에서 일부 열만 내보낼 수도 있다. 블록은 여러 페이지를 소거하는 단위다. FTL이 같은 크기로 주소를 관리해야 한다는 규칙은 없다.

## OOB는 남는 공간인가?

Spare 또는 OOB(Out-of-Band)는 페이지의 주 데이터와 구별하는 영역이다. ECC 패리티, 메타데이터, 공장 불량 표시 등이 차지할 수 있다. 실제 배치에는 컨트롤러의 인터리빙, NAND 내부 ECC, 예약 위치가 영향을 준다. SSD에서 불량 블록과 교대할 **spare block**과도 단위가 다르다.

예를 들어 가상 배치가 코드워드 4개당 각각 패리티 200 B, 공유 메타데이터 96 B, 예약 16 B라면 1024 − 800 − 96 − 16 = 112 B가 남는다. 합계가 맞더라도 특정 바이트가 불량 표식으로 예약돼 있다면 그 위치에 임의로 기록하면 안 된다.

## 같은 크기 요청의 시작 위치만 바꿔 보기

Cosmos+ `ReqTransNvmeToSlice`는 NLB에 1을 더하고 시작 LBA를 `NVME_BLOCKS_PER_SLICE`로 나눠 첫 슬라이스와 내부 오프셋을 구한다. 이 구조를 가상 기하에 적용한다.

```c
#include <assert.h>
#include <stdio.h>
static unsigned slices(unsigned lba, unsigned count) {
    return 1u + (lba % 32u + count - 1u) / 32u;
}
int main(void) {
    assert(slices(200,8) == 1 && slices(220,8) == 2);
    printf("first=%u second=%u\n", slices(200,8), slices(220,8));
}
```

양수의 작은 블록 수에 대해 `first=1 second=2`다. [[06 NVMe SQE와 Read Write 명령 해독]]의 200~207은 슬라이스 6의 8~15에 있다. 220~227은 220~223과 224~227로 갈라진다. PRP가 두 페이지인 것과 독립적이다. 하나는 호스트 메모리 주소, 다른 하나는 저장 공간의 경계다.

## 스스로 확인하기

1. 220~227의 앞뒤 조각은 각각 몇 바이트인가?
2. 내부 슬라이스 둘이면 NAND Read도 반드시 두 번일까?

> [!answer]- 해설
> 1. 4 × 512 = 2048바이트씩이다.
> 2. 버퍼 적중, 매핑 상태, 병합이나 재시도가 실제 명령 수를 바꾼다. 슬라이스 수는 첫 분해 결과다.

## 출처와 읽을 곳

- [Cosmos+ · request_transform.c](https://freshliver.github.io/ocp-fw/request__transform_8c_source.html) 123~159행과 끝 조각 처리에서 몫과 나머지를 본다.
- [ONFI · Open NAND Flash Interface 5.1](https://onfi.org/files/onfi_5_1_final_1%2C-d-%2C0%20%281%29.pdf) Parameter Page의 데이터, spare, pages per block 필드를 찾는다.
- [Linux · Raw NAND MTD](https://docs.kernel.org/driver-api/mtdnand.html) OOB layout과 bad block table을 다루는 호스트 측 구현 예다.

개념으로 돌아가기 · [[NAND Flash와 NOR Flash의 차이]] · [[SSD 기본 원리와 구조]]
