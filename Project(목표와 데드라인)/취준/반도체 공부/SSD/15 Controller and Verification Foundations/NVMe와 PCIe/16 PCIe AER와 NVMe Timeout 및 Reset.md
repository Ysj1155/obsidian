---
title: 16 PCIe AER와 NVMe Timeout 및 Reset
aliases:
  - AER와 Reset
  - 오류 보고와 시간 초과 복구
tags:
  - ssd
  - firmware
  - nvme
  - pcie
  - aer
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 16 PCIe AER와 NVMe Timeout 및 Reset

[[15 Flush와 FUA 및 쓰기 영속성|이전 · Flush와 FUA]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NVMe와 PCIe|NVMe와 PCIe 목차]]  ·  [[17 PCIe ASPM과 NVMe APST|다음 · ASPM과 APST]]

> [!question] 타임아웃 뒤 쓰기가 실행됐는지 판정할 수 있을까?

## 로그의 AER부터 번역하기

| 약어 | 어디서 발견했나 | 실제 의미 |
|---|---|---|
| PCIe AER | Root Port나 PCIe 오류 로그 | Advanced Error Reporting. 링크 및 트랜잭션 관련 오류 보고 기능 |
| NVMe AER | 관리 SQ와 관리 CQ | Asynchronous Event Request. 호스트가 미리 제출하고 사건이 생길 때 완료로 통지받는 명령 |

PCIe AER에서 correctable은 해당 오류를 하드웨어가 복구한 경우다. uncorrectable은 non-fatal과 fatal로 나뉘며 복구 범위가 달라진다. 오류가 기록됐다는 사실과 특정 I/O가 실패했다는 인과관계는 구분한다. 반면 NVMe 비동기 사건 알림은 평소 오랫동안 미완료로 남을 수 있다. 일반 Read의 시간 제한을 그대로 적용하면 안 된다.

## 같은 타임아웃에서 가능한 세 경로

SQ 2의 CID 42에 대한 Write를 제출하고 호스트가 정한 기한이 지났다. 타임아웃은 호스트가 제때 결과를 확인하지 못했다는 사실이다. 다음 세 가능성을 나눠 본다.

1. SSD가 명령을 못 가져갔다. SQ 공개, 링크 상태와 DMA 오류를 확인한다.
2. 명령은 실행됐지만 완료가 게시되지 않았다. 장치 쪽 슬롯, 전송, 내부 대기와 CQ 여유를 확인한다.
3. CQE는 있지만 호스트가 발견하지 못했다. 해당 CQ의 head와 phase, 벡터 설정과 폴링 기록을 확인한다.

Linux `nvme_timeout`에는 완료를 다시 찾아 회수한 경우와 Abort를 시도하거나 컨트롤러를 비활성화하는 분기가 있다. 모든 시간 초과가 같은 순서로 리셋까지 가는 것은 아니다. Abort 명령 자체의 응답과 원래 Write의 결과도 별도로 읽는다.

## 리셋 전후의 같은 CID

Cosmos+ `dev_irq_handler`는 링크가 내려가면 RESET 상태를 기록하고 `nvme_main`이 상태에 따라 큐와 준비 상태를 정리한다. 큐를 새로 만들면 같은 SQID와 CID가 다시 나타날 수 있다. 아래 세대 번호는 추적기가 붙인 값이다. 표준 CQE에 세대 필드가 있다고 가정하지 않는다.

```c
#include <assert.h>
#include <stdio.h>
struct key { unsigned epoch, sq, cid; };
static int same(struct key a, struct key b) {
    return a.epoch == b.epoch && a.sq == b.sq && a.cid == b.cid;
}
int main(void) {
    struct key old = {4,2,42}, fresh = {5,2,42};
    assert(!same(old,fresh) && same(old,old));
    printf("same_numbers=%d same_request=%d\n",
           old.sq == fresh.sq && old.cid == fresh.cid, same(old,fresh));
}
```

`same_numbers=1 same_request=0`이다. 추적기의 구별과 하드웨어의 안전한 중단은 별개다. 이전 DMA가 새 버퍼에 쓰지 못하도록 해야 한다. [[Durable Request Replay]]처럼 응답이 사라지고 효과만 남을 수 있는 경우에는 재시도 정책과 복구 후 데이터 세대가 중요하다.

## 스스로 확인하기

1. 타임아웃 직후 새 phase의 성공 CQE를 발견했다. 무엇을 먼저 연결할까?
2. 같은 LBA에 새 쓰기 B가 이미 끝났는데 과거의 A를 무조건 재전송하면?

> [!answer]- 해설
> 1. 같은 큐 세대의 SQID와 CID인지, 언제 호스트가 읽었는지 본다. 발견 시각만으로 실제 게시 시각은 알 수 없다.
> 2. B를 오래된 A로 덮을 수 있다. 순서와 이미 반영된 결과를 확인한 뒤 복구해야 한다.

## 출처와 읽을 곳

- [Linux · PCIe AER](https://docs.kernel.org/PCI/pcieaer-howto.html) PCIe 오류 분류와 복구 처리 범위를 읽는다.
- [NVM Express · Base 2.3](https://nvmexpress.org/wp-content/uploads/NVM-Express-Base-Specification-Revision-2.3-2025.08.01-Ratified.pdf) Asynchronous Event Request와 Abort의 완료 의미를 구분한다.
- [Linux v6.16 · host/pci.c](https://raw.githubusercontent.com/torvalds/linux/v6.16/drivers/nvme/host/pci.c) `nvme_timeout`의 completion polled, aborting 분기를 비교한다.
- [Cosmos+ · host_lld.c](https://freshliver.github.io/ocp-fw/host__lld_8c_source.html) 링크 변화 분기를 확인한다.
- [Cosmos+ · nvme_main.c](https://freshliver.github.io/ocp-fw/nvme__main_8c_source.html) RESET과 WAIT_RESET의 전이를 구분한다.

개념으로 돌아가기 · [[NVMe]] · [[PCIe]]
