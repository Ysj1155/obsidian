---
title: 17 PCIe ASPM과 NVMe APST
aliases:
  - ASPM과 APST
  - 링크와 컨트롤러 전력 관리
tags:
  - ssd
  - firmware
  - nvme
  - pcie
  - apst
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 17 PCIe ASPM과 NVMe APST

[[16 PCIe AER와 NVMe Timeout 및 Reset|이전 · AER와 Reset]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NVMe와 PCIe|NVMe와 PCIe 목차]]

> [!question] 유휴 후 첫 요청만 늦으면 어떤 가설을 나눌까?

## 같은 유휴 시간에 두 상태 기계가 움직인다

1초 동안 요청을 멈췄다가 4 KiB를 한 번 읽는다. 첫 요청이 바로 다음 읽기보다 늦었다. SSD가 잠들었다고 표현하기 전에 링크와 컨트롤러를 분리한다.

| 관점 | PCIe ASPM | NVMe APST |
|---|---|---|
| 관리 대상 | 인접 포트 사이의 링크 | NVMe 컨트롤러의 전력 상태 |
| 이름 | Active State Power Management | Autonomous Power State Transition |
| 예시 | L0s, L1 및 지원되는 L1 하위 상태 | PS0, PS1 등 장치가 보고한 상태 |
| 확인할 정보 | 양 끝의 지원 범위와 활성화 설정, 실제 전이 | APSTA, 전력 상태 설명자, APST 설정 및 실제 전이 |

PCIe L1과 NVMe PS1의 숫자에는 대응 관계가 없다. 링크가 먼저 깨어나야 doorbell이 전달될 수 있고 컨트롤러도 명령을 처리할 수 있는 상태로 돌아와야 한다. 경우에 따라 지연이 겹치므로 각 설명서의 최대 시간을 무조건 더하지 않는다.

## 컨트롤러와 호스트가 나누는 일

Identify Controller의 전력 상태 설명자에는 동작 가능 여부, 진입 지연 ENLAT, 이탈 지연 EXLAT 같은 정보가 있다. 비동작 상태에선 I/O를 처리할 수 있는 상태로 돌아오는 절차가 필요하다. APST는 지원 장치에서 유휴 조건에 따른 자동 전이 정책을 구성한다. Linux `nvme_configure_apst`는 호스트 측에서 지연 허용치와 보고된 상태를 보고 정책을 설정하는 구체적인 사례다.

실제 SSD에서는 설정을 받는 컨트롤러와 전력 관리 로직이 전환을 수행한다. 진행 중인 요청을 놓치지 않는지, 복귀 뒤 큐 상태를 유지하는지는 검증 대상이다. Cosmos+의 링크 down 처리나 RESET 분기를 APST 구현으로 읽지 않는다. 정상적인 절전 복귀와 장치 재초기화는 다른 경로다.

## 기존 측정으로 검증 가설 세우기

외장 SSD라면 우선 [[SSD Host Device Path]]를 확인한다. USB 브리지, 호스트의 절전, OS 캐시와 스케줄링도 첫 요청에 영향을 준다. 네이티브 PCIe에서 얻은 자료와 섞지 않는다. 한 조건에서 같은 크기와 QD로 유휴 구간 직후의 첫 요청과 이어지는 요청의 차이를 여러 번 비교한다. 아래 숫자는 실제 프로젝트 결과가 아니다.

단위는 µs다. 각 쌍에서 첫 요청에서 두 번째 요청을 빼고 편차를 확인한다.

```c
#include <assert.h>
#include <stdio.h>
int main(void) {
    int first[] = {320, 340, 550}, next[] = {80, 90, 85};
    int sum = 0;
    for (unsigned i = 0; i < 3; ++i) {
        int gap = first[i] - next[i];
        printf("gap=%d\n", gap);
        sum += gap;
    }
    assert(sum == 955);
    printf("mean_gap=%.1f\n", sum / 3.0);
}
```

차이는 240, 250, 465이고 평균은 318.3 µs다. 세 번째 쌍만 크게 다르다. 이 값은 두 요청의 관측 차이다. 동일 주소를 읽어 두 번째에 캐시 적중이 늘었는지, 첫 요청 시 CPU가 깨어났는지, 유휴 시간별로 분포가 달라지는지 검토한다. 세 표본으로 p99나 장치의 EXLAT를 추정하지 않는다.

## 스스로 확인하기

1. ASPM이 꺼져 있으면 NVMe APST도 꺼져 있을까?
2. APST가 켜진 사실만으로 특정 요청이 저전력 상태에서 출발했다고 말할 수 있을까?

> [!answer]- 해설
> 1. 두 기능의 대상과 설정이 다르다. 독립적으로 확인한다.
> 2. 유휴 조건과 실제 전이 증거가 필요하다. 설정값, 시간대가 맞는 추적 자료, 재현되는 지연 분포를 구분한다.

## 출처와 읽을 곳

- [Linux · ASPM과 링크 상태](https://wireless.docs.kernel.org/en/latest/en/users/documentation/aspm.html) 링크 양단의 capability와 control을 비교한다.
- [NVM Express · Base 2.3](https://nvmexpress.org/wp-content/uploads/NVM-Express-Base-Specification-Revision-2.3-2025.08.01-Ratified.pdf) Power State Descriptor와 Autonomous Power State Transition 기능을 읽는다.
- [Linux v6.16 · host/core.c](https://raw.githubusercontent.com/torvalds/linux/v6.16/drivers/nvme/host/core.c) `nvme_configure_apst`에서 호스트가 정책을 조립하는 부분을 본다.
- [Cosmos+ · host_lld.c](https://freshliver.github.io/ocp-fw/host__lld_8c_source.html) 링크 단절과 정상 절전을 구분하기 위한 비교 코드다.

개념으로 돌아가기 · [[NVMe]] · [[PCIe]]
