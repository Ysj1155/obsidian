---
title: 11 PCIe MPS와 MRRS 및 전송 분할
aliases:
  - MPS와 MRRS
  - 최대 페이로드와 읽기 요청 크기
tags:
  - ssd
  - firmware
  - nvme
  - pcie
  - mrrs
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 11 PCIe MPS와 MRRS 및 전송 분할

[[10 PCIe TLP와 Memory Read Write 및 Completion|이전 · TLP]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NVMe와 PCIe|NVMe와 PCIe 목차]]  ·  [[12 PCIe Flow Control과 Tag 및 Replay|다음 · Flow Control과 Replay]]

> [!question] 4 KiB 한 건이 왜 16개보다 많은 패킷으로 나뉠까?

## MPS라는 약어부터 구분한다

| 필드 | 의미 | 예시 |
|---|---|---|
| NVMe CC.MPS | PRP를 해석할 활성 메모리 페이지 크기 | 4096 B |
| PCIe Max Payload Size | 데이터가 붙은 TLP 하나에 실을 수 있는 최대 payload | 256 B |
| PCIe Max Read Request Size | 요청자가 MRd 하나로 요구할 수 있는 최대 크기 | 512 B |

PCIe의 MPS와 MRRS는 별개의 설정이다. MRd 요청 자체에는 읽어 올 데이터가 실리지 않는다. 512바이트를 요청하고 256바이트씩 두 번 돌려받는 것은 가능하다. 실제 응답 분할에는 Completer의 설정과 Read Completion Boundary(RCB) 등도 관여한다. RCB를 모든 응답의 고정 크기라고 읽으면 안 된다.

## 4 KiB가 16개가 되는 경우와 17개가 되는 경우

NVMe Read 결과를 SSD가 MWr로 보낸다고 하자. 메모리 요청은 PCIe 4 KiB 경계를 넘어가지 않도록 쪼갠다. 첫 메모리가 딱 맞게 정렬되어 있고 다른 제한이 없다면 4096 ÷ 256 = 16개다.

8편에서 PRP1은 `0x100F80`이었다. 첫 구간 128바이트만 보낸 뒤 두 번째 구간 `0x300000`에서 3968바이트를 보낸다. 두 번째 구간은 256 × 15 + 128이므로 16개다. 총 17개다. 인접하지 않은 두 구간의 128바이트씩을 임의로 한 주소의 MWr로 합칠 수 없다.

Write payload를 SSD가 MRd로 읽는다면 128바이트 요청 하나와 3968바이트 구간의 요청 8개로 나눌 수 있다. 이때 9개는 MRd 수다. 반환되는 CplD와 명령 fetch는 빠져 있다.

## 실제 코드와 계측의 경계

Cosmos+의 `IssueNvmeDmaReq`는 `BYTES_PER_NVME_BLOCK`만큼 장치 주소를 전진시킨다. 그 줄에서 보이는 것은 펌웨어의 전송 단위다. 아래 계층의 패킷 수는 PCIe IP의 분할과 실제 협상 설정을 확인해야 한다. 아래는 이미 4 KiB 경계에서 나눈 구간마다 허용되는 최대 크기를 사용한 이상적인 계산이다.

```c
#include <assert.h>
#include <stdio.h>
static unsigned parts(unsigned n, unsigned cap) {
    return n / cap + (n % cap != 0);
}
int main(void) {
    unsigned aligned = parts(4096,256);
    unsigned write_tlp = parts(128,256) + parts(3968,256);
    unsigned read_tlp = parts(128,512) + parts(3968,512);
    assert(aligned == 16 && write_tlp == 17 && read_tlp == 9);
    printf("aligned=%u MWr=%u MRd=%u\n", aligned, write_tlp, read_tlp);
}
```

`aligned=16 MWr=17 MRd=9`다. 링크 상한이 같더라도 유효 데이터당 헤더 수가 달라진다. 정렬만으로 실제 IOPS 차이가 얼마라고 단정할 수는 없다.

## 스스로 확인하기

1. MPS를 128 B로 낮추면 위 두 구간의 MWr 수는?
2. NVMe 메모리 페이지가 8 KiB면 PCIe 요청이 4 KiB 경계를 넘어도 될까?

> [!answer]- 해설
> 1. 128/128 + 3968/128 = 32개다. 이 예에서는 정렬된 경우와 개수가 같다.
> 2. 두 규칙은 독립적이다. 하나의 PRP가 가리키는 영역도 여러 PCIe 요청으로 나눌 수 있다.

## 출처와 읽을 곳

- [AMD/Xilinx · Understanding Performance of PCI Express Systems](https://docs.amd.com/api/khub/documents/4uw~7uS2eK5x7lKbNdxWlw/content) Maximum Read Request Size, MPS와 RCB를 대조한다.
- [AMD · PG055 전송 크기와 경계](https://docs.amd.com/r/en-US/axi_pcie/Max-Payload-Size-for-PCIe-Max-Read-Request-Size-or-4K-Page-Violated?contentId=PjLGlFo7OAvOJ6fP8UEwCg) IP에서 최대 크기와 4 KiB 경계를 검사하는 사례다.
- [NVM Express · Base 2.3](https://nvmexpress.org/wp-content/uploads/NVM-Express-Base-Specification-Revision-2.3-2025.08.01-Ratified.pdf) CC.MPS와 PRP 경계 규칙을 본다.
- [Cosmos+ · request_transform.c](https://freshliver.github.io/ocp-fw/request__transform_8c_source.html) `IssueNvmeDmaReq`의 주소 증가 단위와 비교한다.

개념으로 돌아가기 · [[NVMe]] · [[PCIe]]
