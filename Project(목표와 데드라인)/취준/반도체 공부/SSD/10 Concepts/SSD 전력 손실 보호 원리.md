---
title: SSD 전력 손실 보호 원리
aliases:
  - SSD Power Loss Protection
  - PLP
tags:
  - concept
  - ssd
  - firmware
  - recovery
type: concept
status: growing
domain: SSD Firmware
updated: 2026-12-18
---

# SSD 전력 손실 보호 원리

## 한 줄 정의

전력 손실 보호(PLP)는 갑자기 전원이 끊겨도 SSD가 보존하기로 한 데이터와 그 데이터를 찾는 데 필요한 메타데이터를 복구할 수 있도록 하는 설계다. 어떤 쓰기까지 보호하는지는 제품의 보장 범위와 명령의 완료 조건을 함께 확인한다.

## 1. 비정상적 정전의 숨겨진 위험

### 1.1 매핑 정보 손실

LPN 7의 새 내용 BB가 NAND에 기록됐지만, 새 위치를 가리키는 [[10 Concepts/FTL|FTL]] 매핑은 아직 RAM에만 있다고 가정하자. 정전 뒤 옛 주소표만 불러오면 BB가 남아 있어도 AA를 읽을 수 있다. 그래서 펌웨어는 데이터뿐 아니라 어느 버전이 최신인지 판단할 근거도 보호해야 한다.

장치가 정상적으로 초기화되는지, 논리 주소가 올바른지, 읽은 바이트가 맞는지는 각각 별도로 검사한다. 정전이 항상 장치 인식 실패나 전체 데이터 손실로 이어지는 것은 아니다.

### 1.2 캐시의 데이터 손실

**일반적인 SDRAM과 DDR SDRAM은 휘발성 메모리다.** 전원 공급이 끊기면 그 안의 데이터를 유지할 수 없다. DDR SDRAM은 SDRAM의 한 종류다. SSD가 [[DRAM]]에만 보관하던 쓰기 데이터나 주소표 변경은 별도 보호가 없으면 사라질 수 있다.

반면 아직 호스트 메모리에만 있고 SSD에 전송되지 않은 데이터는 SSD의 PLP가 보호할 수 없다. 애플리케이션의 쓰기 반환, 장치의 명령 완료, 비휘발성 저장소 반영은 서로 다른 관찰 지점이다.

### 1.3 NAND 프로그램 중단

일부 2비트 MLC NAND를 대상으로 한 실험에서는 같은 셀을 공유하는 두 번째 페이지를 프로그램하다 전원이 끊겼을 때, 먼저 기록한 페이지까지 손상되는 현상이 관찰됐다. 특정 칩의 결과를 모든 NAND의 기록 순서나 시간 차이로 일반화하지 않는다. [[07 NAND Program과 ISPP 및 기록 순서]]에서 프로그램 완료와 데이터 전송 완료를 구분해 보자.

## 2. SSD 전원 손실 보호의 원리

다음은 **커패시터를 사용하는 하드웨어 PLP의 예**다. 전압, 감지 신호, 보조 전원 구성과 보호 범위는 제품마다 다르다.

1. 전원 감지 회로가 입력 전압 하락을 감지한다.
2. 미리 충전한 커패시터가 컨트롤러와 필요한 회로에 잠시 전력을 공급한다.
3. 남은 시간 안에 보호 대상 데이터와 복구에 필요한 매핑 변경을 비휘발성 저장소에 남긴다.
4. 전원이 복구되면 펌웨어가 유효한 기록을 골라 매핑을 복원하고 일관성을 확인한다.

보조 전원은 저장할 시간을 벌어 주고, 복구 절차는 어떤 상태를 채택할지 결정한다. 매핑을 복구할 수 있다는 사실만으로 캐시에 있던 사용자 데이터까지 모두 보호된다고 결론 내릴 수 없다.

## 검증과 프로젝트 연결

- [[15 Flush와 FUA 및 쓰기 영속성]]: 휘발성 쓰기 캐시 설정, 명령 순서와 완료 결과를 보고 정전 뒤 반드시 남아야 할 쓰기를 정한다.
- [[10 Payload Checkpoint와 재시작]]: AA → AA → CC 사례에서 파일이 남아 있는 것과 해당 이미지가 확정된 것을 구분한다. 소프트웨어의 저장 단계에 중단을 주입한 결과이며, 물리적 PLP 성능을 측정한 것은 아니다.

## 출처와 참고

- [Kingston 메모리 용어집](https://www.kingston.com/en/memory/kingston-glossary): RAM의 휘발성과 SDRAM, DDR의 관계.
- [Kingston의 SSD 전력 손실 보호 설명](https://www.kingston.com/en/blog/servers-and-data-centers/ssd-power-loss-protection): 보조 전원과 펌웨어 복구의 역할.
- [Tseng 외, Understanding the Impact of Power Loss on Flash Memory](https://citeseerx.ist.psu.edu/document?doi=78420838042c660365ea28a2c5f876f0b950cda1&repid=rep1&type=pdf#page=4): 4.1.2절의 MLC 실험.
- [기존 스크랩 원문, KingSpec](https://www.kingspec.com/ko/news/ssd-power-loss-protection-principle.html): 전원 감지와 회로 구성의 한 예로 참고한다.
