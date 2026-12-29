# UART · Stopwatch · SR04 · DHT11 통합 시스템 — 담당 모듈 설계 및 AI 기반 검증

![Language](https://img.shields.io/badge/Verilog-HDL-1f425f)
![Tool](https://img.shields.io/badge/Vivado-2020.2-555)
![Board](https://img.shields.io/badge/Board-Basys3-555)
![Team](https://img.shields.io/badge/Team-6%EC%A1%B0-blue)
![AI Review](https://img.shields.io/badge/AI%20Review-78%E2%86%9290%E2%86%9297-brightgreen)

UART 명령과 센서, 시간 기능을 하나로 묶은 FPGA 팀 프로젝트에서 **제가 맡은 부분만** 정리한 저장소입니다.
담당한 부분은 PC 요청에 응답 메시지를 만들어 보내는 **ASCII Sender**, UART 키와 버튼 입력을 기능별로 나눠 주는 **Top Control Unit** 설계, 그리고 **Stopwatch 검증**입니다.
설계를 마친 뒤 AI 코드 리뷰를 3회 진행하면서 CDC, 경계값, 요청 유실 문제를 찾아 개선 방향을 정리했습니다.

| 담당 모듈 | 테스트케이스 | AI 리뷰 점수 (1차 → 2차 → 3차) | 리뷰로 찾은 결함 |
|:---:|:---:|:---:|:---:|
| ASCII Sender · Control Unit | Sender 10개 · Stopwatch 12개 | **78 → 90 → 97** (평균 88) | 6건 |

- **프로젝트**: 6조 Verilog Final Project (UART + Stopwatch/Watch + SR04 + DHT11)
- **환경**: Basys3, Verilog, Vivado 2020.2, ComPortMaster (9600 bps 8N1)

> 이 저장소에는 **제가 직접 작성한 코드만** 들어 있습니다. UART RX/TX, FIFO, ASCII Decoder, Stopwatch/Watch, 센서 모듈은 팀원이 설계했습니다.

---

## Table of Contents
1. [역할 (R&R)](#1-역할-rr)
2. [시스템 개요](#2-시스템-개요)
3. [ASCII Sender](#3-ascii-sender)
4. [Top Control Unit](#4-top-control-unit)
5. [검증](#5-검증)
6. [AI 기반 검증 및 개선](#6-ai-기반-검증-및-개선)
7. [파일 구조](#7-파일-구조)
8. [실행 방법](#8-실행-방법)
9. [배운 점](#9-배운-점)

---

## 1. 역할 (R&R)

| 구분 | 내용 | 산출물 |
|---|---|---|
| **설계** | ASCII Sender : 응답 메시지 생성 FSM (IDLE → CAPTURE → SEND → DONE) | `rtl/ascii_sender.v` |
| **설계** | Top Control Unit : 스위치 모드에 따라 UART 키와 버튼을 각 기능으로 라우팅 | `rtl/system_control_unit.v` |
| **검증** | ASCII Sender 단위 검증 (10 TC, 자동 판정) | `tb/tb_ascii_sender.v` |
| **검증** | Stopwatch 검증 (12 TC, 참조 모델로 매 클럭 비교) | `tb/tb_stopwatch.v` |
| **통합** | 전체 통합 주도, 발표 자료 p.13~20 담당 | — |
| **AI 검증** | 평가 기준 5개를 세우고 AI 코드 리뷰 3회 진행, 결과 대시보드 기획 | `docs/` |

## 2. 시스템 개요

굵은 테두리가 제가 설계한 블록입니다.

```mermaid
flowchart LR
    PC([PC<br/>ComPortMaster]) -- rx --> RX[UART_RX] --> FRX[FIFO_RX] --> DEC[ASCII Decoder]
    DEC -- "d/a/w/s 키" --> CU
    BTN([버튼 R/L/U/D]) --> DB[Debouncer] --> CU
    SW(["sw[2:0]"]) --> CU
    CU["<b>Top Control Unit</b>"] --> F1[Stopwatch] & F2[Watch] & F3[SR04] & F4[DHT11]
    DEC -- "'q' 요청" --> SND["<b>ASCII Sender</b>"]
    F1 & F2 & F3 & F4 -- 현재 값 --> SND
    SW --> SND
    SND -- "8 byte push" --> FTX["FIFO_TX (4)"] --> TX[UART_TX] -- tx --> PC
    style CU stroke-width:3px,stroke:#1f6feb
    style SND stroke-width:3px,stroke:#1f6feb
```

- **입력 경로**: `UART_RX → FIFO → Decoder`에서 나온 키(d/a/w/s)와 디바운스된 버튼을 Control Unit이 합쳐 현재 모드의 기능으로만 전달합니다.
- **응답 경로**: PC가 `'q'`를 보내면 ASCII Sender가 현재 모드의 값을 8 byte 문자열로 만들어 `FIFO_TX(4) → UART_TX`로 보냅니다.

## 3. ASCII Sender

### FSM

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> CAPTURE : start ('q' 요청)
    CAPTURE --> SEND : 64-bit 메시지 스냅샷
    SEND --> SEND : full == 1 (대기) / pop 후 다음 글자
    SEND --> DONE : 8번째 글자 pop
    DONE --> IDLE : done 1 clk
```

| State | 동작 |
|---|---|
| IDLE | `start` 대기 |
| CAPTURE | 그 순간의 값으로 64-bit 메시지(`msg_reg`)를 고정하고 글자 카운터를 초기화 |
| SEND | `full == 0`일 때만 `pop = 1`(Mealy 출력), MSB 쪽 8 bit를 내보내고 `msg_reg`를 왼쪽으로 8 bit 시프트 |
| DONE | `done` 1 clk 펄스 후 IDLE로 복귀 |

**설계 포인트**
- **64-bit 스냅샷**: 전송 도중에 시간이나 센서 값이 바뀌어도 8글자가 모두 같은 순간의 값이 되도록, CAPTURE에서 메시지를 통째로 고정합니다.
- **MSB 시프트 출력**: `pop_data = msg_reg[63:56]`로 고정하고 글자를 보낼 때마다 왼쪽으로 밀어서, 별도의 글자 선택 MUX가 필요 없습니다.
- **full 백프레셔**: `FIFO_TX`가 가득 차면 `pop`을 내리고 기다립니다. 4칸짜리 FIFO에 8글자를 보내도 글자가 유실되지 않습니다.
- **`hex2ascii()`**: 4 bit 값을 `'0'~'9'`, `'A'~'F'` 문자로 바꾸는 함수입니다.

### 메시지 형식 (8 byte, `\n` 포함)

| `sw[2:1]` | 기능 | `sw[0] = 0` | `sw[0] = 1` |
|:---:|---|---|---|
| `00` | Stopwatch | `S ss.ms\n` (예: `S 12.34`) | `S hh:mm\n` |
| `01` | Watch | `W ss.ms\n` | `W hh:mm\n` |
| `10` | SR04 | `D ddd cm\n` (예: `D 007cm`) | 같음 |
| `11` | DHT11 | `T tt.tC\n` (예: `T 25.3C`) | `H hh.h%\n` |

### 포트

| 신호 | 방향 | 폭 | 설명 |
|---|:---:|:---:|---|
| `start` | in | 1 | Decoder의 `'q'` 요청 (1 clk 펄스) |
| `sw` | in | 3 | `sw[2:1]` 기능 선택, `sw[0]` 세부 표시 선택 (내부 2-FF 동기화) |
| `full` | in | 1 | FIFO_TX full (백프레셔) |
| `stop_watch_data` / `watch_data` | in | 24 | `{msec[6:0], sec[5:0], min[5:0], hour[4:0]}` |
| `sr04_data` | in | 9 | 거리 (cm) |
| `dht11_data` | in | 32 | `{tem_int, tem_dec, hum_int, hum_dec}` |
| `pop` | out | 1 | FIFO_TX push |
| `pop_data` | out | 8 | ASCII 1글자 |
| `done` | out | 1 | 8글자 전송 완료 (1 clk) |

## 4. Top Control Unit

스위치 `sw[2:1]`로 지금 조작할 기능을 고르고, UART 키와 버튼을 OR로 합친 명령을 **선택된 기능에만** 1 clk 동안 전달합니다.

```verilog
// [3]: R, [2]: L, [1]: U, [0]: D
wire [3:0] cmd = {key_d | i_btnR, key_a | i_btnL, key_w | i_btnU, key_s | i_btnD};
```

| `sw[2:1]` | 대상 | 전달되는 명령 |
|:---:|---|---|
| `00` | Stopwatch | R(run/stop), L(clear), U(mode) |
| `01` | Watch | R, L, U, D (자리 이동, 증감) |
| `10` | SR04 | R (측정 시작) |
| `11` | DHT11 | R (측정 시작) |

- 출력을 레지스터로 두어 각 기능에 1 clk 펄스로 깔끔하게 전달합니다.
- 선택되지 않은 기능의 출력은 항상 0이라, 다른 모드의 키 입력이 섞이지 않습니다.

## 5. 검증

두 테스트벤치 모두 기대값을 직접 비교해 `ALL TEST PASSED` 또는 `TEST FAILED : N errors`를 자동으로 출력합니다.

### ASCII Sender (`tb_ascii_sender.v`)

글자 순서, `msg_reg` 스냅샷, 수신한 8 byte 전체를 기대 문자열과 비교합니다.

| TC | 시나리오 | 기대 메시지 |
|:---:|---|---|
| 1 | 기본 동작 IDLE → CAPTURE → SEND → DONE | `S 12.34` |
| 2 | 3글자 전송 후 full 4 clk (백프레셔) | `S 59.99` |
| 3 | SEND 진입 순간부터 full + 경계값 0 | `S 00.00` |
| 4 | SEND 중 입력 변경, start 재입력 → 스냅샷 유지 | `S 07.08` |
| 5 | Stopwatch hh:mm | `S 23:59` |
| 6 | Watch ss.ms / hh:mm | `W 30.50` · `W 13:45` |
| 7 | SR04 앞자리 0 / 3자리 | `D 007cm` · `D 400cm` |
| 8 | DHT11 온도 / 습도 | `T 25.3C` · `H 60.5%` |
| 9 | DONE 직후 바로 다음 start (back-to-back) | `H 45.9%` × 2 |
| 10 | SEND 도중 비동기 reset | IDLE, `msg_reg = 0`, `pop = 0` |

### Stopwatch (`tb_stopwatch.v`)

팀원이 설계한 `stopwatch_control_unit` + `stopwatch_datapath`를 검증했습니다. 시뮬레이션을 줄이려고 tick 분주값을 `defparam`으로 10으로 낮췄고, **참조 모델이 매 클럭 기대값을 계산해 `{hour, min, sec, msec}`와 비교**합니다.

| TC | 시나리오 |
|:---:|---|
| 1 | reset 초기값 |
| 2 | STOP → RUN, 첫 tick까지의 클럭 수 |
| 3 | RUN 중 clear / mode 버튼 무시 |
| 4 | RUN → STOP 값 유지 |
| 5 | 재시작 시 분주기를 이어서 카운트 |
| 6 | STOP에서 clear → 전부 0 |
| 7 | mode 토글 → down count |
| 8 | up count 자리올림 (23:59:59.99 → 0) |
| 9 | down count 자리내림 (01:00:00.02 → 00:59:59.xx) |
| 10 | 버튼 동시 입력 시 우선순위 run > clear > mode |
| 11 | 버튼이 1 clk 펄스가 아니라 길게 유지될 때 |
| 12 | RUN 중 reset |

## 6. AI 기반 검증 및 개선

### 진행 방식

![pretraining](docs/images/ai_pretraining.png)

1. **사전 학습**: AI 에이전트에게 프로젝트 사양, 담당 R&R, 평가 기준을 먼저 자세히 학습시켰습니다.
2. **평가 기준 고정**: 아래 5개 기준과 배점을 1~3차 리뷰에 똑같이 적용해 점수 변화를 비교할 수 있게 했습니다.
3. **리뷰 3회**: 지적받은 항목을 반영하고 다시 리뷰받는 과정을 반복했습니다.

| # | 평가 기준 | 배점 | 3차 결과 |
|:---:|---|:---:|:---:|
| 1 | 기능 정확성 · 스펙 준수 | 20 | 95 % |
| 2 | RTL 품질 · 합성 친화성 | 20 | 95 % |
| 3 | 인터페이스 · 핸드셰이크 · CDC | 20 | 95 % |
| 4 | 검증 완성도 | 25 | 92 % |
| 5 | 가독성 · 재사용성 | 15 | 100 % |

### 결과: 78 → 90 → 97점

![result](docs/images/ai_review_result.png)

| 세션 | 초점 | 점수 |
|:---:|---|:---:|
| 1차 | 초기 설계 | 78 |
| 2차 | CDC, 경계값 sweep | 90 |
| 3차 | 구조, 통합 | 97 |

### AI 리뷰로 찾은 결함과 개선안

| 세션 | 문제 | 개선 |
|:---:|---|---|
| 2차 | 스위치 입력이 클럭과 동기화되지 않음 | 2-FF 동기화기 적용 |
| 2차 | 99를 넘는 입력에서 두 자리 표시가 깨짐 (예: 온도 정수부 ≥ 100) | 99로 포화 처리 |
| 2차 | 테스트벤치가 정해진 값만 확인 (하드코딩) | golden model로 입력 범위 전수 sweep |
| 3차 | 전송 중 들어온 연속 `'qq'` 요청이 유실됨 | 요청 1개를 보관했다가 전송 후 처리 |
| 3차 | 자리 분리용 나눗셈 회로가 6벌 | 자리 분리기 1벌을 공유 |
| 3차 | 동기화기가 모듈마다 중복 | top에서 한 번만 동기화(`ASYNC_REG`)하고 공유 |

> **코드 버전 안내**: 이 저장소의 `rtl/`, `tb/`는 팀 프로젝트 제출 당시 코드입니다. 위 개선 사항 중 **`ascii_sender.v` 내부 2-FF 동기화**는 반영되어 있고, 나머지는 AI 리뷰에서 도출해 발표한 **개선안**입니다.

### 결과 대시보드 (UI 기획)

3회 리뷰 결과를 한눈에 보도록 대시보드 UI를 기획했습니다.

![dashboard](docs/images/ai_dashboard.png)

## 7. 파일 구조

| 파일 | 설명 |
|---|---|
| `rtl/ascii_sender.v` | 응답 메시지 생성 FSM (`module ascii_sender`) |
| `rtl/system_control_unit.v` | 모드별 입력 라우팅 |
| `tb/tb_ascii_sender.v` | ASCII Sender 단위 검증 (10 TC) |
| `tb/tb_stopwatch.v` | Stopwatch 검증 (12 TC, 참조 모델) |
| `docs/` | AI 검증 발표 자료, README 이미지 |

```
├── rtl/
│   ├── ascii_sender.v
│   └── system_control_unit.v
├── tb/
│   ├── tb_ascii_sender.v
│   └── tb_stopwatch.v
└── docs/
    ├── ai_verification_presentation.pdf
    └── images/
```

## 8. 실행 방법

Vivado 2020.2 기준입니다.

- **ASCII Sender**: `rtl/ascii_sender.v`와 `tb/tb_ascii_sender.v`를 추가하고 `tb_ascii_sender`를 top으로 지정한 뒤 Run Behavioral Simulation을 실행합니다. Tcl Console에 `ALL TEST PASSED`가 나오면 통과입니다. 파형에서 `state_str` 신호를 Radix → ASCII로 바꾸면 상태 이름을 글자로 볼 수 있습니다.
- **Stopwatch**: DUT인 `stopwatch_control_unit`, `stopwatch_datapath`는 팀원 코드라 이 저장소에 없습니다. 팀 프로젝트 소스와 함께 실행해야 합니다.

## 9. 배운 점

- **스냅샷과 백프레셔**: 여러 글자로 된 응답은 보내는 동안 값이 바뀔 수 있어서, 보내기 시작할 때 한 번에 고정해야 일관된 값이 나옵니다. 받는 쪽(FIFO)이 가득 찼을 때 멈추는 처리도 같이 필요합니다.
- **AI 리뷰를 쓰는 법**: 사양과 평가 기준을 먼저 자세히 알려주고 기준을 고정해야 리뷰 결과를 서로 비교할 수 있었습니다.
- **AI가 짚어준 사각지대**: CDC, 99 초과 같은 경계값, 연속 요청 유실처럼 제가 직접 만든 테스트에서는 드러나지 않던 문제를 찾을 수 있었습니다.
