---
title: 15 Flush와 FUA 및 쓰기 영속성
aliases:
  - Flush와 FUA
  - 휘발성 캐시와 전원 손실
tags:
  - ssd
  - firmware
  - nvme
  - pcie
  - fua
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 15 Flush와 FUA 및 쓰기 영속성

[[14 MSI-X와 Polling 및 Interrupt Coalescing|이전 · MSI-X와 Polling]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NVMe와 PCIe|NVMe와 PCIe 목차]]  ·  [[16 PCIe AER와 NVMe Timeout 및 Reset|다음 · AER와 Reset]]

> [!question] 어느 쓰기까지 전원 복구 후 남아야 할까?

## Write 성공의 범위를 결정하는 세 질문

1. 휘발성 쓰기 캐시(VWC)가 존재하고 현재 활성화돼 있는가?
2. 이 Write에 FUA가 설정됐는가? 해당 namespace에 성공한 Flush가 있는가?
3. 저장장치에 실제로 도달한 것은 무엇이며, 전원 손실 뒤 호스트가 복구한 최신 데이터는 무엇인가?

애플리케이션의 write 반환, 파일시스템 동기화, NVMe CQE, 전원 복구 후 읽기는 관찰 위치가 다르다. 파일에 쓴 데이터가 아직 호스트 메모리에만 있다면 SSD 내부의 [[SSD 전력 손실 보호 원리|전력 손실 보호]]가 그 데이터까지 보호할 수는 없다.

## 네 쓰기와 한 Flush

VWC가 켜졌고 데이터 및 관련 메타데이터가 대상이라고 하자. 모든 작업은 서로 다른 블록을 사용하고 후속 덮어쓰기나 Deallocate는 없다. Flush는 시각 20에 NSID 1로 제출해 50에 성공한다. 60에 전원이 끊겼다고 가정한다.

| 쓰기 | NSID | 완료 | 설정 | 이 계약으로 복구를 요구할 근거 |
|---|---:|---:|---|---|
| A | 1 | 10 | 보통 | Flush 제출 전에 이미 완료 |
| B | 1 | 30 | 보통 | Flush 제출 뒤 완료, 이 Flush만으로는 미보장 |
| C | 2 | 12 | 보통 | 대상 namespace 밖 |
| D | 2 | 40 | FUA | 해당 쓰기 자체의 성공 조건 |

Flush가 완료될 때까지 끝난 모든 쓰기라고 생각하면 B에서 실수한다. 규격이 포함을 요구하는 기준은 **제출 이전에 완료된 대상 명령**이다. 컨트롤러가 추가 데이터까지 반영하는 것은 가능하다. FUA는 그 Write에 대한 조건이다. D의 성공이 C의 보존까지 보장하지 않는다.

## 소스 검토에서 멈춰야 할 선

Cosmos+ `nvme_io_cmd.c`에서 `IO_NVM_FLUSH` 분기는 완료 정보를 구성하고 `set_auto_nvme_cpl`을 호출한다. Write 처리의 FUA 출력 코드는 주석으로 보인다. 이 함수 안에서는 데이터와 복구용 매핑이 언제 비휘발성 상태에 도달했는지 확인되지 않는다. VWC 보고값과 실제 캐시 정책, 하드웨어 동작, 복구 시험 없이 이 코드만으로 준수나 위반을 단정할 수 없다.

## 필수 검증 집합 만들기

```c
#include <assert.h>
#include <stdio.h>
struct write_case { unsigned ns, done, fua; };
int main(void) {
    struct write_case w[] = {{1,10,0},{1,30,0},{2,12,0},{2,40,1}};
    unsigned mask = 0;
    for (unsigned i = 0; i < 4; ++i) {
        if (w[i].fua || (w[i].ns == 1 && w[i].done < 20))
            mask |= 1u << i;
    }
    assert(mask == 9);
    printf("required=%#x\n", mask);
}
```

`required=0x9`는 A와 D를 표시한다. 모든 완료가 성공했고 시각 60 이전이라는 고정 조건이다. 복구 로그에서는 주소별 세대, 패턴과 체크섬을 함께 확인한다. B와 C까지 살아남은 한 번의 결과는 더 강한 보장의 증거로 충분하지 않다.

## 스스로 확인하기

1. B를 반드시 포함하려면 다음 Flush를 언제 제출할까?
2. `direct=1`이면 Write의 FUA가 항상 설정될까?

> [!answer]- 해설
> 1. B의 성공을 확인한 뒤 NSID 1에 제출하고 그 Flush의 성공까지 확인한다.
> 2. 호스트 캐시 우회와 장치의 영속성 요구는 다른 설정이다. 실제 명령 전개를 확인한다.

## 출처와 읽을 곳

- [NVM Express · Base 2.3](https://nvmexpress.org/wp-content/uploads/NVM-Express-Base-Specification-Revision-2.3-2025.08.01-Ratified.pdf) 7.2절 Flush와 Identify Controller의 VWC, Volatile Write Cache 기능을 읽는다.
- [NVM Express · NVM Command Set 1.2](https://nvmexpress.org/wp-content/uploads/NVM-Express-NVM-Command-Set-Specification-Revision-1.2-2025.08.01-Ratified.pdf) Write 명령 CDW12의 FUA 조건을 확인한다.
- [Cosmos+ · nvme_io_cmd.c](https://freshliver.github.io/ocp-fw/nvme__io__cmd_8c_source.html) 111~123행과 143~148행에서 보이는 처리 범위를 구별한다.
- [Cosmos+ · host_lld.c](https://freshliver.github.io/ocp-fw/host__lld_8c_source.html) `set_auto_nvme_cpl`에서 완료 전달 경로를 확인한다.

개념으로 돌아가기 · [[NVMe]] · [[PCIe]]
