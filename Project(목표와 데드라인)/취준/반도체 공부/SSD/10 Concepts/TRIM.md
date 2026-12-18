---
title: TRIM
aliases:
  - SSD TRIM
  - discard
  - deallocate
tags:
  - concept
  - ssd
  - ftl
  - trim
  - gc
  - ssd-validation
type: concept
status: growing
domain: SSD FTL
created: 2026-02-21
updated: 2026-12-18
related_projects:
  - ftl-gc-whitebox-lab
  - ssd-mini-lab
related_roles:
  - ssd-validation
  - firmware-validation
  - test-engineering
---

# TRIM

## 한 줄 정의

TRIM은 호스트가 SSD에 더 이상 보존할 필요가 없는 논리 블록 범위를 알리는 기능이다. 파일시스템에서 범위를 해제하는 시점과 SSD가 물리 공간을 회수하는 시점은 다를 수 있다.

## 이 개념의 층위

OS와 파일시스템에서는 흔히 discard라고 부른다. ATA에서는 TRIM, NVMe에서는 Dataset Management 명령의 Deallocate가 관련 기능이다. 여기서는 이 경로를 묶어 TRIM으로 설명하되, 실제 검증에서는 인터페이스와 명령을 구분한다.

## 왜 필요한가

파일을 삭제해도 SSD는 그 순간 NAND 안의 어떤 physical page가 버려져도 되는지 자동으로 알 수 없다. OS와 파일시스템 입장에서는 파일이 지워졌지만, SSD 내부 FTL 입장에서는 기존 LPN mapping이 아직 valid data처럼 보일 수 있다.

TRIM이 전달되면 FTL은 해당 logical block을 invalid로 표시할 수 있고, 이후 [[SSD Garbage Collection]]이 valid page migration을 줄일 수 있다. 이 때문에 TRIM은 [[Write Amplification Factor]], sustained write 성능, 장기 [[SSD QoS]]와 연결된다.

## 머릿속 모델

1. 사용자가 파일을 삭제하거나 filesystem이 block을 해제한다.
2. 파일시스템과 장치 경로가 지원하면 즉시 또는 주기적으로 해제 범위를 장치에 전달한다. Linux의 `fstrim`은 사용하지 않는 범위를 모아서 알리는 예다.
3. SSD의 [[10 Concepts/FTL|FTL]]은 해제된 논리 범위에 맞춰 매핑이나 유효성 정보를 갱신할 수 있다.
4. 이후 GC는 보존할 필요가 없는 데이터를 복사 대상에서 제외할 수 있다. 같은 물리 페이지에 남아 있는 다른 유효 데이터는 여전히 보존해야 한다.
5. GC가 유효 데이터를 옮기고 블록을 지워야 해당 공간을 다시 프로그램할 수 있다.

## 반드시 구분할 것

- TRIM은 삭제 명령 자체가 아니라 host-side hint다.
- TRIM은 즉시 NAND erase를 보장하지 않는다.
- TRIM은 secure erase가 아니다.
- TRIM이 성능을 항상 즉시 개선한다고 단정하면 안 된다.
- TRIM 효과는 OS, filesystem, interface, drive firmware, workload, free space, OP 조건에 따라 달라진다.

## GC와의 관계

TRIM은 “이 LBA는 더 이상 필요 없다”는 정보를 준다. GC는 그 정보를 이용해 실제 block erase와 free block 회수를 수행한다.

예를 들어 꽉 찬 4페이지 블록에서 두 페이지가 이미 무효라면 GC는 나머지 두 페이지를 옮겨야 한다. 그중 한 페이지 전체에 대한 해제가 GC 전에 반영됐다면 한 페이지만 옮기면 된다. 반대로 해제가 늦게 도착하면 이번 회수에서는 복사량이 줄지 않는다.

## 대표 시나리오

대량 삭제 후 연속 쓰기, VM 이미지나 빌드 캐시처럼 생성과 삭제가 반복되는 작업에서 차이를 볼 수 있다. 해제 요청 수가 같아도 한 블록에 집중되는지 여러 블록에 흩어지는지에 따라 이동량과 회수 지연이 달라질 수 있다.

## 검증 질문

- TRIM이 실제로 drive까지 전달되는가?
- TRIM 이후 random/sustained write 성능이 달라지는가?
- TRIM된 logical range가 GC migration 대상에서 제외되는가?
- TRIM locality가 reclaim 효율에 영향을 주는가?
- TRIM이 늦게 반영될 때 WAF나 tail latency가 나빠지는가?

## 검증 / 실무 관점

| 관찰 위치 | 확인하는 증거 | 단독으로 알 수 없는 것 |
|---|---|---|
| 호스트 | OS discard 설정, 파일시스템 마운트 옵션, 해제 요청 기록 | NAND가 실제로 지워진 시점 |
| 외장 SSD | 같은 조건에서 해제 전후 fio 쓰기 처리량과 p99, 이용 가능한 telemetry | 펌웨어가 어느 블록을 골랐는지 |
| White-box | `trim_events.csv`, `trim_gc_lag.csv`, 미회수량, 회수율, WAF | 실제 제품의 GC 정책과 물리 지연 |

## 내 프로젝트와 연결

- [[SSD FTL-GC White-box Validation Lab]]: [TRIM과 GC 검증 기록](file:///C:/Users/nei11/venv/venv/GC/docs/trim_gc_validation_evidence.md)과 [TRIM 실험 매트릭스](file:///C:/Users/nei11/venv/venv/GC/docs/trim_evidence_matrix.md)에서 hot, cold, mixed 조건의 회수 지연과 WAF를 비교한다.
- [[04 TRIM과 무효화 이후의 복구]]: 주소 해제와 물리 공간 회수 사이에 재시작해도 옛 매핑이 살아나지 않고 이웃 주소가 보존되는지 확인한다.
- [[SSD Mini Lab 프로젝트 허브]]: 외장 SSD의 연결 경로가 해제 요청을 전달하는지부터 구분한다. 성능 변화만으로 장치 내부 처리 순서를 확정하지 않는다.
- 관련 개념: [[SSD Wear Leveling]], [[SSD QoS]], [[Write Amplification Factor]].

## 면접용 문장

TRIM은 파일 삭제와 SSD 내부 GC 사이를 연결하는 host-side invalidation hint입니다. TRIM이 잘 전달되면 FTL이 불필요한 valid migration을 줄일 수 있어 WAF와 sustained write 안정성에 도움이 될 수 있지만, 실제 효과는 OS, filesystem, firmware, workload 조건에 따라 검증해야 합니다.

## 더 읽을 순서

1. [[10 Concepts/FTL|FTL]]
2. [[SSD Garbage Collection]]
3. [[Write Amplification Factor]]
4. [[04 TRIM과 무효화 이후의 복구]]
5. [[Temperature-Aware GC Core Findings]]

## 출처 / 참고

- [Linux fstrim(8)](https://man7.org/linux/man-pages/man8/fstrim.8.html): 파일시스템이 사용하지 않는 범위의 discard.
- [NVM Express NVM Command Set 1.2](https://nvmexpress.org/wp-content/uploads/NVM-Express-NVM-Command-Set-Specification-Revision-1.2-2025.08.01-Ratified.pdf): Dataset Management의 Deallocate와 해제된 논리 블록의 읽기 동작.
- [기존 SSD Trim 노트 출처, KingSpec](https://www.kingspec.com/ko/news/what-is-ssd-trim.html): TRIM의 배경 설명.
