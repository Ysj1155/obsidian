---
title: 10 PCIe TLP와 Memory Read Write 및 Completion
aliases:
  - TLP
  - 트랜잭션 계층 패킷
tags:
  - ssd
  - firmware
  - nvme
  - pcie
  - tlp
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 10 PCIe TLP와 Memory Read Write 및 Completion

[[09 SGL과 분산 버퍼 검증|이전 · SGL]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NVMe와 PCIe|NVMe와 PCIe 목차]]  ·  [[11 PCIe MPS와 MRRS 및 전송 분할|다음 · MPS와 MRRS]]

> [!question] SSD가 Read 결과를 보낼 때 왜 Memory Write를 쓸까?

## 같은 Read에 세 종류의 패킷이 등장한다

PCIe의 Transaction Layer Packet(TLP)은 장치 사이의 개별 요청 또는 응답을 운반한다. 읽기와 쓰기 방향은 **이번 트랜잭션을 시작하는 쪽에서 상대 주소 공간에 무엇을 하는가**로 정한다. NVMe 명령 이름은 호스트가 저장장치에 원하는 동작을 말한다.

| 순서 | 요청자와 대상 | 대표 TLP | 담긴 내용 |
|---|---|---|---|
| 1 | 호스트 → SSD BAR | MWr | 새 SQ tail |
| 2 | SSD → 호스트 SQ | MRd | 가져올 명령 주소와 길이 |
| 3 | 호스트 쪽 → SSD | CplD | SQE 바이트 |
| 4 | SSD → 호스트 데이터 버퍼 | MWr 여러 개 | NVM Read 결과 |
| 5 | SSD → 호스트 CQ | MWr | 완료 엔트리 |
| 6 | SSD → 인터럽트 대상 | MWr | 설정된 경우 MSI-X 메시지 |
| 7 | 호스트 → SSD BAR | MWr | 반환할 CQ head |

호스트가 SQ 메모리에 명령을 작성하는 CPU store는 이 일반 호스트 메모리 예제에서 SSD로 나가는 별도 MMIO가 아니다. 표는 기능별 흐름이다. 실제 장치는 여러 명령을 한꺼번에 가져오거나 알림을 합칠 수 있다.

## 완료라는 단어를 두 번 번역하기

MRd는 non-posted 요청이다. 응답과 연결할 Requester ID와 Tag가 있고, 성공 시 데이터가 하나 이상의 Completion with Data(CplD)로 돌아온다. 여러 응답에 걸친 경우 길이, 남은 바이트 정보와 주소 하위 비트 등을 함께 본다. 반면 일반 MWr는 posted 방식이라 대응하는 트랜잭션 계층 Completion을 기다리지 않는다. 링크의 ACK와도 다른 이야기다.

NVMe Write라면 4번이 SSD의 MRd와 호스트 쪽의 CplD들로 바뀐다. 여기서 CplD를 다 받았어도 명령 처리 결과를 나타내는 CQE는 별도로 필요하다. Cosmos+ `IssueNvmeDmaReq`에서 Rx는 SSD로 들어오는 데이터다. `set_auto_rx_dma` 호출 한 번이 PCIe 패킷 한 개라는 뜻은 아니다.

## Tag가 다른 두 읽기 응답이 엇갈릴 때

같은 요청자의 두 태그에 각각 512, 256바이트를 배정한다. 이 모형은 성공한 응답의 유효 바이트만 세며 주소와 상세 헤더 검증은 생략했다.

```c
#include <assert.h>
#include <stdio.h>
int main(void) {
    unsigned left[] = {512, 256}, tag[] = {0, 1, 0};
    for (unsigned i = 0; i < 3; ++i) {
        unsigned t = tag[i];
        assert(left[t] >= 256);
        left[t] -= 256;
        if (!left[t]) printf("tag=%u complete\n", t);
    }
    assert(!left[0] && !left[1]);
}
```

먼저 `tag=1 complete`, 다음은 `tag=0 complete`다. Tag는 PCIe 요청을 찾는다. NVMe의 SQID와 CID, 펌웨어의 내부 슬롯은 또 다른 식별자다.

## 스스로 확인하기

1. NVMe Read 추적에서 SSD가 MRd를 발행했다. 방향이 틀렸나?
2. MWr에 대응하는 CplD가 없다. 곧바로 손실인가?

> [!answer]- 해설
> 1. SQE나 PRP 목록을 가져오는 정상 동작일 수 있다. 대상 주소와 길이를 본다.
> 2. MWr는 posted 요청이다. 링크 오류와 최종 수신 메모리 및 NVMe 완료를 따로 확인한다.

## 출처와 읽을 곳

- [AMD/Xilinx · Understanding Performance of PCI Express Systems](https://docs.amd.com/api/khub/documents/4uw~7uS2eK5x7lKbNdxWlw/content) Posted and Non-Posted Transactions와 split completion을 읽는다.
- [SPDK · Submitting I/O to an NVMe Device](https://spdk.io/doc/nvme_spec.html) 호스트에서 본 제출 순서를 대조한다.
- [Cosmos+ · request_transform.c](https://freshliver.github.io/ocp-fw/request__transform_8c_source.html) `IssueNvmeDmaReq`의 Rx와 Tx를 비교한다.
- [Cosmos+ · host_lld.c](https://freshliver.github.io/ocp-fw/host__lld_8c_source.html) `set_auto_rx_dma`가 하드웨어에 넘기는 값을 본다.

개념으로 돌아가기 · [[NVMe]] · [[PCIe]]
