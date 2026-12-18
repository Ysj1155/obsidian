---
title: 06 NAND Read와 감지 및 데이터 전송
aliases:
  - NAND Read
  - 페이지 읽기와 전송
tags:
  - ssd
  - firmware
  - nand
  - nand-read
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 06 NAND Read와 감지 및 데이터 전송

[[05 ONFI와 NAND 명령 및 주소 사이클|이전 · ONFI와 주소]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NAND Flash|NAND Flash 목차]]  ·  [[07 NAND Program과 ISPP 및 기록 순서|다음 · Program과 ISPP]]

> [!question] NAND가 Ready인데 호스트는 왜 아직 기다릴까?

## 읽기 한 번을 세 동사로 나누자

LBA 200~207이 데이터 버퍼에 없고 유효한 매핑도 찾았다고 하자. 컨트롤러는 주소를 정한 뒤 **감지하고, 전송하고, 검증한다**. 각 단계의 완료 조건이 달라 한 줄짜리 READ DONE 로그만으로는 어디까지 끝났는지 알기 어렵다.

1. **배열 감지**. 선택한 row의 셀을 판독해 NAND 내부 페이지 레지스터에 결과를 준비한다. 대표적인 페이지 읽기에서 tR은 배열에서 읽기 결과가 준비되기까지의 내부 시간과 관련된다. 정확한 측정 시작과 끝은 부품 타이밍 그림을 본다.
2. **데이터 출력**. 데이터가 준비된 뒤 컨트롤러 쪽으로 필요한 범위를 전송한다. 채널에 다른 전송이 있으면 기다려야 한다. NAND의 페이지 레지스터와 SSD 컨트롤러의 DRAM 버퍼는 서로 다른 공간이다.
3. **검증과 반환**. ECC 결과와 상태를 확인하고 필요하면 재시도한다. 정상적으로 확보한 데이터 중 호스트 요청 범위를 전달한 뒤 NVMe 완료를 게시한다. 일부 하드웨어는 전송과 ECC를 겹쳐 처리한다.

## 실제 코드에서 READ가 두 번 보이는 이유

Cosmos+ `IssueNandReq`의 `REQ_CODE_READ`는 `V2FReadPageTriggerAsync`를 호출한다. 성공 경로에서 `ExecuteNandReq`가 요청 코드를 `REQ_CODE_READ_TRANSFER`로 바꾼다. 이 단계에서는 `V2FReadPageTransferAsync`에 데이터 버퍼, spare 버퍼, 오류 정보, 완료 기록을 위한 인자가 넘어간다. ECC를 끈 분기에는 별도의 raw 전송 함수가 있다.

같은 주소에서 trigger와 transfer가 한 번씩 관찰된 것을 두 번 재시도했다고 세면 안 된다. 반대로 실패 후 transfer가 다시 read로 바뀌었다면 재발행 경로를 살펴볼 단서다.

## 요청이 작아도 감지 시간은 남는다

가상 배열 읽기 50 µs, 채널 대기 8 µs, 유효 전송률 512 B/µs, 추가 ECC 판정 4 µs로 둔다. 단계가 겹치지 않고 해당 부품이 비교하는 두 출력 범위를 모두 지원한다고 가정한다.

```c
#include <assert.h>
#include <stdio.h>
static unsigned media(unsigned bytes) {
    return 50u + 8u + (bytes + 511u) / 512u + 4u;
}
int main(void) {
    assert(media(4096) == 70 && media(16384) == 94);
    printf("4KiB=%u 16KiB=%u\n", media(4096), media(16384));
}
```

4 KiB 출력은 70 µs, 16 KiB 출력은 94 µs다. 전송량이 4분의 1이어도 기다리는 시간이 4분의 1이 되지 않는다. 코드워드 단위나 컨트롤러 설계 때문에 더 큰 범위를 읽어야 한다면 작은 출력 가정 자체가 맞지 않을 수 있다. 이 계산에는 PCIe 전송과 OS 대기가 없다.

## 스스로 확인하기

1. R/B#가 Ready로 바뀌었다. 호스트 목적지 메모리에서 바로 읽어도 될까?
2. 16 KiB 전송 속도만 두 배로 올리면 위 시간은?

> [!answer]- 해설
> 1. 배열 동작 뒤 데이터 출력과 ECC, 호스트 DMA 및 완료가 남을 수 있다.
> 2. 전송만 32에서 16 µs로 줄어 78 µs다.

## 출처와 읽을 곳

- [Cosmos+ · request_schedule.c](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html) `IssueNandReq` 1026~1043행과 1400~1406행의 상태 전이를 본다.
- [ONFI · Open NAND Flash Interface 5.1](https://onfi.org/files/onfi_5_1_final_1%2C-d-%2C0%20%281%29.pdf) Read Page 명령, R/B#와 tR의 관계를 확인한다.
- [Park 외 · Read-Retry 지연 최적화](https://arxiv.org/abs/2104.09611) 추가 읽기가 지연에 미치는 영향을 본다.

개념으로 돌아가기 · [[NAND Flash와 NOR Flash의 차이]] · [[SSD 기본 원리와 구조]]
