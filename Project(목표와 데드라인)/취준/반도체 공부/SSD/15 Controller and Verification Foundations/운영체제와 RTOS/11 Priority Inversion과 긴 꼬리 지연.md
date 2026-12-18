---
title: 11 Priority Inversion과 긴 꼬리 지연
aliases:
  - Priority Inversion
  - 우선순위 역전과 상속
tags:
  - ssd
  - firmware
  - operating-systems
  - priority-inversion
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 11 Priority Inversion과 긴 꼬리 지연

[[10 Atomic Operation과 큐 위치 예약|이전 · Atomic Operation]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#운영체제와 RTOS|운영체제와 RTOS 목차]]  ·  [[12 Deadlock과 펌웨어 진행 보장|다음 · Deadlock]]

> [!question] 관련 없는 통계 작업이 어떻게 읽기 지연을 늘릴까?

## 빠른 읽기가 느린 통계 작업을 기다리는 이유

단일 코어에서 세 태스크가 선점형으로 동작한다고 하자. H는 지연에 민감한 읽기, M은 주기적인 통계 집계, L은 GC다. 우선순위는 H > M > L이고 H와 L만 X의 매핑 잠금을 쓴다. L이 잡은 잠금 때문에 H가 기다리는 동안 M이 L을 밀어낸다면, H는 자기보다 낮고 데이터도 공유하지 않는 M의 실행 시간에 영향을 받는다. 이것이 우선순위 역전의 전형적인 모습이다.

높은 우선순위는 **실행 가능한 작업들 사이에서** 의미가 있다. H가 아무리 급해도 잠금을 기다리며 Blocked이면 선택되지 않는다. 그래서 H의 우선순위만 올려도 문제가 그대로 남을 수 있다.

## 2 µs가 10 µs로 늘어나는 과정

시각 0에서 L은 잠금을 풀기까지 CPU 시간이 2 µs 더 필요하다. 바로 이때 H가 잠금을 요청해 막히고 M은 8 µs 동안 실행할 준비가 되었다. H는 잠금을 얻은 뒤 1 µs면 끝난다. 문맥 전환 비용은 생략한다.

| 구간 | 상속 없음 | 우선순위 상속 적용 |
|---|---|---|
| 0~2 µs | M이 먼저 2 µs 실행 | L이 H의 우선순위로 실행 후 해제 |
| 2~3 µs | M이 계속 실행 | H가 읽기 준비 완료 |
| 3~8 µs | M이 남은 작업을 마침 | M 실행 |
| 8~11 µs | L이 2 µs 실행 후 H가 1 µs 실행 | M이 남은 작업을 마침 |

우선순위 상속(priority inheritance)은 대기 중인 높은 우선순위 태스크를 위해 잠금 소유자의 실행 우선순위를 잠시 높이는 방법이다. Zephyr 뮤텍스 문서에서 상속 상한과 여러 잠금이 있을 때의 제약도 확인하자. 아래 계산은 잠금 하나, 우선순위 제한 없음, 추가 태스크 없음이라는 조건에 한정한다.

```c
#include <assert.h>
#include <stdio.h>

static unsigned finish(int inherit, unsigned medium) {
    unsigned owner_left = 2, read_work = 1;
    unsigned interference = inherit ? 0u : medium;
    return interference + owner_left + read_work;
}

int main(void) {
    unsigned plain = finish(0, 8), boosted = finish(1, 8);
    assert(plain == 11 && boosted == 3);
    printf("plain=%u inherited=%u\n", plain, boosted);
}
```

`plain=11 inherited=3`이다. 전체 CPU 일의 양은 11 µs로 같다. 완료 시점이 앞당겨진 쪽이 H다. L이 잠금을 가진 채 NAND 완료를 기다리느라 실행 자체가 불가능하면 우선순위를 올려도 그 장치 대기 시간은 남는다.

## 실제 펌웨어와 측정 결과 잇기

DeepFlash 5.2절은 같은 LBA의 잠금 경쟁으로 NVMQ 작업자가 멈추는 비용을 줄이기 위해 소유자에게 요청을 전달하는 방법을 설명한다. 이 경우 소유자가 가진 일을 대신 전달받아 처리하는 구조와, 커널이 소유자의 우선순위를 올리는 구조를 구별해야 한다. 논문에서 그 잠금에 Zephyr식 우선순위 상속을 적용했다는 뜻은 아니다.

SSD Mini Lab의 rand_write QD32에서 p99가 컸다는 관찰로 돌아가자. 내부 잠금이 원인이라는 가설을 검증하려면 기다리기 시작한 시각, 소유자 ID, 소유자가 준비됐지만 실행되지 않은 시간, 실제 해제 시각이 필요하다. 호스트의 지연 분포만 있을 때는 메커니즘을 특정할 수 없다.

## 스스로 확인하기

1. M이 없다면 상속 전후 H의 완료 시각은?
2. H가 오래 기다렸지만 L은 내내 실행 중이었다. M에 의한 역전부터 의심할까?

> [!answer]- 해설
> 1. 두 경우 모두 3 µs다. 상속은 소유자에게 필요한 작업 자체를 없애지 않는다.
> 2. 우선 보호 구간 자체가 너무 긴지, 안에서 장치를 폴링하는지 확인한다. 이 예의 핵심 증거는 실행 가능한 소유자를 M이 밀어낸 시간이다.

## 출처와 읽을 곳

- [Zephyr · Mutexes](https://docs.zephyrproject.org/latest/kernel/services/synchronization/mutexes.html) Priority Inheritance 절에서 소유자의 임시 우선순위와 제약을 본다.
- [Zephyr · Scheduling](https://docs.zephyrproject.org/latest/kernel/services/scheduling/index.html) Ready 상태와 실제 실행 대상의 관계를 확인한다.
- [Zhang 등 · DeepFlash, FAST 2020](https://files.usenix.org/s3fs-public/cdn/fast20-zhang_jie.pdf) 5.2절의 잠금 경쟁과 소유자에게 작업을 넘기는 방식을 대조한다.

[학습 주제의 출발점](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63) · C11 예제는 PC에서 실행 순서와 결과를 확인하는 모형이다. 실제 RTOS나 보드의 실행 시간을 측정하지 않는다.
