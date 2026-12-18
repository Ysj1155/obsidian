---
title: 04 Cache와 FTL 데이터 버퍼
aliases:
  - Cache
  - CPU 캐시와 SSD 데이터 버퍼
tags:
  - ssd
  - firmware
  - computer-architecture
  - cache
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 04 Cache와 FTL 데이터 버퍼

[[03 MMIO와 장치 주소 공간|이전 · MMIO]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#컴퓨터 구조|컴퓨터 구조 목차]]  ·  [[05 DMA와 4 KiB 데이터 이동|다음 · DMA]]

> [!question] FTL 버퍼에 적중했는데 CPU 캐시에서는 빗나갈 수 있을까?

## 캐시 적중이라는 말에 빠진 주어

같은 논리 주소를 두 번 읽었더니 두 번째가 빨랐다. 무엇이 적중했을까? 호스트 OS가 파일 데이터를 갖고 있었을 수도 있고, SSD 펌웨어가 요청한 논리 슬라이스를 내부 버퍼에서 찾았을 수도 있다. 그 버퍼를 검색하는 코어가 검색용 표를 CPU 캐시에서 금방 읽었을 수도 있다. 측정한 시간 하나로 셋을 구별할 수 없다.

**CPU 캐시**는 코어 가까이에 메모리 내용의 일부를 보관한다. 연속된 바이트 묶음을 캐시 라인이라고 한다. 라인에 어떤 주소의 데이터가 담겼는지 식별하는 정보와 유효 표시가 있다. 필요한 라인이 없으면 더 아래 계층에서 가져온다. 쓰기 되돌림(write-back) 방식에서는 수정한 사본이 하위 계층보다 최신인 상태를 dirty라고 부른다.

**FTL 데이터 버퍼**의 관리 단위는 펌웨어가 정한다. 여기서 찾으려는 것은 특정 논리 슬라이스의 데이터다. 버퍼에서 수정된 데이터를 아직 NAND에 반영하지 않은 상태와 CPU 캐시 라인이 dirty인 상태는 별개로 기록될 수 있다.

## Cosmos+에서 적중을 결정하는 코드

`CheckDataBufHit`는 요청에서 `logicalSliceAddr`를 얻어 해시 버킷의 첫 엔트리를 찾는다. 같은 버킷에는 다른 주소도 들어갈 수 있으므로 엔트리의 논리 주소를 비교한다. 일치하면 최근 사용 순서를 관리하는 LRU 목록을 갱신한다. 최근에 사용한 항목을 MRU 쪽으로 옮겨 다음 교체 후보를 고르는 데 활용한다.

이 과정에서 코어는 해시 표와 연결 목록을 여러 번 읽는다. `memory_map.h`를 열어 `DATA_BUFFER_BASE_ADDR`와 `DATA_BUFFER_MAP_ADDR`를 나란히 찾자. 전자는 데이터 본문 영역이고 후자는 그 본문을 관리하는 표다. 헤더에서 전자는 uncached, 후자는 cached 그룹에 있다. 따라서 **표의 엔트리를 읽을 때 CPU 캐시에서 빗나간 뒤, 읽어 온 엔트리를 비교한 결과 FTL 버퍼에는 적중하는** 상황이 가능하다.

## 한 라인에 몇 항목이 들어갈까?

설명용 매핑 엔트리는 4바이트, 라인은 32바이트, 표 시작은 라인 경계라고 가정한다. 0~7번은 첫 라인, 8~15번은 다음 라인에 들어간다. 한 번 가져온 라인은 남아 있고 처음에는 비어 있다고 두자. 아래 코드는 실제 캐시의 교체 정책이나 지연시간을 재현하지 않는다.

```c
#include <assert.h>
#include <stdio.h>

int main(void) {
    unsigned ids[] = {0, 1, 7, 8, 0};
    unsigned present[2] = {0}, misses = 0;
    for (unsigned i = 0; i < 5; ++i) {
        unsigned line = ids[i] * 4u / 32u;
        if (!present[line]) {
            ++misses;
            present[line] = 1;
        }
    }
    assert(misses == 2);
    printf("miss=%u hit=%u\n", misses, 5u - misses);
}
```

`miss=2 hit=3`이다. 1과 7은 0 주변에 있어서 이득을 얻었다. 이를 공간 지역성이라 한다. 마지막 0은 앞에서 사용한 위치를 다시 찾았다. 이를 시간 지역성이라 한다. 표를 포인터로 흩어 놓으면 같은 논리 순서로 순회해도 주소 사이 거리가 달라진다.

## 실험을 해석할 때

SSD Mini Lab의 `direct=0` 결과에서 평균 IOPS가 올랐다면 먼저 호스트 캐시가 관여할 여지를 적어 둔다. 다음에는 동일한 주소 패턴에서 호스트 측 I/O 수와 장치에 전달된 요청 수를 대조한다. 내부 버퍼 적중률을 주장하려면 펌웨어의 hit/miss 카운터 같은 추가 증거가 필요하다. [[DRAM]]이라는 부품명만으로 그 안의 어떤 구조가 빨라졌는지 알 수 없다.

## 스스로 확인하기

1. 위 예제에서 표가 라인 시작보다 4바이트 뒤에서 시작하면 7번의 첫 접근은 어떻게 달라질까?
2. 같은 해시 버킷을 찾았는데도 논리 슬라이스 주소를 다시 비교하는 이유는?

> [!answer]- 해설
> 1. 오프셋이 4 + 7 × 4 = 32가 되어 두 번째 라인을 처음 가져온다. 8번은 그 라인에 적중한다.
> 2. 서로 다른 주소의 해시가 같을 수 있다. 비교를 생략하면 다른 논리 주소의 데이터를 반환할 수 있다.

## 출처와 읽을 곳

- [Cosmos+ · data_buffer.c](https://freshliver.github.io/ocp-fw/data__buffer_8c_source.html) `CheckDataBufHit` 127행부터 버킷 탐색과 LRU 갱신을 읽는다.
- [Cosmos+ · memory_map.h](https://freshliver.github.io/ocp-fw/memory__map_8h_source.html) 69~100행에서 데이터, 버퍼 관리 표, 매핑 표의 구분을 찾는다.
- [AMD/Xilinx · Cortex-A9 xil_cache.c](https://raw.githubusercontent.com/Xilinx/embeddedsw/master/lib/bsp/standalone/src/arm/cortexa9/xil_cache.c) 범위 단위 캐시 관리에서 32바이트 라인과 경계 처리를 확인한다.

[학습 주제의 출발점](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63) · 구현 사례는 연구용 Cosmos+ OpenSSD 기준이다. C11 예제는 PC에서 원리를 확인하는 독립 모형이다.
