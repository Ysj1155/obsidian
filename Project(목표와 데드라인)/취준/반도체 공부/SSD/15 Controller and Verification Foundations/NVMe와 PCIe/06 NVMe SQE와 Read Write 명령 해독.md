---
title: 06 NVMe SQE와 Read Write 명령 해독
aliases:
  - SQE
  - 64바이트 명령 해독
tags:
  - ssd
  - firmware
  - nvme
  - pcie
  - sqe
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 06 NVMe SQE와 Read Write 명령 해독

[[05 IO SQ와 CQ 생성 및 Queue Depth|이전 · SQ와 CQ]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NVMe와 PCIe|NVMe와 PCIe 목차]]  ·  [[07 Doorbell과 원형 큐의 공개 순서|다음 · Doorbell]]

> [!question] 명령 64바이트에서 주소와 길이를 어떻게 복원할까?

## 64바이트를 보고 문장으로 복원하기

호스트가 SQ 2에 넣을 64바이트 NVM Read 명령을 펼친다. 1 DWORD는 4바이트다. 로그가 이미 CPU 정수로 변환한 값인지 원시 바이트인지 먼저 확인한다. 이 예시는 일반적인 PRP 형식, NSID 1, 512바이트 블록과 메타데이터 없음으로 한정한다.

| 위치 | 예시 값 | 읽는 법 |
|---|---|---|
| CDW0 | `002A0002h` | 상위 16비트 CID=42, 하위 8비트 OPC=02h(Read) |
| CDW1 | `00000001h` | NSID=1 |
| CDW4~5 | 0 | 별도 메타데이터 포인터를 사용하지 않음 |
| CDW6~7 | `0x00100F80` | PRP1, 첫 호스트 데이터 주소 |
| CDW8~9 | `0x00300000` | 이 예에서는 다음 데이터 페이지 |
| CDW10~11 | 하위 200, 상위 0 | 64비트 시작 LBA |
| CDW12 | `00000007h` | 하위 16비트 NLB=7, 즉 8블록 |

**SQ 2의 명령 42가 NSID 1의 LBA 200부터 207까지를 두 메모리 구간으로 읽는다.** SQID는 이 SQE 내용에서 얻지 않고 명령을 가져온 큐에서 안다. 같은 값으로 Write를 설명하려면 NVM I/O opcode를 01h로 바꾸고 호스트 버퍼를 출발지로 해석한다. Admin 큐의 opcode 01h와는 문맥이 다르다.

## 실제 코드에서 절반짜리 주소를 놓치지 않기

Cosmos+ `get_nvme_cmd`는 슬롯 시작부터 16개 워드를 읽는다. 이어 `handle_nvme_io_read`가 CDW10과 11을 `startLba[0]`과 `[1]`로 분리하고 NLB를 꺼낸다. 이 소스의 `ReqTransNvmeToSlice` 호출에는 하위 워드만 넘어간다. 이를 일반적인 64비트 주소 처리의 완성 예제로 복사하면 안 된다. 지원 용량과 상위 주소 검사를 같이 살핀다.

## 원시 바이트 해독

정렬되지 않은 버퍼를 구조체로 강제 변환하지 않고 little-endian으로 조립한다. 아래는 필요한 필드만 채운 연습용 덤프다.

```c
#include <assert.h>
#include <stdio.h>
#include <stdint.h>
static uint32_t le32(const unsigned char *p) {
    return (uint32_t)p[0] | (uint32_t)p[1] << 8 |
           (uint32_t)p[2] << 16 | (uint32_t)p[3] << 24;
}
int main(void) {
    unsigned char sqe[64] = {2, 0, 42, 0, [4]=1, [40]=200, [48]=7};
    uint32_t cw = le32(sqe);
    uint64_t lba = (uint64_t)le32(sqe+44) << 32 | le32(sqe+40);
    unsigned blocks = (le32(sqe+48) & 0xffffu) + 1u;
    assert(lba == 200 && blocks == 8 && le32(sqe+4) == 1);
    printf("op=%u cid=%u bytes=%u\n", cw & 255u, cw >> 16, blocks*512u);
}
```

`op=2 cid=42 bytes=4096`이다. 상위 워드를 64비트로 확장한 뒤 시프트한 이유는 [[06 Undefined Behavior와 요청 범위 검사]]에서 복습할 수 있다.

## 스스로 확인하기

1. CDW11=1, CDW10=200이면 시작 LBA는?
2. CID 42가 내부 요청 슬롯 42를 의미할까?

> [!answer]- 해설
> 1. 2³² + 200 = 4,294,967,496이다. 하위만 전달하면 LBA 200과 겹친다.
> 2. CID는 호스트의 명령 식별자다. 컨트롤러는 별도의 명령 슬롯과 분할 요청 번호를 사용할 수 있다.

## 출처와 읽을 곳

- [NVM Express · Base 2.3](https://nvmexpress.org/wp-content/uploads/NVM-Express-Base-Specification-Revision-2.3-2025.08.01-Ratified.pdf) Submission Queue Entry의 공통 형식과 데이터 포인터를 읽는다.
- [NVM Express · NVM Command Set 1.2](https://nvmexpress.org/wp-content/uploads/NVM-Express-NVM-Command-Set-Specification-Revision-1.2-2025.08.01-Ratified.pdf) Read, Write의 CDW10~12를 대조한다.
- [Cosmos+ · host_lld.c](https://freshliver.github.io/ocp-fw/host__lld_8c_source.html) `get_nvme_cmd`의 64바이트 명령 읽기를 본다.
- [Cosmos+ · nvme_io_cmd.c](https://freshliver.github.io/ocp-fw/nvme__io__cmd_8c_source.html) 84~93행, 114~123행의 필드 추출과 호출 인자를 비교한다.

개념으로 돌아가기 · [[NVMe]] · [[PCIe]]
