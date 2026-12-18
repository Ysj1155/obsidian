---
title: 04 Identify와 Namespace 및 LBA Format
aliases:
  - Identify
  - 네임스페이스와 논리 블록 포맷
tags:
  - ssd
  - firmware
  - nvme
  - pcie
  - namespace
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 04 Identify와 Namespace 및 LBA Format

[[03 NVMe Controller 초기화와 Admin Queue|이전 · Controller 초기화]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NVMe와 PCIe|NVMe와 PCIe 목차]]  ·  [[05 IO SQ와 CQ 생성 및 Queue Depth|다음 · SQ와 CQ]]

> [!question] NLB가 7인데 왜 4 KiB일 수도 32 KiB일 수도 있을까?

## SSD를 읽기 전에 SSD의 설명서를 읽는다

Identify는 관리 큐로 보낸다. CDW10의 CNS가 어떤 자료구조를 요구하는지 선택하고, 컨트롤러가 결과를 호스트 버퍼에 돌려준다. 같은 4096바이트를 받더라도 LBA 0에서 읽은 사용자 데이터와 해석 방법이 다르다.

Cosmos+ `handle_identify`는 CNS가 1이면 `identify_controller`, 0이면 `identify_namespace`로 보낼 자료를 준비하고 `set_direct_tx_dma`를 사용한다. 이 구현의 두 분기를 보고 규격이 지원하는 CNS가 두 개뿐이라고 생각하지 않는다.

## 덤프에서 읽을 순서

1. **Identify Controller**. 모델과 펌웨어 버전, 지원 기능을 기록한다. MDTS가 0이 아니면 일반적인 전송에서 최소 메모리 페이지 크기 `2^(12 + CAP.MPSMIN)`에 `2^MDTS`를 곱해 명령당 전송 상한을 구한다. 예를 들어 4 KiB × 32 = 128 KiB다. MDTS=0은 이 필드가 제한을 두지 않는다는 뜻이다. 호스트나 명령별 제한은 남는다.
2. **Identify Namespace**. NSID로 대상을 고른다. NSZE는 논리 블록 공간의 크기, NCAP은 할당 가능한 최대 논리 블록 수, NUSE는 사용량 관련 정보다. 얇은 프로비저닝과 기능 지원 여부에 따라 셋의 관계를 본다. 파일시스템의 빈 공간과 같지 않다.
3. **현재 포맷**. FLBAS가 선택한 LBAF 항목의 LBADS는 데이터 바이트 수의 2진 지수다. 확장 인덱스를 지원하는 형식은 상위 인덱스 비트도 확인한다. MS는 블록당 메타데이터 바이트 수다. 메타데이터가 별도 버퍼인지 데이터와 함께 실리는지도 확인한다.

## namespace 경계를 넘는 마지막 요청

NSZE=2048이면 마지막 주소는 2047이다. 메타데이터는 없다고 한다. SLBA=2040, NLB=7을 넣으면 정확히 끝까지 닿는다. 끝 주소를 더하다 정수 범위를 넘지 않도록 뺄셈 순서를 지킨다.

```c
#include <assert.h>
#include <stdio.h>
#include <stdint.h>
static int fits(uint64_t size, uint64_t start, uint16_t nlb) {
    return start < size && (uint64_t)nlb + 1u <= size - start;
}

int main(void) {
    unsigned count = 7u + 1u;
    assert(fits(2048, 2040, 7) && !fits(2048, 2041, 7));
    assert(!fits(2048, UINT64_MAX, 0));
    printf("LBADS9=%u LBADS12=%u\n", count << 9, count << 12);
}
```

`LBADS9=4096 LBADS12=32768`이다. SLBA와 NLB만 찍힌 로그에는 바이트 수를 결정할 정보가 부족하다. [[LBA LPN PPN]]에서 매핑 단위가 다시 달라지는 이유까지 이어 보자.

## 스스로 확인하기

1. NSID 1과 2에서 LBA 200을 읽으면 같은 데이터가 나와야 하나?
2. MDTS=5이고 최소 페이지 4 KiB, 활성 메모리 페이지 8 KiB일 때 기본 상한은?

> [!answer]- 해설
> 1. 서로 다른 논리 공간이다. 호스트 파티션 번호로도 NSID를 대체할 수 없다.
> 2. 128 KiB다. MDTS 단위는 CAP.MPSMIN에서 얻는다. PRP를 나눌 때 쓰는 활성 페이지 크기와 다르다.

## 출처와 읽을 곳

- [NVM Express · Base 2.3](https://nvmexpress.org/wp-content/uploads/NVM-Express-Base-Specification-Revision-2.3-2025.08.01-Ratified.pdf) Identify Controller의 MDTS, Identify 명령의 CNS 표를 본다.
- [NVM Express · NVM Command Set 1.2](https://nvmexpress.org/wp-content/uploads/NVM-Express-NVM-Command-Set-Specification-Revision-1.2-2025.08.01-Ratified.pdf) Identify Namespace의 NSZE, NCAP, NUSE와 LBA Format 표를 본다.
- [Cosmos+ · nvme_admin_cmd.c](https://freshliver.github.io/ocp-fw/nvme__admin__cmd_8c_source.html) `handle_identify` 338~376행에서 분기와 응답 DMA를 따라간다.

개념으로 돌아가기 · [[NVMe]] · [[PCIe]]
