---
title: 07 Polling과 DMA 큐의 대기 조건
aliases:
  - Polling
  - 폴링과 대기 조건
tags:
  - ssd
  - firmware
  - computer-architecture
  - polling
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 07 Polling과 DMA 큐의 대기 조건

[[06 Interrupt와 컨트롤러 상태 전이|이전 · Interrupt]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#컴퓨터 구조|컴퓨터 구조 목차]]  ·  [[08 Memory Barrier와 명령 공개 순서|다음 · Memory Barrier]]

> [!question] DMA 큐에 한 칸 남았을 때 왜 새 명령을 못 넣을까?

## 기다리는 조건에 이름 붙이기

**폴링**은 소프트웨어가 상태를 직접 읽어 조건이 만족되었는지 반복해서 확인하는 방식이다. 한 번 확인하고 다른 일을 하다가 돌아올 수도 있고, 한 곳에서 조건이 바뀔 때까지 계속 읽을 수도 있다. 뒤의 방식을 busy-wait라고 한다.

Cosmos+ 코드에서는 둘을 모두 찾아볼 수 있다. `nvme_main.c`의 RUNNING 경로에서는 `get_nvme_cmd`를 호출해 새 명령이 유효한지 본다. `host_lld.c`의 `set_auto_rx_dma` 안에서는 FIFO에 공간이 생길 때까지 같은 상태 레지스터를 읽는 `while`이 나온다. 첫 질문은 “일이 들어왔는가?”, 두 번째 질문은 “새 일을 더 넣어도 되는가?”다.

## 한 칸을 비워 두는 원형 큐

이 함수에서 `fifoTail.autoDmaRx`는 소프트웨어가 발행하며 전진시키는 쪽이고 `fifoHead.autoDmaRx`는 하드웨어에서 읽어 오는 쪽이다. 자료마다 head와 tail을 반대로 부르기도 하므로 먼저 누가 값을 쓰는지 찾는다.

인덱스가 0부터 255까지 순환할 때 다음 위치는 `(tail + 1) % 256`이다. 이 값이 head와 같으면 더 넣지 않고 기다린다. 왜 지금 쓸 수 있는 한 칸을 양보할까? 가득 채워서 tail이 head를 따라잡으면 빈 상태와 같은 두 번호가 되기 때문이다. 별도의 full 표시 없이 한 칸을 예약하면 이 규칙으로 최대 255개를 구분할 수 있다. 이 한도는 그 카운터 규칙의 결과이며, 호스트 [[Queue Depth]]나 내부의 모든 큐 깊이를 뜻하지 않는다.

| head | tail | 다음 tail | 해석 |
|---:|---:|---:|---|
| 0 | 255 | 0 | 발행 대기 |
| 1 | 255 | 0 | 하나 발행 가능 |
| 1 | 0 | 1 | 한 바퀴를 돌아 다시 대기 |
| 1 | 1 | 2 | 이 단순 모형에서는 비어 있음 |

대기 루프가 끝났다는 말은 한 건을 더 등록할 수 있다는 뜻이다. 앞선 모든 데이터가 전송되었다는 뜻으로 쓰면 버퍼를 일찍 반납하게 된다. 이 차이를 [[02 Valid Ready Handshake와 Backpressure]]의 수락 조건에 대입해 보자.

## 움직이는 큐와 멈춘 큐 비교

세 번까지만 확인하는 작은 모형이다. 실제 함수의 해당 while에는 이 제한이 없다.

```c
#include <assert.h>
#include <stdio.h>

static int wait_space(unsigned tail, const unsigned head[3]) {
    for (int i = 0; i < 3; ++i)
        if ((tail + 1u) % 256u != head[i])
            return i + 1;
    return -1;
}

int main(void) {
    const unsigned moving[] = {0, 0, 1}, stuck[] = {0, 0, 0};
    int a = wait_space(255, moving), b = wait_space(255, stuck);
    assert(a == 3 && b == -1);
    printf("moving=%d stuck=%d\n", a, b);
}
```

`moving=3 stuck=-1`이다. 실제 시스템에서 세 번 읽는 시간을 고정된 마이크로초로 환산할 수는 없다. 시간 제한을 설계할 때는 진행 가능한 타이머, 정상 최대 대기 시간, 리셋 진입 조건, 실패 시 요청과 버퍼의 처리까지 정해야 한다. 시간이 다 됐다고 하드웨어 접근이 멎지는 않는다.

## 인터럽트와 선택하는 기준

매 10 µs마다 확인하고 다음 확인까지 다른 지연이 없다고 하자. 직후에 도착한 작업은 거의 10 µs를 기다린다. 도착 시점이 주기 안에서 균등하면 평균 대기는 약 5 µs다. 자주 확인할수록 감지 지연을 줄일 수 있지만 코어 시간과 버스 접근을 소비한다. 인터럽트에도 전달과 처리기 진입 비용이 있다. 같은 장치에서 드문 링크 변화는 인터럽트로, 자주 바뀌는 큐 여유는 폴링으로 확인할 수 있다.

## 스스로 확인하기

1. head가 30이고 tail이 29일 때 하나 더 발행할 수 있는가?
2. 진행이 멈췄다는 보고에 head 하나만 기록하면 무엇을 놓칠까?

> [!answer]- 해설
> 1. 다음 tail이 30이므로 기다려야 한다.
> 2. 공간 부족 여부, 기다린 시간, 인덱스가 한 바퀴 돌았는지, 장치가 리셋 중인지 놓칠 수 있다. 시간별 head와 tail, 회전 수, 장치 상태를 함께 본다.

## 출처와 읽을 곳

- [Cosmos+ · host_lld.c](https://freshliver.github.io/ocp-fw/host__lld_8c_source.html) `set_auto_rx_dma` 427~429행과 발행 뒤 tail 증가를 읽는다.
- [Cosmos+ · nvme_main.c](https://freshliver.github.io/ocp-fw/nvme__main_8c_source.html) RUNNING에서 명령 유무를 확인하는 부분과 비교한다.
- [Linux · Circular Buffers](https://docs.kernel.org/core-api/circular-buffers.html) 한 칸을 비우는 규칙을 참고한다. Linux 예시는 생산자가 head를 갱신한다.

[학습 주제의 출발점](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63) · 구현 사례는 연구용 Cosmos+ OpenSSD 기준이다. C11 예제는 PC에서 원리를 확인하는 독립 모형이다.
