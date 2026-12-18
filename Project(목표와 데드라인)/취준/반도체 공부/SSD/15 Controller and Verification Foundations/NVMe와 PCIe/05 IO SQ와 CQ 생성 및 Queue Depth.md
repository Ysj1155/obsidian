---
title: 05 IO SQ와 CQ 생성 및 Queue Depth
aliases:
  - SQ와 CQ
  - 입출력 큐 생성과 깊이
tags:
  - ssd
  - firmware
  - nvme
  - pcie
  - queue-pair
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 05 IO SQ와 CQ 생성 및 Queue Depth

[[04 Identify와 Namespace 및 LBA Format|이전 · Identify]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NVMe와 PCIe|NVMe와 PCIe 목차]]  ·  [[06 NVMe SQE와 Read Write 명령 해독|다음 · SQE]]

> [!question] SQ 2번을 CQ 1번에 연결하면 완료를 어떻게 찾을까?

## 생성할 큐의 수와 각 큐의 크기

호스트가 I/O SQ 4개, CQ 2개를 요청했다. Number of Queues 기능의 NSQR과 NCQR에는 각각 3과 1을 기록한다. 완료 결과의 NSQA, NCQA에서 실제 할당된 수를 읽는다. 관리 큐 쌍은 이 I/O 개수에서 제외한다. 모두 할당받았어도 개별 큐의 주소와 인터럽트 연결은 아직 등록하지 않았다.

이번에는 SQ 하나를 8칸으로 만든다. Create I/O SQ의 QSIZE는 7이다. 7이라는 값이 같아도 “큐 8개”와 “큐 하나에 8칸”은 다르다. CAP.MQES는 개별 I/O 큐의 최대 엔트리 수를 0 기반으로 나타낸다.

## CQ를 먼저 만드는 이유

SQ 1과 SQ 2가 CQ 1을 공유한다. 각 SQ에서 CID 42를 하나씩 사용할 수 있다. 같은 SQ에서 동시에 진행 중인 두 명령에 같은 CID를 부여해서는 안 된다.

| 순서 | 관리 명령에 넣는 정보 | 컨트롤러가 기억할 것 |
|---|---|---|
| 1 | Create I/O CQ 1, QSIZE=7, IEN=1, IV=3 | CQ 주소, 8칸, 알림 벡터 3 |
| 2 | Create I/O SQ 1, CQID=1 | SQ 1의 완료는 CQ 1로 |
| 3 | Create I/O SQ 2, CQID=1 | SQ 2의 완료도 CQ 1로 |

벡터 3과 이 구성을 지원한다고 가정했다. 삭제는 의존성을 반대로 푼다. 해당 CQ를 참조하는 SQ부터 정리한다. 큐 메모리는 장치가 더 이상 참조하지 않는다는 보장이 생긴 뒤 반납한다.

## Cosmos+에서 변수 이름보다 대입식을 읽기

`handle_create_io_sq`는 `sqInfo11.CQID`를 `ioSqStatus->cqVector`에 넣는다. 이름에 vector가 있지만 여기 들어간 값은 CQ 번호다. 반면 `ioCqStatus->irqVector`에는 `cqInfo11.IV`가 들어간다. 큐 ID와 크기를 제한하는 ASSERT도 이 구현의 제약으로 읽는다.

## 8칸이면 항상 미완료 8건인가?

호스트가 아는 SQ head가 3, tail이 1이다. 한 칸을 남기는 SQ에서 현재 미소비 엔트리와 추가로 공개할 수 있는 수를 센다.

```c
#include <assert.h>
#include <stdio.h>
int main(void) {
    unsigned n = 8, head = 3, tail = 1;
    unsigned used = (tail + n - head) % n;
    unsigned room = n - 1u - used;
    assert(used == 6 && room == 1);
    printf("unconsumed=%u room=%u\n", used, room);
}
```

`unconsumed=6 room=1`이다. 이미 가져가 실행 중인 요청은 여기서 세지 않았다. SQHD로 얻은 소비 위치가 최신이 아닐 수도 있다. 이 계산으로 [[fio]]의 실제 [[Queue Depth]]나 NAND 동시 실행 수를 구할 수 없다.

## 스스로 확인하기

1. CQ 1에서 CID 42가 보였다. 요청을 찾기 위해 더 필요한 것은?
2. CQ 1을 읽는 CPU가 오래 멈추면 어떤 요청들이 영향받을까?

> [!answer]- 해설
> 1. 같은 CQ를 공유하는 SQ를 구별할 SQID가 필요하다.
> 2. 빈 CQ 슬롯이 고갈되면 연결된 여러 SQ의 완료 게시가 밀릴 수 있다.

## 출처와 읽을 곳

- [NVM Express · Base 2.3](https://nvmexpress.org/wp-content/uploads/NVM-Express-Base-Specification-Revision-2.3-2025.08.01-Ratified.pdf) Number of Queues, Create 및 Delete I/O Queue, SQ flow control을 본다.
- [Cosmos+ · nvme_admin_cmd.c](https://freshliver.github.io/ocp-fw/nvme__admin__cmd_8c_source.html) 213~246행과 275~300행의 CQID, IV, QSIZE를 비교한다.
- [Linux · NVMe PCI endpoint target](https://www.kernel.org/doc/html/v6.14/nvme/nvme-pci-endpoint-target.html) endpoint의 큐 수가 메모리 윈도와 벡터 등으로 제한되는 예를 본다.

개념으로 돌아가기 · [[NVMe]] · [[PCIe]]
