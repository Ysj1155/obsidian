---
title: SSD 허브
aliases:
  - SSD Hub
  - SSD 공부 허브
tags:
  - hub
  - ssd
  - ssd-validation
  - portfolio
type: hub
status: growing
domain: SSD
created: 2026-02-21
updated: 2026-12-18
related_projects:
  - ssd-mini-lab
  - ftl-gc-whitebox-lab
related_roles:
  - ssd-validation
  - product-engineering
  - firmware-validation
  - test-engineering
---

# SSD 허브

SSD를 구조, 성능, 제품 검증, FTL/GC 내부 모델 관점으로 연결하는 메인 허브.

## 폴더 구조

| 폴더 | 역할 |
|---|---|
| `00 Hub` | SSD 전체 지도와 프로젝트 허브 |
| `10 Concepts` | SSD 구조, FTL/GC, fio, QD, QoS 같은 기본 개념 |
| `15 Controller and Verification Foundations` | FSM, handshake, FIFO, bus, DMA, arbitration, assertion, coverage를 SSD controller 관점으로 학습 |
| `20 Black-box SSD Mini Lab` | 실제 외장 SSD를 fio로 측정한 실험 리포트 |
| `30 White-box FTL-GC Lab` | Python simulator 기반 내부 모델, recovery, protocol 검증 |
| `40 References` | 외부 문서, 브로셔, 읽기 자료 스크랩 |
| `50 Portfolio and Retrospective` | 회고, 포트폴리오 evidence, 내 언어로 정리한 해석 |
| `inbox` | [[SSD Inbox Index]]에서 관리하는 아직 정리 전인 생각과 질문 |

## 먼저 읽을 것

1. [[SSD 기본 원리와 구조]]
2. [[SSD Mini Lab 프로젝트 허브]]
3. [[SSD FTL-GC White-box Validation Lab]]
4. [[왜 평균 IOPS만 보면 안 되는가]]

## 프로젝트 허브

- [[SSD Mini Lab 프로젝트 허브]]
  - 실제 SSD를 fio로 측정하는 black-box validation track.
  - 핵심 산출물: [[External SSD Product Validation]], [[External SSD Block Size Sweep]], [[External SSD Data Integrity]], [[재현되지 않은 가설도 검증 결과다]]
- [[SSD FTL-GC White-box Validation Lab]]
  - FTL/GC/TRIM/wear/resource contention, recovery, request durability, controller ownership을 Python simulator로 관찰하는 white-box validation track.
  - 핵심 산출물: [[Request Timing MVP]], [[Resource Contention MVP]], [[FTL Metadata Recovery and Bad Block Handling]], [[Durable Request Replay]], [[Controller Lease and External Fencing]]

## Controller와 Verification 기초

- [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기]]에서 DMA 방향, 완료 알림, GC와 호스트 쓰기가 엇갈리는 상황을 먼저 살펴본다.
- [[00 SSD Controller and Verification 학습 지도]]
  - 일반 CS 전체가 아니라 SSD controller에서 요청이 이동하고 대기하고 실패하는 과정을 이해하기 위한 digital system/verification branch.
  - 현재 시작 노트: [[01 FSM과 SSD 상태 전이]], [[02 Valid Ready Handshake와 Backpressure]]
  - 이후 FIFO/buffer, bus, DMA, arbitration, concurrency, assertion, coverage, reset/recovery 순서로 확장한다.

## 개념 지도

### 기초 구조

- [[SSD]]
- [[FTL]]
- [[SSD 기본 원리와 구조]]
- [[SSD 인터페이스]]
- [[SSD 통신 프로토콜]]
- [[클라이언트 SSD]]
- [[엔터프라이즈 SSD]]

### 내부 동작

- [[SSD Garbage Collection]]
- [[SSD Wear Leveling]]
- [[TRIM]]
- [[SSD 전력 손실 보호 원리]]
- [[Write Amplification Factor]]
- [[Data Temperature]]
- [[PVB Metadata Model]]

### 성능과 QoS

- [[fio]]
- [[Queue Depth]]
- [[p99 latency]]
- [[SSD QoS]]
- [[GC Pause]]
- [[왜 평균 IOPS만 보면 안 되는가]]

