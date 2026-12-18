---
title: NAND Flash와 NOR Flash의 차이
aliases:
  - NAND Flash
  - NAND와 NOR
  - 낸드 플래시
tags:
  - concept
  - nand
  - nor
  - ssd
type: concept
status: growing
domain: Memory and Storage
updated: 2026-12-18
---

# NAND Flash와 NOR Flash의 차이

SSD에 있는 대용량 저장 매체와 임베디드 장치에서 부팅 코드를 읽는 메모리는 무엇이 다를까? **NAND는 긴 직렬 경로의 여러 셀을 효율적으로 배치하고, NOR는 선택한 주소의 값을 빠르게 찾아 읽는 데 유리한 배열을 쓴다.** 이 배열 차이가 읽기 방식과 펌웨어의 책임을 어떻게 바꾸는지 따라간다.

> [!tip] SSD 펌웨어로 이어 읽기
> [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#NAND Flash|NAND Flash 심화 13편 목차]] · [[01 NAND Cell과 문턱전압 및 3D 구조|Cell과 문턱전압]] → [[02 SLC MLC TLC QLC와 pSLC 캐시|SLC부터 QLC까지]] → [[03 NAND Channel과 Die 및 Plane 병렬성|Channel과 Die 및 Plane]] → [[04 NAND Page와 Block 및 OOB|Page와 Block 및 OOB]] → [[05 ONFI와 NAND 명령 및 주소 사이클|ONFI와 주소]]
>
> 처음이라면 이 노트를 먼저 읽고 [[SSD 기본 원리와 구조]]에서 실제 4 KiB 쓰기로 돌아간다.

### NAND FLASH

한 스트링의 셀은 직렬로 이어져 있다. 중간의 한 셀이 전류를 통과시키는지 알려면 나머지 셀도 경로를 열어 주어야 한다. 선택한 워드라인에는 판독 기준을, 비선택 워드라인에는 통과 전압을 가한다. 비트라인 쪽 회로가 전류의 차이를 감지한다. 이 과정을 여러 스트링에서 나란히 수행해 한 페이지의 정보를 얻는다.

```text
NAND 한 스트링                  NOR의 독립 경로를 단순화한 그림
비트라인                         비트라인
   │                                ├─ 셀 A ─ 소스
 선택 게이트                         ├─ 셀 B ─ 소스
   │                                └─ 셀 C ─ 소스
 셀 A ─ 셀 B ─ 셀 C ─ 선택 게이트 ─ 소스
```

NAND는 여러 셀이 연결부를 공유해 면적 효율을 높일 수 있다. 평면 NAND도 이 원리를 쓴다. 3D NAND는 대표적으로 채널을 수직으로 세우고 워드라인 층을 쌓아 면적당 저장량을 더 늘린다. 셀당 여러 비트를 저장하는 방법은 이와 별개다. 예를 들어 3D TLC는 적층 구조와 셀당 8개 상태를 함께 사용한다.

### NOR FLASH

NOR 배열에서는 선택한 셀의 전도 여부를 다른 저장 셀이 직렬로 늘어선 경로 없이 확인할 수 있다. 작은 주소 범위를 읽는 동작에 유리하다. 실제 CPU가 요청하는 단위는 버스와 캐시, 제품 인터페이스에 따라 달라진다. 직렬 NOR도 명령과 주소, 대기 사이클을 거쳐 데이터를 내보낼 수 있다.

**[[XIP(Execute-In-Place)|XIP]]**는 코드를 통째로 RAM으로 옮기지 않고 매핑된 비휘발성 메모리에서 명령을 가져와 실행하는 방식이다. NOR 부품과 시스템의 메모리 매핑 및 실행 지원이 맞아야 한다. 빠른 임의 읽기가 가능하다고 랜덤 쓰기까지 RAM처럼 가능한 것은 아니다. NOR에도 페이지 프로그램을 지원하는 제품이 있고 소거는 섹터나 블록 단위로 이뤄진다.

### 두 개 차이

![[Pasted image 20260123201411.png]]

| 비교 | NAND | NOR |
|---|---|---|
| 읽기 경로 | 배열을 감지해 내부 레지스터에 준비하고 필요한 범위를 전송 | 주소에 따른 작은 읽기에 유리, 버스에 따라 연속 전송도 지원 |
| 기록 제약 | 페이지 프로그램, 블록 소거, 부품별 순서 및 부분 프로그램 제한 | 제품별 바이트·워드 또는 페이지 프로그램, 섹터·블록 소거 |
| 설계 과제 | 오류 정정, 불량 블록, 매핑, 병렬화, 공간 회수 | 부팅 지연, XIP, 코드 업데이트와 소거 범위, 보호 |
| 흔한 예 | SSD, eMMC, UFS, 메모리 카드 | 부트 코드, 임베디드 실행 코드, 구성 정보 |

표의 용도는 대표 사례다. 모든 SSD가 별도 NOR에 펌웨어를 둔다는 뜻은 아니다. 저장 위치와 부팅 절차는 구현 자료가 있어야 알 수 있다.

## 소거가 필요하다는 말의 정확한 뜻

지운 상태에서 허용된 방향으로 프로그램할 때 매번 직전에 블록 전체를 다시 지우지는 않는다. 이미 기록된 상태를 원하는 새 상태로 되돌리려면 더 큰 단위의 소거가 필요할 수 있다. NAND에서는 이 때문에 데이터를 새 위치로 쓰고 예전 페이지를 무효화한 뒤 여러 페이지를 묶어 회수한다. 무효 표시는 주소 관리 정보이고 소거는 셀에 가하는 물리 동작이다.

예를 들어 256페이지 중 1페이지만 바뀌었다. 그 즉시 블록을 지우려면 다른 255페이지를 보존해야 한다. 여유 페이지에 새 값 하나를 기록하고 매핑을 교체하면 당장 나머지 255페이지를 이동할 필요가 없다. 대신 나중에 [[SSD Garbage Collection]]과 [[SSD Wear Leveling]] 비용이 생길 수 있다.

## 펌웨어가 실제로 받는 문제

공개 연구용 Cosmos+의 [IssueNandReq](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html)에서 읽기는 trigger와 transfer로 나뉘며 program과 erase는 별도 함수로 내려간다. [주소 변환 코드](https://freshliver.github.io/ocp-fw/address__translation_8c_source.html)는 불량 블록과 여유 공간도 관리한다. NAND를 사용하는 SSD가 호스트에는 같은 LBA에 다시 쓸 수 있는 블록 장치로 보이는 이유가 여기에 있다. 이 역할을 [[10 Concepts/FTL|FTL]]에서 이어 본다.

## 스스로 확인하기

1. 3D NAND의 3D와 TLC의 3은 무엇을 세는가?
2. NOR에서는 쓰기 전에 매번 1바이트만 지울 수 있을까?
3. 처음 읽는 데 필요한 시간과 연속 1 MiB를 읽는 처리량의 순위가 다를 수 있는 이유는?

> [!answer]- 해설
> 1. 앞은 공간 배치, 뒤는 셀당 비트 수다. TLC는 8상태를 구별한다.
> 2. 작은 임의 읽기와 소거 단위는 다르다. 부품별 소거 단위를 확인한다.
> 3. 작은 접근의 시작 비용과 준비 후 전송 속도, 여러 채널의 병렬 사용은 서로 다른 요인이다.

## 출처와 읽을 곳

- [Cai 외 · NAND 배열과 오류 복구](https://arxiv.org/pdf/1706.08642)의 셀, 스트링과 프로그램 과정
- [Infineon · NOR Flash](https://www.infineon.com/knowledge-centre/what-is-nor-flash-memory)와 [Micron · NAND 선택 기준](https://www.micron.com/products/storage/nand-flash/choosing-the-right-nand)
- [ONFI 5.1](https://onfi.org/files/onfi_5_1_final_1%2C-d-%2C0%20%281%29.pdf)의 주소 지정, 프로그램 및 불량 블록 규칙
- 기존 [레퍼런스](https://arstechnica.com/information-technology/2012/06/inside-the-ssd-revolution-how-solid-state-disks-really-work/) · SSD 동작 배경 해설
