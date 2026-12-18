---
title: 05 DMA와 4 KiB 데이터 이동
aliases:
  - DMA
  - 직접 메모리 접근
tags:
  - ssd
  - firmware
  - computer-architecture
  - dma
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 05 DMA와 4 KiB 데이터 이동

[[04 Cache와 FTL 데이터 버퍼|이전 · Cache]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#컴퓨터 구조|컴퓨터 구조 목차]]  ·  [[06 Interrupt와 컨트롤러 상태 전이|다음 · Interrupt]]

> [!question] 호스트가 Write를 보냈는데 왜 SSD 코드는 Rx라고 할까?

## 같은 전송을 양쪽에서 부르는 이름

호스트 애플리케이션이 SSD에 4096바이트를 쓴다. 이때 데이터는 호스트 메모리에서 SSD 쪽으로 들어온다. 호스트의 Write가 컨트롤러 입장에서는 수신(Rx)이 되는 이유다. 호스트가 Read를 보냈다면 SSD는 반대로 데이터를 송신(Tx)한다.

**DMA(Direct Memory Access)**에서는 코어가 전송 조건을 설정하고 하드웨어 엔진이 데이터 이동을 수행한다. 코어는 주소와 길이, 방향, 사용할 버퍼를 정하고 결과를 확인하는 일을 맡는다. 따라서 큰 데이터를 CPU 명령으로 일일이 복사하는 비용은 줄어들지만 큐가 꽉 차거나 버퍼가 부족하면 코어가 기다릴 수 있다.

## 실제 함수 두 개를 붙여 읽기

Cosmos+의 `IssueNvmeDmaReq`가 받는 `reqSlotTag`는 내부 요청 풀의 인덱스다. 이 인덱스로 찾은 요청에서 `nvmeCmdSlotTag`를 다시 꺼낸다. 이 값은 원래 NVMe 명령을 가리킨다. 한 명령이 여러 조각으로 분리되어도 어느 명령의 몇 번째 블록인지 식별할 필요가 있다.

| 코드에서 찾을 값 | 역할 | 예시 |
|---|---|---|
| `nvmeCmdSlotTag` | 원래 명령을 찾는 키 | 3 |
| `nvmeDmaInfo.startIndex` | 명령 내 전송 시작 블록 | 0 |
| `GenerateDataBufAddr(reqSlotTag)` | SSD 쪽 데이터 버퍼 시작 위치 | `0x10002000` |
| `nvmeDmaInfo.numOfNvmeBlock` | 이번 조각에서 반복할 블록 수 | 1 |

Rx 경로의 반복문은 `set_auto_rx_dma`에 명령 슬롯, 블록 인덱스, 장치 쪽 주소, 자동 완료 설정을 넘긴다. 호출이 끝날 때마다 인덱스를 1 늘리고 장치 주소에는 `BYTES_PER_NVME_BLOCK`을 더한다. 반복 뒤에는 큐의 tail과 넘침 카운터를 요청에 적는다. 원형 큐가 돌아 같은 번호에 이르더라도 어느 바퀴의 작업인지 구분할 단서다.

`set_auto_rx_dma` 안에서는 큐 여유를 살피고 DMA 명령 필드를 구성해 MMIO로 쓴다. 여기서 장치 주소는 SSD 쪽 목적지다. 호스트의 가상 주소, NVMe 명령의 호스트 데이터 위치 정보, SSD 내부 버퍼 주소, NAND 물리 페이지 주소를 같은 숫자로 바꿔 쓸 수 없다.

## 4 KiB에서 8 KiB로 늘리면

한 전송 단위를 4096바이트로 가정하고 같은 명령에서 두 블록을 연속으로 받는다. SSD나 네임스페이스마다 논리 블록 크기는 달라질 수 있다.

```c
#include <assert.h>
#include <stdio.h>

int main(void) {
    unsigned slot = 3, block = 0, addr = 0x10002000u;
    for (unsigned n = 0; n < 2; ++n) {
        printf("slot=%u block=%u dst=%#x\n", slot, block, addr);
        ++block;
        addr += 4096u;
    }
    assert(addr == 0x10004000u && block == 2);
}
```

출력의 목적지는 `0x10002000`과 `0x10003000`이다. 마지막 `0x10004000`은 전송 범위 바로 다음 주소다. 주소 증가를 빠뜨리면 두 번째 블록이 첫 번째 블록을 덮어쓸 수 있다. 검증할 때 두 블록에 서로 다른 패턴을 넣으면 이런 잘못을 찾기 쉽다.

## 완료를 네 가지로 기록하기

- **발행**은 엔진이 처리할 일을 등록한 시점이다.
- **수신 완료**는 SSD 쪽 버퍼로 옮기는 일이 끝난 시점이다. CPU가 읽기 전에 필요한 동기화도 확인한다.
- **호스트 명령 완료**는 호스트가 완료 큐에서 해당 명령의 결과를 확인할 수 있는 사건이다.
- **내구성 확보**는 요구된 전원 손실 조건에서도 데이터를 복구할 수 있는 상태다.

이 목록은 시간 순서를 고정한 것이 아니다. 자동 완료 플래그 하나에서 전원 손실 보호 정책까지 추론할 수 없다. [[01 Pointer와 요청 객체의 수명]]에서 본 마지막 사용자에 NAND 엔진도 포함될 수 있다.

## 스스로 확인하기

1. 12 KiB 명령 중 마지막 한 블록만 처리한다. 0부터 세면 명령 내 인덱스는 몇인가?
2. 수신이 끝났고 NAND 엔진이 그 버퍼를 읽는 중이다. 재할당해도 될까?

> [!answer]- 해설
> 1. 4 KiB 단위라면 인덱스 2다. 그 조각의 SSD 버퍼 주소는 별도로 구한다.
> 2. 아직 읽는 주체가 있으므로 재할당하면 이전 요청에 새 데이터가 섞일 수 있다.

## 출처와 읽을 곳

- [Cosmos+ · request_transform.c](https://freshliver.github.io/ocp-fw/request__transform_8c_source.html) `IssueNvmeDmaReq` 878행부터 Rx와 Tx 반복문을 비교한다.
- [Cosmos+ · host_lld.c](https://freshliver.github.io/ocp-fw/host__lld_8c_source.html) `set_auto_rx_dma`의 방향, 주소, 명령 슬롯과 FIFO 쓰기를 따라간다.
- [Linux · Dynamic DMA mapping Guide](https://docs.kernel.org/core-api/dma-api-howto.html) CPU 주소와 장치 주소가 달라지는 이유를 설명한다. 호스트 OS 관점의 자료다.
- [SPDK · Submitting I/O to an NVMe Device](https://spdk.io/doc/nvme_spec.html) 호스트에서 제출한 명령과 데이터 이동을 대조한다.

[학습 주제의 출발점](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63) · 구현 사례는 연구용 Cosmos+ OpenSSD 기준이다. C11 예제는 PC에서 원리를 확인하는 독립 모형이다.
