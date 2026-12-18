---
title: 01 PCIe Link Training과 LTSSM
aliases:
  - Link Training
  - 링크 훈련과 협상
tags:
  - ssd
  - firmware
  - nvme
  - pcie
  - ltssm
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 01 PCIe Link Training과 LTSSM

[[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NVMe와 PCIe|NVMe와 PCIe 목차]]  ·  [[02 PCIe BAR와 Bus Master 및 DMA 주소|다음 · BAR와 Bus Master]]

> [!question] 링크가 올라왔는데 왜 NVMe 명령을 못 보낼까?

## 케이블이 연결된 것과 요청을 받을 수 있는 것

로컬 PCIe SSD가 부팅되는 동안 호스트가 기다리는 사건은 여러 개다. 물리 링크가 통신 가능한 상태에 도달하고, PCIe 함수가 발견되고, NVMe 컨트롤러가 관리 명령을 받을 준비를 마쳐야 한다. “SSD가 안 보인다”는 증상을 이 순서로 나누면 어디까지 확인했는지 말할 수 있다.

### LTSSM을 파형처럼 읽기

Link Training and Status State Machine은 양쪽 포트의 링크 제어 로직이 진행시키는 상태 기계다. Gen3~5 링크의 개념 경로를 간추리면 다음과 같다. 실제 캡처에서는 상태가 반복되거나 하위 상태가 끼어든다.

| 상태 | 해결할 문제 | 이 단계에서 멈추면 먼저 확인할 것 |
|---|---|---|
| Detect | 반대편 수신기가 연결되었는가 | 전원, 리셋 해제, 연결 상태 |
| Polling | 훈련 시퀀스를 주고받고 동기화할 수 있는가 | 신호와 클록, 훈련 기록 |
| Configuration | 어떤 lane들을 하나의 링크로 사용할까 | 협상 폭, 비활성 lane |
| L0 | 정상 패킷 전송이 가능한가 | 실제 속도와 폭, 오류 카운터 |
| Recovery | 동기화 복구 또는 속도 변경이 필요한가 | 목표 속도, equalization과 재시도 이력 |

고속 신호가 기판을 통과하면 앞 비트의 영향이 다음 비트 판정에 남을 수 있다. Equalization은 송신 파형과 수신 보상을 조절해 판정 여유를 확보하는 과정이다. 초기 속도에서 더 높은 속도로 올라가는 정상 경로에도 Recovery가 등장하므로 한 번 관찰됐다는 사실만으로 신호 불량이라고 판정하지 않는다.

## 펌웨어가 실제로 보는 것

Cosmos+ `dev_irq_handler`의 `pcieLink`는 링크 관련 사건의 표시다. 여기서 `PCIE_STATUS_REG_ADDR`를 추가로 읽어 `pcieLinkUp`이 0이면 NVMe 작업 상태를 RESET으로 바꾼다. 링크 훈련 자체와 코어의 사건 처리는 다른 곳에서 일어난다. `pcieLinkUp` 한 비트에는 거쳐 온 상태 이력과 실패한 lane 번호가 담기지 않는다.

## 같은 상한을 만드는 두 링크

Gen3~5의 한 방향에 128/130 인코딩 효율만 적용한다. 전송률은 lane당 GT/s, 결과는 십진 GB/s다.

```c
#include <assert.h>
#include <stdio.h>
static double limit(unsigned gt, unsigned width) {
    return gt * width * 128.0 / 130.0 / 8.0;
}

int main(void) {
    double a = limit(8, 4), b = limit(16, 2);
    assert(a == b);
    printf("Gen3x4=%.3f Gen4x2=%.3f\n", a, b);
}
```

둘 다 `3.938`이다. 여기서 더 빠른 제품을 고를 수는 없다. `LnkCap`과 `LnkSta`를 endpoint와 상위 포트 양쪽에서 비교하고 공유 upstream 병목도 별도로 본다. USB 외장 SSD에서는 PC가 USB 브리지 뒤의 내부 링크 상태를 직접 보지 못할 수 있다.

## 스스로 확인하기

1. L0에 도달했는데 관리 명령을 보낼 수 없다. 다음 두 관찰은?
2. Gen4 x4 지원 제품에서 3.5 GB/s를 측정했다. x2 협상으로 확정할 수 있나?

> [!answer]- 해설
> 1. PCIe 함수와 BAR 자원이 보이는지, NVMe 활성화 뒤 CSTS.RDY가 올라오는지 나눠 본다.
> 2. 아니다. 같은 처리량에 맞는 링크 조합과 다른 병목이 여러 개다.

## 출처와 읽을 곳

- [PCI-SIG · Seamless Transition to PCIe 5.0](https://pcisig.com/sites/default/files/files/PCI-SIG-Seamless_Transition_to_PCIe_5.0_in_System_Implementations_FINAL.pdf) Gen별 전송률과 equalization 조건을 비교한다.
- [AMD · PG213 Configuration Status Interface](https://docs.amd.com/r/en-US/pcie4_uscale_plus/Configuration-Status-Interface?contentId=JLIH4SeeTE1hNaxGnF_laQ) IP가 소프트웨어나 계측 회로에 노출할 수 있는 링크 상태의 사례다.
- [Cosmos+ · host_lld.c](https://freshliver.github.io/ocp-fw/host__lld_8c_source.html) `dev_irq_handler` 95~103행의 사건과 현재 상태 읽기를 구분한다.
- [Linux · ASPM과 링크 상태](https://wireless.docs.kernel.org/en/latest/en/users/documentation/aspm.html) LnkCap과 LnkSta 출력 예시를 본다.

개념으로 돌아가기 · [[NVMe]] · [[PCIe]]
