---
title: 09 SGL과 분산 버퍼 검증
aliases:
  - SGL
  - 분산 수집 목록
tags:
  - ssd
  - firmware
  - nvme
  - pcie
  - sgl
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 09 SGL과 분산 버퍼 검증

[[08 PRP와 페이지 경계 및 PRP List|이전 · PRP]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NVMe와 PCIe|NVMe와 PCIe 목차]]  ·  [[10 PCIe TLP와 Memory Read Write 및 Completion|다음 · TLP]]

> [!question] 서로 떨어진 두 메모리 구간을 어떻게 기술할까?

## 페이지 번호를 나열할까, 연속 구간을 설명할까?

앞 편의 호스트 수신 버퍼 두 조각은 첫 주소 `0x100F80`부터 128바이트, 두 번째 주소 `0x300000`부터 3968바이트다. SGL(Scatter Gather List)은 이처럼 주소와 길이를 명시할 수 있다. SSD가 여러 곳에 읽기 결과를 흩어 쓰면 scatter, 여러 곳에서 쓰기 데이터를 모으면 gather다.

기본적인 비키 방식 Data Block descriptor 한 개는 16바이트다. 주소 8바이트, 길이 4바이트, 예약 영역과 형식 정보가 들어간다. CDW0의 PSDT가 데이터 포인터 형식을 구분한다. PRP로 해석하면 주소 두 개가 있는 위치가 SGL 형식에서는 설명자 하나다.

- 한 연속 구간이면 SQE 안에 Data Block 설명자 하나로 기술할 수 있다.
- 두 구간을 별도 설명자 두 개로 표현한다면 SQE 안에는 예를 들어 Last Segment 설명자를 두고, 밖에 16바이트짜리 두 개를 둔다. 이때 바깥 목록의 길이는 **32바이트**, 실제 전송 길이는 **4096바이트**다.
- Segment 계열은 다음 설명자 묶음의 위치와 길이를 기술한다. 데이터 블록의 길이와 섞어 합산하면 요청보다 큰 전송을 만들 수 있다.

## 어느 구현에서 확인할 수 있을까?

먼저 Identify Controller의 SGLS 지원 범위와 명령의 허용 형식을 확인한다. Linux 호스트 `nvme_pci_setup_sgls`에서 직접 기술하는 경우와 목록을 만드는 경우를 비교한다. 장치 역할의 Linux NVMe PCI endpoint target은 PRP와 SGL을 모두 지원한다고 문서화한다. 이는 소프트웨어 endpoint 구현이다. Cosmos+의 PRP 경로만으로 같은 SGL 지원을 가정하지 않는다.

## 길이를 안전하게 검증하기

기본 Data Block만 허용하고 정확히 요청 길이만 받는 제한된 모형이다. 실제 구현에서는 지원하는 설명자 형식, 주소와 길이의 넘침, 접근 권한, 목록 탐색 한도와 초과 길이 허용 규칙도 확인한다.

```c
#include <assert.h>
#include <stdio.h>
static int exact(const unsigned len[2], unsigned remaining) {
    for (unsigned i = 0; i < 2; ++i) {
        if (len[i] > remaining) return 0;
        remaining -= len[i];
    }
    return remaining == 0;
}
int main(void) {
    unsigned good[] = {128,3968}, short_io[] = {128,3967};
    assert(exact(good,4096) && !exact(short_io,4096));
    printf("list=32 payload=%u\n", good[0] + good[1]);
}
```

출력은 `list=32 payload=4096`이다. 버퍼 길이가 정확해도 두 주소가 겹치면 읽기 결과 일부를 덮어쓸 수 있다. 전송 길이와 목적지 범위는 별도로 확인한다.

## 스스로 확인하기

1. 64 KiB가 장치 주소상 연속이면 4 KiB마다 반드시 SGL 항목을 넣어야 하나?
2. 첫 설명자가 Last Segment라면 그 주소에서 사용자 데이터를 곧바로 읽어도 될까?

> [!answer]- 해설
> 1. 지원 길이와 명령 제약을 만족하면 하나의 구간으로 표현할 수 있다. 실제 PCIe 패킷은 더 작게 나뉜다.
> 2. 설명자 목록을 먼저 해석해야 한다. 주소 종류는 type이 정한다.

## 출처와 읽을 곳

- [NVM Express · Base 2.3](https://nvmexpress.org/wp-content/uploads/NVM-Express-Base-Specification-Revision-2.3-2025.08.01-Ratified.pdf) PSDT, SGL Data Block, Segment, Last Segment와 SGLS를 확인한다.
- [Linux v6.16 · host/pci.c](https://raw.githubusercontent.com/torvalds/linux/v6.16/drivers/nvme/host/pci.c) `nvme_pci_setup_sgls`에서 길이와 주소 입력을 본다.
- [Linux · NVMe PCI endpoint target](https://www.kernel.org/doc/html/v6.14/nvme/nvme-pci-endpoint-target.html) 장치 역할 드라이버의 PRP 및 SGL 지원 범위를 확인한다.

개념으로 돌아가기 · [[NVMe]] · [[PCIe]]
