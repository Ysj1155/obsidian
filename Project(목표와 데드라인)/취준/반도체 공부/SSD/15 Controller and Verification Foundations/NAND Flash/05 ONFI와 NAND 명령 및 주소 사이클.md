---
title: 05 ONFI와 NAND 명령 및 주소 사이클
aliases:
  - ONFI와 주소
  - 낸드 초기화와 주소 사이클
tags:
  - ssd
  - firmware
  - nand
  - onfi
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 05 ONFI와 NAND 명령 및 주소 사이클

[[04 NAND Page와 Block 및 OOB|이전 · Page와 Block 및 OOB]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NAND Flash|NAND Flash 목차]]  ·  [[06 NAND Read와 감지 및 데이터 전송|다음 · NAND Read]]

> [!question] 펌웨어가 처음 만난 NAND의 구조를 어떻게 알까?

## SSD의 양쪽에 서로 다른 대화가 있다

PC는 NVMe Identify를 통해 namespace와 지원 기능을 묻는다. 그 반대편에서 SSD 컨트롤러는 NAND에 명령을 내리는 호스트 역할을 한다. ONFI(Open NAND Flash Interface)는 이 안쪽 인터페이스의 한 규격이다. 상용 장치에는 Toggle 계열과 부품별 확장도 있으므로 NVMe 지원이 ONFI 사용을 뜻하지 않는다.

## 초기화에서 잘못 읽으면 위험한 값

ONFI의 표준 탐색 경로에서는 초기 상태에서 통신할 수 있는 조건을 잡고 Read ID를 통해 지원 여부를 확인한다. Read Parameter Page(ECh) 결과에서 서명과 CRC를 검증한다. 첫 사본이 잘못됐으면 중복 사본의 검증을 이어 간다. 값이 그럴듯해 보여도 무결성이 확인되지 않은 페이지 크기를 버퍼 할당에 바로 사용하면 안 된다.

| 확인할 값 | 잘못 읽었을 때 나타나는 증상 |
|---|---|
| 페이지당 데이터와 spare 바이트 | 버퍼 길이와 ECC 배치가 어긋남 |
| 페이지/블록, 블록/LUN, LUN 수 | 다른 블록을 읽거나 용량이 틀림 |
| 열·행 주소 사이클 | 상위 주소가 잘려 같은 페이지를 반복 접근 |
| 타이밍 모드 및 선택 기능 | 지원하지 않는 전송이나 multi-plane 조합을 시도 |

보드가 정해진 연구용 펌웨어는 일부 값을 빌드 설정으로 고정할 수도 있다. Cosmos+ `IssueNandReq`의 RESET과 SET_FEATURE 분기에서 `V2FResetSync`와 `V2FEnterToggleMode`가 보인다. 이 사례를 ONFI 자동 탐색 절차의 구현 증거로 쓰지 않는다.

### 원시 필드를 어떻게 신뢰할까?

Linux의 raw NAND 드라이버는 기본 Parameter Page의 앞 254바이트로 CRC16을 계산해 저장된 CRC와 비교한다. 한 사본이 불일치했다고 바로 다음 단계로 넘어가지 않는다. 중복 사본이 모두 맞지 않으면 여러 사본을 이용해 비트별 다수결로 복원을 시도하고 다시 CRC를 확인하는 경로도 있다. CRC 통과는 전송된 표에 대한 검사다. 그 부품을 보드가 지원하는지까지 보장하지는 않는다.

필드 정의에서 데이터 영역 크기, 여분 영역 크기, 블록당 페이지 수의 타입을 보면 폭이 서로 다르다. little-endian 변환, 지원 범위, 곱셈의 정수 폭을 확인하고 프로그램 순서와 ECC 요구사항을 검토한다. Linux 예제는 외부에서 읽을 수 있는 비교 자료이며 Cosmos+가 이 함수를 호출하는 것은 아니다.

## 주소 핀에서 보는 순서

명령, 주소, 데이터가 버스를 시간별로 나눠 쓴다. 전통적인 병렬 NAND에서는 CLE와 ALE로 명령과 주소 래치를 구분한다. 둘 다 필요한 동작에서는 column을 먼저, row를 뒤에 내보내며 각 주소의 낮은 바이트가 먼저다. column은 페이지 안 위치, row는 페이지와 블록 및 필요한 LUN 주소를 선택한다. 블록 소거는 column이 필요 없다.

x8, 열 주소 2사이클과 행 주소 3사이클, 한 LUN, 블록당 256페이지를 가정한다. 블록 0x123의 페이지 5에서 오프셋 0x0800을 읽는다.

```c
#include <assert.h>
#include <stdio.h>
int main(void) {
    unsigned row = 0x123u * 256u + 5u, col = 0x800u;
    assert(row == 0x12305u);
    printf("%02X %02X | %02X %02X %02X\n", col & 255u, col >> 8,
           row & 255u, (row >> 8) & 255u, row >> 16);
}
```

출력은 `00 08 | 05 23 01`이다. 실제 주소는 대상 선택, 행 필드 폭, plane 비트, 버스 폭과 부품별 제한을 따른다. 이 계산은 CPU의 MMIO 주소를 만드는 식이 아니다.

## 스스로 확인하기

1. 마지막 주소 바이트를 보내지 않으면 어떤 두 블록이 겹쳐 보일 수 있을까?
2. Parameter Page에 기록된 최대 모드만 보고 바로 속도를 올려도 될까?

> [!answer]- 해설
> 1. 상위 비트를 0으로 취급하는 가상 모형에서는 0x123과 0x023이 겹친다. 실제 장치는 잘못된 사이클 수 자체를 오류로 처리할 수도 있다.
> 2. 컨트롤러와 보드의 지원 범위, 협상 및 모드 전환 절차, 필요한 훈련까지 확인한다.

## 출처와 읽을 곳

- [ONFI · Open NAND Flash Interface 5.1](https://onfi.org/files/onfi_5_1_final_1%2C-d-%2C0%20%281%29.pdf) 3장 Addressing, 초기 탐색 절차와 5.7.1 Parameter Page 정의를 찾는다.
- [Linux · nand_onfi.c](https://codebrowser.dev/linux/linux/drivers/mtd/nand/raw/nand_onfi.c.html) 188~207행에서 사본별 CRC와 재검사를 확인한다.
- [Linux · onfi.h](https://codebrowser.dev/linux/linux/include/linux/mtd/onfi.h.html)에서 Parameter Page 필드를 대조한다. 규격 PDF에 접근하기 어려울 때 함께 읽는다.
- [Cosmos+ · request_schedule.c](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html) `IssueNandReq` 1057~1067행의 초기화 관련 명령을 본다.

개념으로 돌아가기 · [[NAND Flash와 NOR Flash의 차이]] · [[SSD 기본 원리와 구조]]
