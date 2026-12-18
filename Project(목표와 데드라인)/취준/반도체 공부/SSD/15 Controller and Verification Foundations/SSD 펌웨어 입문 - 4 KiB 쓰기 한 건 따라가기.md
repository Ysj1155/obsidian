---
title: SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기
aliases:
  - SSD 펌웨어
  - SSD Firmware 입문
tags:
  - ssd
  - firmware
  - controller
  - ssd-validation
type: learning-module
status: growing
domain: SSD Firmware
created: 2026-12-18
updated: 2026-12-18
source: "https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63"
source_type: shared-conversation
related_projects:
  - ssd-mini-lab
  - ftl-gc-whitebox-lab
---

# SSD 펌웨어 입문 - 4 KiB 쓰기 한 건 따라가기

호스트가 SSD에 **쓰기**를 요청했는데, PCIe에서는 SSD가 호스트 메모리를 **읽는다**. 왜 방향이 뒤집힐까?

호스트는 SSD에 저장할 데이터를 자기 메모리에 준비해 둔다. SSD는 그 데이터를 가져와야 한다. 그래서 저장장치 입장에서는 쓰기 명령을 처리하면서, 전송 단계에서는 호스트 메모리를 읽는다. [[NVMe#4. 4 KiB READ를 한 요청으로 추적하기|같은 크기의 읽기 예제]]에서는 SSD가 읽은 데이터를 호스트 메모리에 써 준다.

**SSD 펌웨어**는 컨트롤러 안의 프로세서가 실행하는 소프트웨어다. 하드웨어에 일을 맡기고, 그동안 요청이 어디까지 진행됐는지 기억하며, 완료나 오류가 돌아오면 다음 동작을 결정한다. 어떤 단계를 전용 회로가 맡는지는 제품마다 다르다.

> [!tip] 첫 회독
> 1절에서 데이터의 이동 방향을 따라가고, 2절의 다섯 질문을 읽은 뒤 3절에서 마지막으로 읽힐 값을 맞혀 보자. 4절의 용어표는 막히는 단어가 있을 때 펼치면 된다.

## 1. 쓰기 요청 하나를 따라가 보자

일반적인 로컬 [[NVMe]] over [[PCIe]] 경로를 가정한다. 호스트가 논리 블록 하나에 512 B를 저장하는 공간(namespace)에 `SLBA=200`, `NLB=7`로 Write를 보낸다. NLB는 0부터 세므로 **LBA 200~207, 총 8 × 512 B = 4 KiB**를 덮어쓴다. 이 명령에 식별자 `CID=17`을 붙이자.

| 순서 | 누가 무엇을 하는가 | 여기서 확인할 것 |
|---|---|---|
| 1. 제출 | 호스트 드라이버가 제출 큐(SQ)에 명령을 쓴다. PRP로 데이터가 있는 호스트 메모리 페이지를 가리킨다. | LBA는 저장할 위치, PRP는 가져올 데이터의 위치다. |
| 2. 알림 | 드라이버가 장치에 명령 내용이 보이도록 한 뒤 SQ tail doorbell 레지스터에 새 꼬리 위치를 쓴다. | 초인종에 해당하는 doorbell에는 큐 위치가 들어간다. 4 KiB 본문은 여전히 호스트에 있다. |
| 3. 전송 | 컨트롤러가 명령을 가져오고 DMA로 호스트 버퍼에서 데이터를 읽는다. | 전송이 끝날 때까지 해당 버퍼를 다른 용도로 쓰면 안 된다. |
| 4. 내부 처리 | 예시 모델에서는 [[10 Concepts/FTL\|FTL(플래시 변환 계층)]]이 새 물리 위치를 확보하고, [[ECC]] 보호 정보를 붙여 NAND에 기록한 뒤 최신 매핑을 바꾼다. | 기록 실패 때 어떤 주소로 읽어야 하는가? 이전 버전을 언제 버려도 되는가? |
| 5. 완료 | 컨트롤러가 완료 큐(CQ)에 결과를 쓴다. 호스트는 인터럽트나 폴링으로 이를 확인하고 CQ head doorbell을 갱신한다. | 호스트는 SQ 식별자와 CID를 함께 보고 어떤 명령이 끝났는지 찾고, 상태 코드로 성공 여부를 판단한다. |

1~3단계와 5단계는 [NVMe over PCIe 규격의 명령 처리 흐름](https://nvmexpress.org/wp-content/uploads/NVMe-over-PCIe-Transport-Specification-1_0-2021.06.02-Ratified-1.pdf)과 [SPDK의 큐 예제](https://spdk.io/doc/nvme_spec.html)를 참고했다. 4단계는 순서를 이해하려고 단순화했다. 실제 장치에서는 전송과 주소 할당이 겹칠 수 있고 4 KiB가 NAND 페이지 한 장에 대응한다는 보장도 없다.

> [!important] 어느 작업이 끝났을까?
> **DMA 완료**는 해당 전송이 끝났다는 뜻이다. **CQ 성공**은 장치가 명령을 성공으로 보고했다는 뜻이다. 휘발성 쓰기 캐시를 쓰면 일반 쓰기 성공 뒤에도 전원 손실로 데이터가 사라질 수 있다.
>
> 쓰기에 **FUA**를 지정하면 해당 쓰기를 비휘발성 저장소에 반영한 뒤 성공을 보고해야 한다. **Flush**는 범위와 순서 조건에 해당하는 앞선 쓰기를 비휘발성 저장소에 반영하도록 요청한다. 전원 손실 보호 설계도 함께 살핀다. [[SSD 전력 손실 보호 원리|PLP]] · [Linux 쓰기 캐시 제어 문서](https://docs.kernel.org/block/writeback_cache_control.html)

## 2. 펌웨어를 읽을 때 먼저 던질 다섯 질문

### DMA가 데이터를 옮기는 동안 누가 버퍼를 써도 될까?

DMA(Direct Memory Access)는 CPU가 데이터를 한 단어씩 복사하는 일을 하드웨어에 맡긴다. 펌웨어 쪽에는 요청 ID, 버퍼 위치, 길이, 진행 상태를 기억하는 일이 남는다. 이 정보를 담은 작업 지시서를 **descriptor**라고 부른다.

`CID=17`이 쓰는 내부 버퍼를 `B3`이라고 하자. 전송을 시작하자마자 B3를 빈 목록에 돌려주면 다음 요청이 같은 버퍼를 가져갈 수 있다. DMA가 끝난 뒤에도 NAND 쪽에서 B3를 계속 읽는다면 그 작업까지 끝나야 재사용할 수 있다. 그래서 코드에서 **마지막 사용자가 언제 소유권을 놓는가**를 찾는다. [Linux DMA 가이드](https://docs.kernel.org/core-api/dma-api-howto.html)

### Interrupt와 polling은 각각 누가 누구에게 쓰는가?

- **Interrupt**는 하드웨어가 CPU에 처리할 일이 있음을 알린다. 컨트롤러 내부에서는 DMA 엔진이 펌웨어를 실행하는 코어에 완료를 알릴 수 있다.
- **Polling**은 CPU가 완료 표시를 반복해서 확인한다. 자주 확인할수록 확인에 드는 CPU 시간도 커진다.
- 호스트 쪽에서는 SSD가 **MSI-X**로 호스트 CPU에 알리거나, 드라이버가 CQ를 폴링할 수 있다. 한 번의 알림에 여러 완료가 쌓여 있을 수 있다. [Linux NVMe PCI 엔드포인트 예제](https://www.kernel.org/doc/html/v6.14/nvme/nvme-pci-endpoint-target.html)

### Ring buffer는 큐의 끝에 도착하면 어떻게 할까?

배열 끝에서 다시 0번으로 돌아간다. 아래는 쓰기 위치를 `w`, 읽기 위치를 `r`로 둔 **내부 큐 예제**다. 네 칸 중 한 칸을 비워 두어 가득 찬 상태와 빈 상태를 구분한다.

| 사건 | r | w | 다음에 꺼낼 순서 |
|---|---|---|---|
| 시작 | 0 | 0 | 비어 있음 |
| A, B, C를 넣음 | 0 | 3 | A, B, C. 다음 쓰기 위치가 r과 겹쳐 가득 참 |
| A를 꺼냄 | 1 | 3 | B, C |
| D를 3번에 넣음 | 1 | 0 | B, C, D. 다시 가득 참 |

이 방식에서 `r == w`이면 비었고, `(w + 1) % 4 == r`이면 가득 찼다. 가득 차면 새 요청을 기다리게 한다. [[02 Valid Ready Handshake와 Backpressure|Backpressure]]와 이어지는 지점이다. 이 큐의 용량은 3건이다. [[Queue Depth|fio의 QD]]나 NVMe 큐 크기는 별도로 정한다. [Linux 원형 버퍼 설명](https://docs.kernel.org/core-api/circular-buffers.html)

### Race condition은 두 작업이 정확히 동시에 실행돼야 생길까?

한 코어에서 두 작업을 번갈아 실행해도, 한쪽이 읽어 둔 정보가 그 사이에 낡을 수 있다. 3절에서 GC가 복사한 데이터를 예로 살펴본다.

### Memory barrier가 필요한 순간은 언제일까?

생산자가 큐에 요청 내용을 채우고 쓰기 위치를 갱신한다. 소비자가 새 위치를 먼저 보고 슬롯에서는 지난 요청을 읽으면, 비어 있던 큐에서 엉뚱한 명령이 출발한다.

**메모리 배리어**는 정해진 범위의 메모리 접근 사이에 순서 제약을 건다. CPU끼리 공유하는 단일 생산자·단일 소비자 큐라면 생산자는 내용을 쓴 뒤 위치를 release로 공개하고, 소비자는 acquire로 그 위치를 확인한 뒤 내용을 읽는 방법이 있다.

장치와 공유하는 DMA 버퍼나 MMIO 레지스터에는 플랫폼에 맞는 동기화와 접근 함수가 필요하다. 캐시 일관성이 유지돼도 서로 다른 위치에 쓴 값의 관찰 순서는 따로 따져야 한다. C의 `volatile`만으로 원자성이나 이 순서를 보장할 수 없다. [GCC volatile 설명](https://gcc.gnu.org/onlinedocs/gcc/Volatiles.html) · [Linux 장치 접근 지침](https://docs.kernel.org/driver-api/device-io.html)

## 3. 복사는 성공했는데 왜 옛값이 읽힐까?

[[SSD FTL-GC White-box Validation Lab|FTL-GC Lab]]의 페이지 매핑 개념을 빌린 사고실험이다. 여기서는 앞의 4 KiB 범위를 내부 논리 페이지 하나 X로 가정한다. [[LBA LPN PPN]]에서 주소 단위를 다시 볼 수 있다.

| 시점 | GC 작업 | 호스트 쓰기 처리 | X가 가리키는 위치 |
|---|---|---|---|
| 0 | 블록을 비우려고 P100의 옛값 A를 읽는다. | | P100 |
| 1 | A를 P300으로 복사하는 중이다. | 새 값 B를 P245에 기록하고 매핑을 갱신한다. | P245 |
| 2 | 복사가 끝나자 X의 매핑을 P300으로 바꾼다. | | P300 |

**이제 X를 읽으면 무엇이 나올까?** 세 위치의 데이터가 모두 ECC 검사를 통과했다면 어디부터 디버깅해야 할까?

> [!answer]- 해설과 재현 방법
> P300에는 A가 들어 있다. 호스트가 쓴 최신 값 B는 P245에 멀쩡히 남아 있어도 읽기 경로가 P300을 선택한다. ECC는 이 상황에서 어떤 값이 최신인지 판정해 주지 않는다.
>
> GC가 매핑을 바꾸기 직전에 현재 위치와 버전이 복사를 시작할 때와 같은지 확인한다. **확인과 갱신을 한 번에 보호**해야 한다. 따로 처리하면 그 사이에 새 쓰기가 끼어들 수 있다. 달라졌다면 GC가 만든 낡은 복사본을 최신으로 등록하지 않고 정리한다.
>
> 테스트에서는 GC가 A를 읽은 직후 멈추고 호스트 쓰기 B를 완료시킨 뒤 GC를 재개한다. 기대값은 X를 읽었을 때 B가 나오고, 매핑이 P245를 유지하며, 쓰이지 않은 복사본이 회수 대상으로 처리되는 것이다. 실제 프로젝트에서 이 버그가 발견됐다는 뜻은 아니다.

**디버깅 연습**으로 로그에 `시간 / 작업 주체 / X / 이전 PPN / 새 PPN / 버전`을 적어 보자. C로 만든 작은 모델이라면 GDB에서 해당 매핑 값에 watchpoint를 걸고 바뀔 때마다 `bt`로 호출 경로를 확인할 수 있다. [GDB Watchpoints](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Set-Watchpoints.html) · [SPDK FTL의 데이터 이동과 복구 사례](https://spdk.io/doc/ftl.html)

[[SSD Mini Lab 프로젝트 허브|Mini Lab]]의 p99 상승만으로는 위 순서가 발생했는지 알 수 없다. [[Resource Contention MVP]]에서는 자원을 기다린 시간을, [[External SSD Data Integrity]]에서는 읽어 온 값이 기대값과 맞는지를 본다. **느린 요청**과 **틀린 데이터를 반환한 요청**을 각각 어떤 측정으로 찾을지 구분해 보자.

## 4. 공유 대화의 일곱 분야 빠른 사전

### C 언어

**SSD 펌웨어 C 언어 심화**는 아래 01~08 순서로 읽는다. 01~03에서는 메모리에 무엇이 놓이는지, 04~06에서는 장치와 안전하게 값을 주고받는 법을, 07~08에서는 비동기 요청을 끝까지 추적하는 법을 배운다.

| 용어 | 코드에서 확인할 것 |
|---|---|
| [[01 Pointer와 요청 객체의 수명\|01 Pointer]] | 포인터로 슬롯을 찾고, 같은 주소가 다른 요청에 배정되는 순간을 추적한다. |
| [[02 Memory Alignment와 DMA 버퍼 정렬\|02 Memory Alignment]] | DMA 버퍼의 첫 주소와 배열 원소 간격을 따로 검사한다. |
| [[03 Padding과 구조체 레이아웃\|03 Padding]] | 구조체 오프셋과 크기를 측정하고, 저널에 기록할 바이트를 직접 정한다. |
| [[04 Bit Operation과 명령 필드\|04 Bit Operation]] | 마스크로 한 필드만 바꾸고 다른 비트가 보존됐는지 검사한다. |
| [[05 Volatile과 장치 레지스터\|05 Volatile]] | 완료 레지스터를 읽으며 접근, 동기화, 타임아웃을 구분한다. |
| [[06 Undefined Behavior와 요청 범위 검사\|06 Undefined Behavior]] | 경계를 벗어난 접근과 잘못된 길이 계산을 입력 단계에서 막는다. |
| [[07 Function Pointer와 완료 콜백\|07 Function Pointer]] | DMA 완료 순서가 바뀌어도 콜백이 올바른 요청을 갱신하게 한다. |
| [[08 Memory Pool과 요청 슬롯 관리\|08 Memory Pool]] | 풀 고갈, 이중 반납, 늦게 도착한 완료를 재현한다. |

> [!example]- 예제 실행 환경과 복습 방법
> 각 노트의 C 코드 블록은 독립 실행형이다. 먼저 출력값을 예상한 뒤 결과와 비교하고, 확인 문제를 푼 다음 해설을 펼친다. 복습할 때는 01의 잘못된 슬롯 재사용을 08에서 어떻게 검출하는지 설명해 보자.
>
> WSL의 GCC 13.3에서 C11 기준으로 8개 예제를 실행했다. 일반 빌드와 최적화 및 AddressSanitizer·UndefinedBehaviorSanitizer 적용 빌드를 검사했다. 실제 보드의 DMA, 인터럽트, 전원 차단은 모델에 포함하지 않았다.
>
> 로컬에서 예제 하나를 `example.c`로 실행할 때 쓰는 명령은 `gcc -std=c11 -Wall -Wextra -Wpedantic -O0 example.c -o example`과 `./example`이다.

### 컴퓨터 구조

- **Arm**은 컨트롤러 코어에 쓰일 수 있는 프로세서 아키텍처 계열이다. CPU 레지스터는 연산 중인 값을 담고, 장치 레지스터에는 명령이나 상태를 담을 수 있다. 장치 레지스터를 주소 공간에 배치해 접근하는 방식이 **MMIO**다.
- **캐시**는 자주 접근하는 데이터의 사본을 가까이 둔다. **캐시 일관성**은 여러 참여자가 같은 위치의 사본을 일관되게 보도록 하는 성질이다. DMA 장치가 그 범위에 포함되는지 확인한다. [[DRAM]] · [[PCIe]]

**컴퓨터 구조 심화 9편** · 호스트가 보낸 4 KiB 쓰기를 SSD 코어가 받아서 데이터를 확인할 때까지 따라간다. 01~03은 명령, 04~05는 데이터, 06~07은 이벤트와 대기, 08~09는 순서와 사본을 다룬다.

| 노트 | 읽고 설명할 질문 |
|---|---|
| [[01 Arm과 SSD 컨트롤러의 역할 분담\|01 Arm]] | C로 작성한 FTL은 어디서 실행되고 데이터는 누가 옮길까? |
| [[02 Register와 명령 슬롯\|02 Register]] | 명령 슬롯 번호를 읽은 뒤에도 장치 상태가 바뀔 수 있을까? |
| [[03 MMIO와 장치 주소 공간\|03 MMIO]] | 슬롯 3의 명령을 읽으려면 어느 주소에 몇 번 접근할까? |
| [[04 Cache와 FTL 데이터 버퍼\|04 Cache]] | FTL 버퍼에 적중했는데 CPU 캐시에서는 빗나갈 수 있을까? |
| [[05 DMA와 4 KiB 데이터 이동\|05 DMA]] | 호스트가 Write를 보냈는데 왜 SSD 코드는 Rx라고 할까? |
| [[06 Interrupt와 컨트롤러 상태 전이\|06 Interrupt]] | PCIe 링크가 내려가면 펌웨어의 실행 경로는 어떻게 달라질까? |
| [[07 Polling과 DMA 큐의 대기 조건\|07 Polling]] | DMA 큐에 한 칸 남았을 때 왜 새 명령을 못 넣을까? |
| [[08 Memory Barrier와 명령 공개 순서\|08 Memory Barrier]] | 장치가 준비 표시만 먼저 보면 어떤 주소를 읽게 될까? |
| [[09 Cache Coherency와 DMA 버퍼 소유권\|09 Cache Coherency]] | DMA가 끝났는데 CPU가 예전 값을 읽는 이유는 뭘까? |

> [!example]- 공개 펌웨어와 예제를 함께 읽는 방법
> [Cosmos+ 보드 구성도](https://raw.githubusercontent.com/Cosmos-OpenSSD/Cosmos-plus-OpenSSD/master/doc/Cosmos%2B%20OpenSSD%202017%20Tutorial.pdf#page=30)에서 코어와 하드웨어를 찾고, [host_lld.c](https://freshliver.github.io/ocp-fw/host__lld_8c_source.html)에서 `get_nvme_cmd`, `set_auto_rx_dma`, `dev_irq_handler`를 차례로 검색한다. 세 함수는 명령 수신, 데이터 이동 요청, 예외 경로를 보여 준다. 링크 변화는 정상 쓰기마다 일어나는 단계가 아니다.
>
> 각 편의 C11 예제는 일반 PC에서 실행할 수 있다. 예제 속 주소와 사건은 모형이며 실제 장치에 접근하지 않는다. Linux와 SPDK 자료는 호스트 쪽 비교 자료로 읽는다.

### 운영체제와 RTOS

- **RTOS**는 시간 제약이 있는 작업을 관리하는 운영체제다. 스케줄러가 다음에 실행할 태스크를 고르고, 문맥 전환 때 기존 실행 상태를 저장하고 다음 작업의 상태를 복원한다. 펌웨어가 자체 이벤트 루프를 쓰는 경우도 있다.
- **Mutex**는 소유자가 잠그고 푸는 방식으로 공유 데이터 접근을 보호한다. **Semaphore**는 남은 자원 수나 이벤트를 전달하는 데 쓴다. 서로가 가진 자원을 놓기만 기다리며 진행하지 못하면 **deadlock**이다.
- **Atomic operation**은 해당 연산이 다른 참여자에게 중간 단계 없이 보이도록 한다. 매핑 읽기와 쓰기가 각각 원자적이어도 그 사이에 다른 작업이 끼어들 수 있다. 3절에서 둘을 함께 보호한 이유다.

**운영체제와 RTOS 심화 12편** · 4 KiB 쓰기와 GC가 같은 자원을 요구할 때 누가 먼저 실행되고, 무엇을 기다리며, 누가 결과를 공개하는지 따라간다.

| 노트 | 읽고 설명할 질문 |
|---|---|
| [[01 OS와 RTOS의 시간 제약\|01 OS와 RTOS]] | 평균 응답이 더 빠른데도 기한을 놓칠 수 있을까? |
| [[02 Process와 Thread 그리고 펌웨어 Task\|02 Process와 Thread]] | 동시에 32건을 처리하려면 태스크도 32개여야 할까? |
| [[03 Scheduling과 NAND 작업 선택\|03 Scheduling]] | 우선순위가 높은 읽기가 왜 바로 시작되지 않을까? |
| [[04 Context Switch와 완료 인터럽트\|04 Context Switch]] | 인터럽트가 들어오면 언제나 다른 태스크가 실행될까? |
| [[05 Message Queue와 요청 전달\|05 Message Queue]] | 큐에 슬롯 번호를 보낸 뒤 바로 재사용해도 될까? |
| [[06 Race Condition과 GC의 오래된 매핑\|06 Race Condition]] | GC 복사가 성공했는데 어떻게 새 데이터가 사라질까? |
| [[07 Mutex와 매핑 보호\|07 Mutex]] | 매핑을 보호할 때 어디서 잠그고 어디서 풀어야 할까? |
| [[08 Semaphore와 요청 슬롯 수\|08 Semaphore]] | 완료 알림 하나가 완료 요청 한 건을 뜻할까? |
| [[09 Critical Section과 Spinlock\|09 Spinlock]] | 인터럽트를 막았는데도 왜 빈 슬롯을 두 번 꺼낼 수 있을까? |
| [[10 Atomic Operation과 큐 위치 예약\|10 Atomic Operation]] | 원자적으로 번호를 받으면 그 슬롯의 내용도 준비됐을까? |
| [[11 Priority Inversion과 긴 꼬리 지연\|11 Priority Inversion]] | 관련 없는 통계 작업이 어떻게 읽기 지연을 늘릴까? |
| [[12 Deadlock과 펌웨어 진행 보장\|12 Deadlock]] | 요청 처리가 멈췄을 때 누구의 진행을 확인해야 할까? |

> [!example]- 실제 코드와 실습을 함께 읽는 방법
> [Cosmos+의 요청 스케줄러](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html)에서 `SyncAvailFreeReq`를 찾고, [DeepFlash 논문](https://files.usenix.org/s3fs-public/cdn/fast20-zhang_jie.pdf) 5.1~5.2절에서 여러 작업자가 같은 큐와 주소를 다루는 방법을 본다. 둘 다 연구용 구현이다. FreeRTOS와 Zephyr는 커널 동작을 비교하기 위한 자료다.
>
> 3절의 X → P100 사례부터 복습하려면 06, 07, 10편 순서로 읽는다. 예제는 C11을 지원하는 Linux에서 `gcc -std=c11 -Wall -Wextra -pthread example.c -o example`로 빌드하고 `./example`로 실행한다.

### NVMe와 PCIe

[[NVMe]]는 명령과 완료의 규칙을 정하고 [[PCIe]]는 이 예제의 전송 경로를 제공한다. **SQ/CQ**는 명령과 결과를 각각 담고 **doorbell**은 큐 위치를 알린다. **PRP**는 데이터 버퍼를 찾는 단서이고 **MSI-X**는 완료를 알리는 한 방법이다. 1절의 표를 가리고 이 다섯 용어를 순서대로 말해 보자.

**NVMe와 PCIe 심화 17편** · 먼저 [[NVMe]]에서 명령을 해독하고 [[PCIe]]에서 같은 요청을 패킷으로 바꿔 본다. 예시 경로는 호스트 메모리에 큐를 둔 로컬 NVMe다. 512 B 블록 8개를 읽고 방향을 바꿔 쓸 때 무엇이 달라지는지 따라간다.

| 노트 | 읽고 설명할 질문 |
|---|---|
| [[01 PCIe Link Training과 LTSSM\|01 Link Training]] | 링크가 올라왔는데 왜 NVMe 명령을 못 보낼까? |
| [[02 PCIe BAR와 Bus Master 및 DMA 주소\|02 BAR와 Bus Master]] | 레지스터는 읽히는데 SSD가 SQ를 못 읽는 이유는? |
| [[03 NVMe Controller 초기화와 Admin Queue\|03 Controller 초기화]] | 첫 명령을 보내기 전에 큐를 어떻게 만들까? |
| [[04 Identify와 Namespace 및 LBA Format\|04 Identify]] | NLB가 7인데 왜 4 KiB일 수도 32 KiB일 수도 있을까? |
| [[05 IO SQ와 CQ 생성 및 Queue Depth\|05 SQ와 CQ]] | SQ 2번을 CQ 1번에 연결하면 완료를 어떻게 찾을까? |
| [[06 NVMe SQE와 Read Write 명령 해독\|06 SQE]] | 명령 64바이트에서 주소와 길이를 어떻게 복원할까? |
| [[07 Doorbell과 원형 큐의 공개 순서\|07 Doorbell]] | tail이 7에서 1이 되면 몇 건을 제출한 걸까? |
| [[08 PRP와 페이지 경계 및 PRP List\|08 PRP]] | 똑같은 4 KiB 요청에 포인터가 두 개 필요한 이유는? |
| [[09 SGL과 분산 버퍼 검증\|09 SGL]] | 서로 떨어진 두 메모리 구간을 어떻게 기술할까? |
| [[10 PCIe TLP와 Memory Read Write 및 Completion\|10 TLP]] | SSD가 Read 결과를 보낼 때 왜 Memory Write를 쓸까? |
| [[11 PCIe MPS와 MRRS 및 전송 분할\|11 MPS와 MRRS]] | 4 KiB 한 건이 왜 16개보다 많은 패킷으로 나뉠까? |
| [[12 PCIe Flow Control과 Tag 및 Replay\|12 Flow Control과 Replay]] | 링크에 대역폭이 남아도 전송을 멈추는 이유는? |
| [[13 NVMe CQE와 Phase Tag 및 Status\|13 CQE와 Phase Tag]] | 오래된 슬롯과 새 완료를 어떻게 구별할까? |
| [[14 MSI-X와 Polling 및 Interrupt Coalescing\|14 MSI-X와 Polling]] | 완료가 4개인데 인터럽트가 한 번만 와도 될까? |
| [[15 Flush와 FUA 및 쓰기 영속성\|15 Flush와 FUA]] | 어느 쓰기까지 전원 복구 후 남아야 할까? |
| [[16 PCIe AER와 NVMe Timeout 및 Reset\|16 AER와 Reset]] | 타임아웃 뒤 쓰기가 실행됐는지 판정할 수 있을까? |
| [[17 PCIe ASPM과 NVMe APST\|17 ASPM과 APST]] | 유휴 후 첫 요청만 늦으면 어떤 가설을 나눌까? |

> [!example]- 규격과 소스 코드를 함께 읽는 방법
> [Base 2.3](https://nvmexpress.org/wp-content/uploads/NVM-Express-Base-Specification-Revision-2.3-2025.08.01-Ratified.pdf)에서 공통 동작, [NVM Command Set 1.2](https://nvmexpress.org/wp-content/uploads/NVM-Express-NVM-Command-Set-Specification-Revision-1.2-2025.08.01-Ratified.pdf)에서 Read와 Write, [PCIe Transport 1.0](https://nvmexpress.org/wp-content/uploads/NVMe-over-PCIe-Transport-Specification-1_0-2021.06.02-Ratified-1.pdf)에서 doorbell과 인터럽트를 확인한다. 여기서는 세 문서가 다루는 공통적인 로컬 경로를 선택했다. 적용 장치의 규격 버전과 지원 기능은 별도로 확인한다.
>
> Cosmos+는 공개 연구용 SSD 구현이다. Linux host는 상대편 드라이버, Linux endpoint target은 장치 역할의 별도 구현이다. PCIe 링크 동작은 컨트롤러의 하드웨어 IP가 맡기도 한다. 각 편의 C11 계산 예제는 PC에서 `gcc -std=c11 -Wall -Wextra example.c -o example`로 빌드해 `./example`로 실행한다. 장치에 명령을 보내거나 실제 패킷을 측정하지 않는다.

### NAND Flash

- **Channel, die, plane**은 각각 컨트롤러와 NAND 사이의 통신 경로, 칩 하나, 다이 내부의 메모리 구역을 가리킨다. 병렬 실행 가능 여부는 자원 공유와 명령 제약에 달려 있다.
- **P/E cycle**은 프로그램과 지우기 반복을 세는 단위다. **Retention**은 시간이 지나도 데이터를 유지하는 성질이다. 반복 읽기나 쓰기가 주변 셀에 영향을 주는 현상을 각각 **read disturb**, **program disturb**라 한다.
- [[ECC]]는 오류를 검출하고 능력 범위 안에서 정정한다. **LDPC**는 ECC에 쓰이는 부호 계열이다. 읽기가 어려우면 읽기 기준 전압 등을 바꿔 **read retry**를 시도할 수 있다. 사용에서 제외하는 불량 블록은 [[FTL Metadata Recovery and Bad Block Handling|bad block 관리]]에서 다룬다.

**NAND Flash 심화 13편** · [[NAND Flash와 NOR Flash의 차이]]에서 전기적 구조를 보고, [[SSD 기본 원리와 구조]]에서 앞서 해독한 LBA 200~207의 4 KiB 요청을 NAND까지 따라간다.

| 노트 | 읽고 설명할 질문 |
|---|---|
| [[01 NAND Cell과 문턱전압 및 3D 구조\|01 Cell과 문턱전압]] | 전원이 꺼진 뒤 어떤 물리량을 다시 읽을까? |
| [[02 SLC MLC TLC QLC와 pSLC 캐시\|02 SLC부터 QLC까지]] | 쓰기 속도가 꺾인 위치가 캐시 크기일까? |
| [[03 NAND Channel과 Die 및 Plane 병렬성\|03 Channel과 Die 및 Plane]] | 칩을 두 배로 늘리면 대역폭도 두 배일까? |
| [[04 NAND Page와 Block 및 OOB\|04 Page와 Block 및 OOB]] | 4 KiB 한 건이 왜 내부 요청 둘로 갈라질까? |
| [[05 ONFI와 NAND 명령 및 주소 사이클\|05 ONFI와 주소]] | 펌웨어가 처음 만난 NAND의 구조를 어떻게 알까? |
| [[06 NAND Read와 감지 및 데이터 전송\|06 NAND Read]] | NAND가 Ready인데 호스트는 왜 아직 기다릴까? |
| [[07 NAND Program과 ISPP 및 기록 순서\|07 Program과 ISPP]] | 새 데이터를 쓸 때 왜 이전 페이지를 그대로 고치지 않을까? |
| [[08 NAND Erase와 PE Cycle 및 블록 회수\|08 Erase와 P/E Cycle]] | 소거 횟수가 증가했다면 실제 소거도 성공했을까? |
| [[09 NAND Retention과 데이터 보존\|09 Retention]] | 읽지 않고 둔 데이터에서도 왜 오류가 늘까? |
| [[10 Read Disturb와 Program Interference\|10 Read Disturb와 Program Interference]] | 반복해서 읽지 않은 페이지가 왜 영향을 받을까? |
| [[11 LDPC와 Hard Soft Decoding\|11 LDPC]] | 같은 비트 판정인데 신뢰도가 왜 필요할까? |
| [[12 Read Retry와 NAND 지연 꼬리\|12 Read Retry]] | 재시도가 일부 요청에만 생기면 p99는 어떻게 될까? |
| [[13 Bad Block과 BBT 및 대체 블록\|13 Bad Block과 BBT]] | 불량 블록을 교체하면 데이터도 복구될까? |

> [!example]- 규격과 실제 코드에서 찾아볼 곳
> [ONFI 5.1](https://onfi.org/files/onfi_5_1_final_1%2C-d-%2C0%20%281%29.pdf)의 host는 NAND에 명령을 내리는 쪽이다. [Cosmos+ IssueNandReq](https://freshliver.github.io/ocp-fw/request__schedule_8c_source.html)에서는 프로그램과 소거를 발행하는 줄, [요청 변환](https://freshliver.github.io/ocp-fw/request__transform_8c_source.html)에서는 발행을 허용하는 조건을 찾는다. ONFI 규칙, Toggle 인터페이스를 다루는 공개 보드 코드, 특정 NAND를 측정한 논문은 각각 적용 범위가 다르다.
>
> 각 편의 C11 코드는 `gcc -std=c11 -Wall -Wextra example.c -o example`과 `./example`로 실행한다. 예시 수치는 원리를 비교하기 위한 모형이며 장치에 프로그램이나 소거 명령을 보내지 않는다.

ONFI 규격 PDF가 열리지 않을 때는 [Parameter Page 필드](https://codebrowser.dev/linux/linux/include/linux/mtd/onfi.h.html)와 [초기화 코드](https://codebrowser.dev/linux/linux/drivers/mtd/nand/raw/nand_onfi.c.html)를 대조한다.

### FTL과 복구

- **L2P**는 논리 주소에서 현재 물리 위치를 찾는다. **P2L**은 물리 위치에서 관련 논리 주소를 찾는다. GC는 옮길 페이지가 지금도 유효한지 확인해야 한다.
- [[SSD Garbage Collection|GC]]는 유효 데이터를 옮기고 블록을 지워 공간을 확보한다. **Over-provisioning**은 내부 관리에 쓸 여유 용량을 둔다. [[TRIM]]으로 사용이 끝난 범위를 알려 주면 이동량이 줄어들 수 있다.
- [[SSD Wear Leveling]]은 마모 분산, [[Write Amplification Factor|WAF]]는 호스트 쓰기량 대비 NAND 쓰기량, [[SSD QoS]]는 지연시간 등 서비스 수준을 평가하는 관점이다.
- **Checkpoint**는 복구의 기준 상태를 저장한다. **Journaling**은 변경 기록을 남겨 중단 뒤 일관된 상태를 찾도록 돕는다. [[Durable Request Replay]]에서는 완료 응답까지 잃어버렸을 때 같은 요청을 다시 보내는 문제도 다룬다.

**프로젝트로 시작하기**: [[10 Payload Checkpoint와 재시작|10편의 AA → AA → CC]]를 먼저 읽고 어느 파일이 바뀌었을 때 답이 달라지는지 찾아보자. 주소가 낯설면 01~04, 공간 회수가 궁금하면 05~07, 전원 차단은 08~12, 재시도 및 소유권은 13~15로 이어진다.

| 심화 노트 | 읽으면서 풀 문제 |
|---|---|
| [[01 L2P와 P2L 매핑 불변식\|01 Mapping Invariants]] | 읽기는 성공하는데 GC를 돌리면 데이터가 사라질 수 있을까? |
| [[02 Out-of-place Update와 덮어쓰기\|02 Out-of-place Update]] | 새 페이지를 썼다는 말과 새 페이지를 읽을 수 있다는 말은 왜 다를까? |
| [[03 DFTL과 주소 변환 캐시\|03 Translation Cache]] | 데이터를 읽기 전에 주소부터 읽어야 할 때는 언제일까? |
| [[04 TRIM과 무효화 이후의 복구\|04 Deallocation Recovery]] | TRIM 후 재시작했을 때 옛 바이트가 남아 있어도 정답일 수 있을까? |
| [[05 OP와 GC 예비 공간\|05 GC Reserve]] | 빈 페이지가 8개인데 왜 쓰기를 거부할까? |
| [[06 GC 희생 블록과 복사 비용\|06 Victim Selection]] | 네 페이지짜리 블록 하나를 지우면 정말 네 페이지가 늘어날까? |
| [[07 PVB와 지연 보정의 판단 경계\|07 PVB Decision Boundary]] | 어떤 블록을 더 조사해야 GC의 선택이 바뀔까? |
| [[08 Checkpoint와 Journaling\|08 FTL Checkpoint and Journal]] | 재부팅 때 매핑 테이블을 처음부터 읽지 않으려면 무엇을 남겨야 할까? |
| [[09 페이지 이동과 커밋 마커\|09 Relocation Commit Marker]] | 원본과 복사본이 모두 읽힌다면 어느 쪽을 살릴까? |
| [[10 Payload Checkpoint와 재시작\|10 Payload Checkpoint Recovery]] | 같은 주소에 AA, BB, CC를 썼는데 재시작 후에는 왜 AA, AA, CC일까? |
| [[11 PBBT 두 사본과 Torn Write\|11 PBBT Torn Write]] | 이전 표로 돌아가면 이미 퇴역한 블록까지 다시 쓰지 않을까? |
| [[12 유효 페이지 손실과 미러 복구\|12 Mirror Recovery]] | 고장 난 블록을 교체하면 그 안의 최신 데이터도 돌아올까? |
| [[13 요청 재시도와 중복 실행 방지\|13 Request Deduplication]] | 이미 덮어쓴 주소에 과거 요청이 다시 오면 어떻게 답할까? |
| [[14 ACK와 요청 기록 회수\|14 Replay Ledger Reclamation]] | 완료 기록을 지운 다음에도 옛 요청을 구별할 수 있을까? |
| [[15 컨트롤러 소유권과 외부 펜싱\|15 Controller Ownership]] | 내용도 체크섬도 맞는 과거 이미지를 왜 거부해야 할까? |

> [!note] 근거를 구별해서 읽기
> Cosmos+는 공개 SSD 펌웨어, SCFTL은 연구용 펌웨어, SPDK는 소프트웨어 FTL이다. [[SSD FTL-GC White-box Validation Lab]]의 로컬 링크는 이 PC의 GC 프로젝트 코드와 저장 결과를 연다. 각 편의 짧은 C11 예제는 원리를 분리한 학습용 모델이다. 13~15편은 NVMe 명령 처리 자체가 보장하지 않는 추가 계약을 다룬다.

### 디버깅

**Breakpoint**로 코드 위치에서 멈추고 **watchpoint**로 값이 바뀌는 순간을 찾는다. **Call stack**으로 호출 경로를 추적하고, 실행이 이미 종료됐다면 **core dump**에 남은 상태를 살핀다. 실제 보드에서는 지원되는 경우 **JTAG**로 디버거를 연결할 수 있다. **Assert**로 지켜야 할 조건을 검사하고, **watchdog timer**로 정해진 시간 안에 갱신 신호가 오지 않을 때 복구 동작을 유도한다.

**디버깅 심화 12편** · [[01 최소 재현과 실패 판정 기준|처음부터 읽기]] · [[12 가상 시간 Trace로 매핑 지연 디버깅|저장된 AA → BB 사례로 시작하기]]

| 개별 노트 | 디버깅할 문제 |
|---|---|
| [[01 최소 재현과 실패 판정 기준\|01 Minimal Reproducer]] | BB를 썼는데 AA가 보인다. 이 문장만으로 버그를 재현할 수 있을까? |
| [[02 ELF와 디버그 심볼 및 최적화\|02 Debug Symbols]] | 같은 소스인데 왜 조사하는 바이너리에 따라 보이는 변수가 달라질까? |
| [[03 GDB 조건부 Breakpoint\|03 Conditional Breakpoint]] | 수천 번 호출되는 함수에서 LPN 7의 첫 덮어쓰기 직전에만 멈출 수 있을까? |
| [[04 Watchpoint와 매핑 변경 추적\|04 Data Watchpoint]] | LPN 7의 주소를 바꾼 주체가 호스트 쓰기인지 GC인지 어떻게 찾을까? |
| [[05 Call Stack과 비동기 요청 추적\|05 Call Stack]] | NAND 완료 처리의 호출 스택에는 왜 최초 쓰기 함수가 없을까? |
| [[06 JTAG와 레지스터 및 메모리 관찰\|06 JTAG Debugging]] | 컨트롤러 CPU를 멈추면 SSD 전체가 같은 순간에 멈출까? |
| [[07 로그와 이벤트 Trace 및 유실 판독\|07 Event Tracing]] | 로그에 완료가 없으면 정말 요청이 끝나지 않은 걸까? |
| [[08 Assert와 FTL 불변식\|08 FTL Assertions]] | 같은 검사식이 정상 동작 중에는 실패하고 진짜 오류 앞에서는 통과할 수 있을까? |
| [[09 Fault Injection과 음성 대조군\|09 Fault Injection]] | 결함을 11개 넣었는데 결과가 모두 PASS인 이유는 무엇일까? |
| [[10 Core Dump와 장애 사후 분석\|10 Core Dump Analysis]] | 멈춘 현장만 남았을 때 어디까지 원인을 좁힐 수 있을까? |
| [[11 Watchdog과 진행 정지 진단\|11 Watchdog Timer]] | 루프가 계속 실행되는데 장치는 왜 응답하지 않을까? |
| [[12 가상 시간 Trace로 매핑 지연 디버깅\|12 Mapping Latency Debug Lab]] | 425 us의 AA와 430 us의 BB 사이에는 어떤 증거가 빠져 있을까? |

### 증상에서 시작하기

- **최신 값이 안 보인다**: [[01 최소 재현과 실패 판정 기준|실패 판정]] → [[04 Watchpoint와 매핑 변경 추적|누가 바꿨나]] → [[12 가상 시간 Trace로 매핑 지연 디버깅|프로그램 완료와 매핑 반영 구분]].
- **완료 로그가 없다**: [[07 로그와 이벤트 Trace 및 유실 판독|기록 한도]] → [[05 Call Stack과 비동기 요청 추적|상위와 하위 요청 연결]] → [[11 Watchdog과 진행 정지 진단|진행 여부]].
- **GC 뒤 오류가 난다**: [[08 Assert와 FTL 불변식|지우기 전 소유권 확인]] → [[09 Fault Injection과 음성 대조군|대조군과 주입 결함]] → [[09 페이지 이동과 커밋 마커]].
- **재현하기 전에 이미 멈췄다**: [[02 ELF와 디버그 심볼 및 최적화|빌드 식별]] → [[10 Core Dump와 장애 사후 분석|남은 상태와 예외 문맥 읽기]].

> [!note] 실습 환경
> 각 C11 예제는 독립적인 호스트 프로그램이다. 소스 수준 정지는 `gcc -std=c11 -g -O0 demo.c -o demo`와 `gdb ./demo`를 기준으로 설명한다. GDB와 pdb 세션은 따라 해 보는 절차이며 보드에서 수집한 출력이 아니다. White-box 원본은 이 PC의 GC 폴더에서 연다. 개발 보드가 없어도 01, 07~12편은 저장된 결과와 테스트 코드로 따라갈 수 있다.

## 5. 노트를 닫고 풀기

1. 호스트가 Write를 보낼 때 SSD는 어느 메모리를 읽나? LBA와 PRP를 각각 한 번씩 써서 설명해 보자.
2. 네 칸짜리 예제 큐에서 D를 넣은 직후 E를 넣으려면 어떤 사건이 먼저 필요할까?
3. DMA 완료 로그는 있는데 호스트가 완료를 보지 못했다. 다음으로 어느 두 지점을 확인할까?
4. GC가 매핑을 바꾸기 전에 현재 주소를 한 번 읽어 보기만 하면 충분할까?

> [!answer]- 답을 말한 뒤 펼치기
> 1. SSD는 PRP로 지정한 호스트 버퍼에서 데이터를 가져와 해당 namespace의 LBA 범위에 쓴다.
> 2. 소비자가 B를 꺼내 읽기 위치를 전진시켜야 한다. 그 뒤 E는 0번에 들어간다.
> 3. 내부 처리 뒤 컨트롤러가 CQ에 결과를 게시했는지, 호스트가 그 항목을 폴링이나 인터럽트 처리로 확인했는지 나눠 본다.
> 4. 확인 직후에도 새 쓰기가 가능하다. 검증과 갱신을 함께 보호하고 버전이 바뀌면 옛 복사본의 등록을 포기한다.

## 6. 다음에 읽을 곳

- **요청의 상태를 직접 그리려면** [[01 FSM과 SSD 상태 전이]]에서 DMA 대기와 완료를 구분하고, [[02 Valid Ready Handshake와 Backpressure]]에서 큐가 꽉 찼을 때 멈출 지점을 찾는다.
- **C 코드가 낯설면** [Effective C](https://nostarch.com/effective-c-2nd-edition)에서 포인터와 객체 수명, [CS:APP](https://csapp.cs.cmu.edu/3e/home.html)에서 메모리 계층을 먼저 본다.
- **GC와 호스트 쓰기가 엇갈리는 이유가 궁금하면** [OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/)의 동시성 부분과 [FreeRTOS 공식 교재](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book)의 태스크·큐·동기화 부분을 찾아본다.
- **작은 실습으로 옮길 때** 네 칸짜리 링 버퍼와 고정 크기 요청 풀을 그린 뒤, DMA 완료 이벤트가 늦게 오거나 전원이 끊길 시점을 하나씩 표시해 본다. 예상 상태를 먼저 적고 3절의 로그와 비교한다.

학습 주제와 추천 교재는 [공유 대화 「펌웨어 공부 추천」](https://chatgpt.com/share/6b24ad72-92c8-83ee-b8c4-c0ef5b82df63)에서 가져왔다. 큐 숫자와 GC 상황은 직접 따라가도록 구성한 학습 예제다. Linux와 SPDK 자료는 공개 구현의 동작을 살펴보는 데 사용했다.

[[00 SSD Controller and Verification 학습 지도|컨트롤러 학습 지도]] · [[SSD 허브]]
