---
title: 02 ELF와 디버그 심볼 및 최적화
aliases:
  - Debug Symbols
  - 펌웨어 빌드와 심볼
tags:
  - ssd
  - firmware
  - ftl
  - debugging
  - symbols
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source_type: technical-documentation-and-firmware
---

# 02 ELF와 디버그 심볼 및 최적화

[[01 최소 재현과 실패 판정 기준|이전 · Minimal Reproducer]]  ·  [[SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기#디버깅|디버깅 목차]]  ·  [[03 GDB 조건부 Breakpoint|다음 · Conditional Breakpoint]]

> [!question] 같은 소스인데 왜 조사하는 바이너리에 따라 보이는 변수가 달라질까?

## 주소에 이름을 돌려주는 파일

장애 기록에 `PC=0x1048`만 남았다고 하자. PC는 실행 위치를 가리키는 레지스터다. 숫자 하나로는 주소 변환 함수에서 멈췄는지, NAND 상태 검사에서 멈췄는지 알 수 없다. **그때 실행한 빌드**의 배치와 기계어, 디버그 정보를 함께 봐야 한다.

ELF는 실행 코드와 데이터, 여러 종류의 메타데이터를 담을 수 있는 파일 형식이다. 심볼 표는 함수나 전역 객체 이름과 주소를 연결한다. DWARF 같은 디버그 정보는 소스 줄, 타입, 특정 실행 위치에서 변수 값을 찾는 방법까지 기술할 수 있다. 보드에 올린 이미지에 이 정보가 없어도 대응하는 심볼 포함 ELF를 따로 보존할 수 있다.

## SSD 펌웨어에서 서로 다른 주소를 읽는 법

Cosmos+의 `logicalSliceMapPtr`을 보자. 포인터 변수 자체가 저장된 위치, 포인터가 가리키는 테이블 시작 주소, 그 배열에서 읽은 가상 슬라이스 번호는 서로 다르다. 심볼이 맞아도 VSA를 CPU 메모리 주소로 해석하면 엉뚱한 곳을 본다. 초기화 코드와 `memory_map.h`를 나란히 놓는 이유다.

사고 당시 ELF, 소스 리비전, 빌드 옵션과 링크 배치, 보드가 보고한 빌드 식별자를 한 묶음으로 보관한다. 재배치가 있다면 로드 기준 주소도 맞춘다. 새로 컴파일한 디버그 빌드는 현상을 다시 만드는 데 유용하지만 이미 수집한 PC를 해석하는 원본은 아니다.

## C11 실습: 최적화가 바꾸는 관찰 가능성

같은 소스로 두 파일을 만들어 보자. 여기서는 Linux 또는 WSL의 호스트 예제를 가정한다.

```c
#include <assert.h>
#include <stdio.h>
static unsigned block_of(unsigned ppn) {
    unsigned block = ppn / 4u;
    return block;
}
int main(int argc, char **argv) {
    (void)argv;
    unsigned ppn = (unsigned)argc + 7u;
    unsigned victim = block_of(ppn);
    printf("ppn=%u block=%u\n", ppn, victim);
    assert(victim == ppn / 4u);
}
```

```sh
gcc -std=c11 -g -Og demo.c -o demo-debug
gcc -std=c11 -g -O2 demo.c -o demo-opt
readelf -S demo-debug
nm -n demo-opt
objdump -d -S demo-opt
```

인자 없이 실행하면 일반적인 셸에서 `ppn=8 block=2`가 나온다. `-g`는 디버그 정보 생성, `-Og`는 디버깅을 고려한 최적화다. `-O2`에서는 함수가 호출부에 합쳐지거나 변수가 상수나 레지스터로만 표현될 수 있다. `<optimized out>`은 그 위치에서 값을 복원하기 어렵다는 뜻이지 0이 아니다. `block_of` 심볼이 남는지는 컴파일러와 옵션에 따라 달라진다.

## White-box에서 같은 실수를 피하려면

Python의 `models.py` 줄 번호만 적으면 나중에 수정된 파일에서 다른 문장을 보게 된다. 함수 이름, 재현 입력, 테스트 이름과 소스 버전을 같이 남긴다. 병렬 결과의 `run_id`와 `plan`은 어떤 실행을 해석하는지 돕지만 ELF나 코드 버전의 대체물이 아니다. `plan.configuration.host_prog_us`와 `plan.topology.metadata_us`를 먼저 대조하자.

> [!answer]- 최적화를 끄니 문제가 사라졌다. 컴파일러 결함일까?
> 아직 모른다. 명령 배치와 타이밍, 초기화되지 않은 값의 영향도 달라질 수 있다. 원본의 명령어와 상태를 확보하고 한 가지 옵션씩 바꿔 비교한다.

## 출처와 읽을 곳

- [GCC · Debugging Options](https://gcc.gnu.org/onlinedocs/gcc/Debugging-Options.html) `-g`와 `-Og`의 용도.
- [GDB · Optimized-Code](https://sourceware.org/gdb/current/onlinedocs/gdb/Optimized-Code.html) 소스와 명령어 대응의 한계.
- [GDB · Files](https://sourceware.org/gdb/current/onlinedocs/gdb/Files.html) 실행 파일과 심볼 지정.
- [Cosmos+ · memory_map.h](https://freshliver.github.io/ocp-fw/memory__map_8h_source.html) 펌웨어 메모리 배치.
- [Cosmos+ · address_translation.c](https://freshliver.github.io/ocp-fw/address__translation_8c_source.html) `InitAddressMap`과 매핑 포인터 초기화.
- [White-box · results/parallel_nand_mvp/program_mapping_boundary.json](file:///C:/Users/nei11/venv/venv/GC/results/parallel_nand_mvp/program_mapping_boundary.json) 재현할 구성과 실행 식별자.

[[10 Concepts/FTL|FTL 기본 개념]] · [[SSD FTL-GC White-box Validation Lab|White-box 프로젝트]]
