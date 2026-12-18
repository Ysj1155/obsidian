---
title: 12 PCIe Flow Control과 Tag 및 Replay
aliases:
  - Flow Control과 Replay
  - 크레딧과 링크 재전송
tags:
  - ssd
  - firmware
  - nvme
  - pcie
  - replay
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 12 PCIe Flow Control과 Tag 및 Replay

[[11 PCIe MPS와 MRRS 및 전송 분할|이전 · MPS와 MRRS]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NVMe와 PCIe|NVMe와 PCIe 목차]]  ·  [[13 NVMe CQE와 Phase Tag 및 Status|다음 · CQE와 Phase Tag]]

> [!question] 링크에 대역폭이 남아도 전송을 멈추는 이유는?

## 전송할 일이 남았는데도 왜 링크가 빌까?

SSD가 호스트 메모리에서 Write 데이터를 가져오는 중이다. 링크 속도가 높아도 다음 MRd를 발행하지 못하는 이유가 여럿이다. 수신 측 버퍼를 사용할 권리인 **credit**, 응답을 연결할 **Tag**, 전송 오류에 대비해 패킷을 보관하는 **replay buffer**의 목적부터 나눈다.

### 수신 공간을 넘치지 않게 하는 credit

인접한 링크 상대는 어떤 종류의 패킷을 얼마나 받을 수 있는지 알린다. 전송 측은 필요한 자원을 계산해 차감하고, 반환 정보가 오면 다시 쓸 수 있다. 일반적인 PCIe 흐름 제어에서는 posted, non-posted, completion에 대해 헤더와 데이터 자원을 구분한다.

- MWr에는 posted 헤더와 데이터 여유가 필요하다.
- MRd 요청에는 non-posted 헤더 여유가 필요하다. 읽어 올 바이트를 지금 실어 보내지는 않는다.
- 돌아오는 CplD는 반대 방향 completion 자원을 사용한다.

송신자는 대기 중인 읽기 요청의 Tag도 마지막 응답을 회수하기 전에 재사용하면 안 된다. credit이 돌아왔어도 Tag가 없을 수 있고 그 반대도 가능하다.

### 전송 자체를 복구하는 replay

Gen3~5의 일반 링크에서 송신 측은 미확인 TLP를 보관한다. 수신 측은 sequence number와 LCRC를 검사한다. ACK는 앞쪽 여러 TLP의 수신을 함께 확인할 수 있다. NAK나 replay timer 만료는 미확인 TLP 재전송을 유발할 수 있다. 이 복구 범위는 인접 링크다. 성공적인 재전송이 가능하면 호스트가 NVMe 명령을 다시 제출하지 않아도 된다.

## 지연과 동시 요청으로 상한 계산하기

MRd 하나가 512바이트를 가져오고 Tag 재사용까지 평균 2 µs가 걸리는 단순 모형이다. 항상 모든 태그가 차 있고 다른 제약이 없을 때 `동시 요청 수 × 요청 크기 ÷ 체류 시간`으로 데이터율 상한을 추정한다.

```c
#include <assert.h>
#include <stdio.h>
int main(void) {
    unsigned bytes = 512, us = 2;
    unsigned a = 8u * bytes / us, b = 32u * bytes / us;
    assert(a == 2048 && b == 8192);
    printf("tag8=%u tag32=%u MB/s\n", a, b);
}
```

십진 단위로 `tag8=2048 tag32=8192 MB/s`다. 뒤 값은 Gen4 x4의 한 방향 인코딩 상한 약 7877 MB/s조차 넘는다. 두 번째 경우엔 링크와 패킷 오버헤드가 더 낮은 한도를 만들 수 있다.

Cosmos+ `set_auto_rx_dma`에서 `HOST_DMA_FIFO_CNT_REG_ADDR`를 읽으며 기다리는 것은 로컬 발행 큐의 여유다. 이것만 보고 PCIe credit 부족이라고 판정하지 않는다. [[07 Polling과 DMA 큐의 대기 조건]]의 head 변화와 PCIe IP의 credit, Tag, replay 관측을 시간축에서 비교한다.

## 스스로 확인하기

1. 링크 ACK가 왔으면 호스트 Write 데이터가 전원 손실 뒤에도 남는가?
2. fio QD32는 PCIe Tag 32개가 사용 중이라는 뜻인가?

> [!answer]- 해설
> 1. 링크 수신 확인은 NAND 기록이나 영속성 판정이 아니다.
> 2. 한 I/O가 여러 MRd를 만들 수 있다. 서로 다른 계층에서 세는 값이다.

## 출처와 읽을 곳

- [AMD/Xilinx · Understanding Performance of PCI Express Systems](https://docs.amd.com/api/khub/documents/4uw~7uS2eK5x7lKbNdxWlw/content) Flow Control과 읽기 왕복 지연을 본다.
- [Intel · AN 855 PCI Express High Performance](https://cdrdv2-public.intel.com/666287/an855-683504-666287.pdf#page=5) credit 갱신 및 태그 재사용 타이밍 그림을 본다.
- [AMD · PG054 Error Detection](https://docs.amd.com/r/en-US/pg054-7series-pcie/Error-Detection) LCRC, ACK/NAK와 replay timer 오류 처리를 확인한다.
- [Cosmos+ · host_lld.c](https://freshliver.github.io/ocp-fw/host__lld_8c_source.html) `set_auto_rx_dma`의 FIFO 조건을 대조한다.

개념으로 돌아가기 · [[NVMe]] · [[PCIe]]