## 공부 순서

### Black-box 실측 track

1. [[fio]]
2. [[Queue Depth]]
3. [[p99 latency]]
4. [[SSD QoS]]
5. [[SSD Mini Lab 프로젝트 허브]]
6. [[External SSD Product Validation]]
7. [[External SSD Block Size Sweep]]
8. [[External SSD Data Integrity]]
9. [[재현되지 않은 가설도 검증 결과다]]
10. [[왜 평균 IOPS만 보면 안 되는가]]

### White-box FTL/GC track

1. [[SSD Garbage Collection]]
2. [[SSD Wear Leveling]]
3. [[TRIM]]
4. [[Write Amplification Factor]]
5. [[GC Pause]]
6. [[Request Timing MVP]]
7. [[Request Timing Policy Findings]]
8. [[Resource Contention MVP]]
9. [[Resource Contention Quality Experiment]]
10. [[Temperature-Aware GC Core Findings]]
11. [[FTL Metadata Recovery and Bad Block Handling]]
12. [[Durable Request Replay]]
13. [[Controller Lease and External Fencing]]

## 핵심 질문

- 평균 IOPS가 좋아 보여도 p99/p99.9 latency와 CV를 함께 보면 결론이 달라지는가?
- QD를 올렸을 때 throughput gain과 tail latency cost가 균형을 이루는가?
- block size를 키웠을 때 bandwidth gain과 outstanding data / tail latency cost를 함께 설명할 수 있는가?
- data integrity Pass와 observer Limited를 분리해서 말할 수 있는가?
- GC policy를 WAF 하나로 평가하지 않고 wear, GC pause, metadata cost, resource wait까지 함께 설명할 수 있는가?
- spare promotion, data recovery, mirror recovery를 구분해서 설명할 수 있는가?
- request retry와 stale controller mutation을 fail-closed protocol로 막는 경계를 설명할 수 있는가?
- black-box fio 결과와 white-box FTL/GC 모델 결과를 섞지 않고, 서로 보완적인 evidence로 말할 수 있는가?

## 포트폴리오 문장 후보

> SSD mini-lab에서는 fio 기반 black-box 측정으로 QD, p99/p99.9 latency, 반복 CV, block-size throughput knee, CRC32C data integrity, observer limitation을 분석했고, FTL-GC white-box lab에서는 GC policy가 WAF, wear, GC pause, resource contention에 미치는 영향과 bad-block recovery, request replay, controller fencing 같은 failure boundary를 simulator trace로 검증했습니다. 두 track을 분리해 실제 장치 관찰 결과와 내부 모델 기반 해석의 한계를 구분했습니다.

## 외부 자료와 출처

- [[SSD References Index]]
  - 표준·검증 framework, vendor brochure, 기술 글, 데이터센터 workload 자료를 모은 source index.
  - 외부 자료의 주장과 내가 프로젝트에서 직접 관찰한 evidence를 분리한다.

## 아직 보강할 것

- [[FTL Metadata Recovery and Bad Block Handling]], [[Durable Request Replay]], [[Controller Lease and External Fencing]]를 문답 노트로 소화
- [[NVMe SMART Telemetry]]를 external SSD 실측 결과와 더 직접 연결
- regression profile 실행 결과가 생기면 [[External SSD Product Validation]] 갱신
- quorum/consensus, physical clock authority, real hardware monotonic counter는 white-box lab의 범위 밖으로 유지

## 업데이트 로그

- 2026-07-28:
  - SSD 폴더를 `00 Hub`, `10 Concepts`, `20 Black-box SSD Mini Lab`, `30 White-box FTL-GC Lab`, `40 References`, `50 Portfolio and Retrospective`로 정리.
  - [[FTL]] 개념 노트 생성.
  - [[FTL Metadata Recovery and Bad Block Handling]], [[Durable Request Replay]], [[Controller Lease and External Fencing]]를 white-box validation branch에 추가.
  - [[External SSD Block Size Sweep]], [[External SSD Data Integrity]], [[재현되지 않은 가설도 검증 결과다]]를 black-box validation branch에 추가.



