---
title: 08 Checkpoint와 Journaling
aliases:
  - FTL Checkpoint and Journal
  - 복구 기준점과 변경 기록
tags:
  - ssd
  - firmware
  - ftl
  - recovery
  - checkpoint
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 08 Checkpoint와 Journaling

[[07 PVB와 지연 보정의 판단 경계|이전 · PVB Decision Boundary]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#FTL과 복구|FTL과 복구 목차]]  ·  [[09 페이지 이동과 커밋 마커|다음 · Relocation Commit Marker]]

> [!question] 재부팅 때 매핑 테이블을 처음부터 읽지 않으려면 무엇을 남겨야 할까?

## 전원을 켰을 때 첫 번째 읽기는 무엇인가

실행 중 RAM에는 최신 주소표가 있다. 전원을 잃으면 사용자 페이지가 멀쩡해도 어떤 페이지를 읽을지 다시 정해야 한다. 모든 위치를 훑어 소유자와 버전을 비교하려면 시간이 든다. 그래서 특정 시점의 상태를 묶어 남기는 **체크포인트**와 이후 변경을 순서대로 남기는 **저널**을 조합할 수 있다.

작은 설계를 가정하자. 스냅샷 40에는 0→A, 1→B가 있다. 변경 41은 0→C, 42는 1 해제, 43은 0→D다. 42까지 확정됐고 43의 본문만 있다면 40부터 시작해 41과 42만 적용한다. 결과는 0→C, 1 미할당이다. 번호가 가장 큰 레코드가 자동으로 정답이 되지 않는다.

## 실제 구현에서는 어디에 비용을 내나

연구용 SSD 펌웨어 SCFTL의 full checkpoint와 delta checkpoint를 비교해 보자. 전체 표를 자주 저장하면 재생할 꼬리는 짧지만 변경이 적을 때도 큰 쓰기를 지불한다. 작은 변경을 모아 저장하면 부팅 때 어떤 묶음까지 확정됐는지 식별해야 한다. 논문의 tentative delta와 committed delta 처리에서는 **작성 여부와 확정 범위**가 다르다. 이 설계를 모든 제품의 Flush 구현으로 일반화하지 않는다.

SPDK의 소프트웨어 FTL은 band의 P2L 및 순서 정보를 이용해 L2P를 재구성하는 비교 사례다. 장치 내부 펌웨어가 아니다. 어떤 방식이든 이전 기준점을 버리기 전에 새 기준점과 그 선택 정보가 함께 복구 가능해야 한다.

## White-box에서 journal이라는 단어를 만나면

| 대상 | 재시작 시 묻는 질문 |
|---|---|
| `ObservationJournal` | 실행 중 어떤 사건이 관찰됐나? 부팅을 넘는 복구 원장으로 쓰지 않는다 |
| `DurableCommitMarkerStore` | 중단된 한 페이지 이동을 어느 방향으로 끝낼까? |
| `payload_checkpoint.py` | 매핑과 바이트를 포함한 어느 전체 이미지를 열까? |

세 구조는 한 로그의 다른 이름이 아니다. 저장 시나리오의 명시적 CHECKPOINT를 모든 호스트 쓰기의 자동 영속화로 해석하지 않는다. [[15 Flush와 FUA 및 쓰기 영속성]]에서 호스트가 요구하는 계약도 대조하자.

## C11 실험: 확정된 접두 구간만 재생

```c
#include <assert.h>
#include <stdio.h>
int main(void) {
    int map[] = {'A', 'B'};
    struct change { int seq, lpn, value; };
    const struct change log[] = {{41,0,'C'}, {42,1,-1}, {43,0,'D'}};
    int last = 40;
    for (int i = 0; i < 3 && log[i].seq <= 42; ++i) {
        assert(log[i].seq == last + 1);
        map[log[i].lpn] = log[i].value;
        last = log[i].seq;
    }
    printf("through=%d map=%c,%d\n", last, map[0], map[1]);
    assert(map[0] == 'C' && map[1] == -1);
}
```

출력은 `through=42 map=C,-1`이다. 42라는 경계는 이미 검증했다고 가정했다. 실제로는 경계를 가리키는 메타데이터 자체의 장애도 다뤄야 한다.

> [!answer]- 41이 사라졌는데 42의 체크섬은 맞다면?
> 이 연속 로그 설계에서는 42만 적용하면 0이 A로 남는다. 누락을 감지해 다른 근거로 재구성하거나 복구를 멈춰야 한다.

## 출처와 읽을 곳

- [Chang 외 · SCFTL](https://www.usenix.org/conference/osdi20/presentation/chang) 연구용 펌웨어의 장애 모델과 복구 속성.
- [OSDI 2020 · SCFTL 본문](https://files.usenix.org/s3fs-public/osdi20-full_proceedings.pdf#page=100) SCFTL 논문에서 full 및 delta checkpoint 검색.
- [SPDK · 소프트웨어 FTL](https://spdk.io/doc/ftl.html) Band, P2L, dirty shutdown 복구.
- [White-box · ssd_gc_lab/observation.py](file:///C:/Users/nei11/venv/venv/GC/ssd_gc_lab/observation.py) 관찰용 사건 보관 구조.
- [White-box · ssd_gc_lab/payload_checkpoint.py](file:///C:/Users/nei11/venv/venv/GC/ssd_gc_lab/payload_checkpoint.py) 두 슬롯 전체 이미지 선택.

[[10 Concepts/FTL|FTL 기본 개념]] · [[SSD FTL-GC White-box Validation Lab|White-box 프로젝트]]
