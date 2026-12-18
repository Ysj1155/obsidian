---
title: 02 Out-of-place Update와 덮어쓰기
aliases:
  - Out-of-place Update
  - 덮어쓰기 공개 시점
tags:
  - ssd
  - firmware
  - ftl
  - recovery
  - overwrite
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 02 Out-of-place Update와 덮어쓰기

[[01 L2P와 P2L 매핑 불변식|이전 · Mapping Invariants]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#FTL과 복구|FTL과 복구 목차]]  ·  [[03 DFTL과 주소 변환 캐시|다음 · Translation Cache]]

> [!question] 새 페이지를 썼다는 말과 새 페이지를 읽을 수 있다는 말은 왜 다를까?

## 덮어쓰기 한 번에 세 시계가 있다

같은 LPN에 AA 대신 BB를 쓰자. NAND는 이미 프로그램한 페이지의 임의 비트를 자유롭게 되돌릴 수 없다. FTL은 다른 쓰기 가능 위치를 확보하고 최신 주소를 바꾼다. 옛 위치가 INVALID가 되어도 블록을 지우기 전에는 FREE가 아니다.

| 질문 | 확인할 증거 | 이것만으로 모르는 것 |
|---|---|---|
| 새 내용이 준비됐나? | 데이터가 버퍼 또는 목적지에 준비됨 | 지금 읽기가 어디로 가는가 |
| 새 버전이 보이나? | 읽기 경로가 새 버전을 선택 | 재부팅해도 그 버전인가 |
| 장애 뒤에도 남는가? | 데이터와 주소를 함께 복구할 근거 | 호스트가 응답을 받았는가 |

버퍼에 대한 쓰기와 NAND program 성공도 다르다. 예를 들어 Cosmos+에서 `AddrTransWrite`의 표 변경은 요청 변환 및 하위 스케줄러와 함께 봐야 한다. 함수 안에서 `InvalidateOldVsa`가 먼저 보인다는 사실만으로 NAND가 먼저 지워졌다거나 전원 차단에 안전하다고 결론 낼 수 없다.

## 프로젝트 코드를 손으로 따라가기

`write_lpn`에서 목적지를 얻고 미러 준비 경로를 거친다. 기존 매핑이 있는 경우 마커의 `prepare → mark_committed` 뒤 `_map_lpn`으로 새 주소를 연결하고, 이전 페이지 무효화와 지연 메타데이터 기록, 옛 역매핑 제거를 수행한다. 마커 정리 뒤 미러와 요청 완료 처리로 이어진다. 각 단계의 실효 동작은 활성화한 옵션에 달려 있다.

여기서 **커밋 마커가 RAM 표 갱신보다 먼저**라는 점을 눈여겨보자. 그 사이 멈추면 표만 봐서는 옛 주소가 최신처럼 보인다. 마커는 어느 방향으로 마저 처리할지 알려준다. 관찰 이벤트의 출력 순서를 NAND의 전기적 동작 시간으로 옮겨 적으면 안 된다.

`test_page_data.py`는 payload 모드에서 주 매핑 커밋 전에 목적지 내용이 준비되는지, 프로그램 실패 시 이전 값이 보존되는지를 살핀다. `write_page/read_page`의 바이트 검사와 `request_id`를 쓰는 메타데이터 재시도 검사는 별개의 실행 경로다.

## C11 실험: 실패한 쓰기를 공개하지 않기

```c
#include <assert.h>
#include <stdio.h>
static int publish(int current, int dest, int program_ok) {
    return program_ok ? dest : current;
}
int main(void) {
    const unsigned data[] = {0xAA, 0xBB};
    int map = publish(0, 1, 0);
    assert(data[map] == 0xAA);
    map = publish(map, 1, 1);
    printf("visible=%02X\n", data[map]);
    assert(data[map] == 0xBB);
}
```

`visible=BB`. 동기식 단일 작성자 예다. 비동기 구현에서 복사 도중 다른 쓰기가 개입하면 성공 여부 외에 원본 버전도 확인해야 한다. [[06 Race Condition과 GC의 오래된 매핑]] 참조.

> [!answer]- BB가 읽히는데 전원을 끄면 AA가 나올 수 있는 이유는?
> 여기서 바꾼 것은 실행 중의 표뿐이다. 영속성 계약과 복구 가능한 최신 기록을 따로 확인해야 한다.

## 출처와 읽을 곳

- [Cosmos+ · address_translation.c](https://freshliver.github.io/ocp-fw/address__translation_8c_source.html) `InvalidateOldVsa`와 `AddrTransWrite`.
- [Cosmos+ · request_transform.c](https://freshliver.github.io/ocp-fw/request__transform_8c_source.html) 주소 변환과 하위 요청 생성의 관계.
- [White-box · ssd_gc_lab/models.py](file:///C:/Users/nei11/venv/venv/GC/ssd_gc_lab/models.py) `write_lpn`의 overwrite 분기와 후처리.
- [White-box · tests/test_page_data.py](file:///C:/Users/nei11/venv/venv/GC/tests/test_page_data.py) `test_payload_is_programmed_before_primary_mapping_commit`과 실패 경로.

[[10 Concepts/FTL|FTL 기본 개념]] · [[SSD FTL-GC White-box Validation Lab|White-box 프로젝트]]
