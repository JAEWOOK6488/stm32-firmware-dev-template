# System Architecture

## 시스템 개요

TODO: 제품의 목적, 사용자 및 주요 동작을 3~5문장으로 설명합니다.

## 시스템 블록도

블록도는 회로도의 모든 Net을 표현하지 않습니다. 전원 흐름, 주요 부품,
제어 신호, 센서 피드백 및 외부 인터페이스를 한눈에 이해할 수 있는 수준으로
표현합니다. 사용하지 않는 블록은 삭제하고 실제 부품명, 전압 및 인터페이스로
교체합니다.

```mermaid
flowchart LR
    VIN["전원 입력<br/>TODO V"] --> PROTECT["보호 회로<br/>Fuse / TVS / Reverse polarity"]
    PROTECT --> REG5["5 V Regulator<br/>TODO Part"]
    REG5 --> REG33["3.3 V Regulator<br/>TODO Part"]

    REG33 --> MCU["STM32<br/>TODO Part"]
    REG5 --> SENSOR["Sensors<br/>TODO Part"]
    REG5 --> DRIVER["Output Driver<br/>TODO Part"]

    INPUT["User / External Inputs"] -->|"GPIO / ADC"| MCU
    SENSOR -->|"ADC / I2C / SPI"| MCU
    COMM["External Communication<br/>CAN / UART / RS-485 / USB"] <-->|"Protocol"| MCU

    MCU -->|"GPIO / PWM / SPI"| DRIVER
    DRIVER --> LOAD["Load / Actuator"]
    LOAD -->|"Feedback"| SENSOR

    DEBUG["SWD / Debug UART"] <-->|"Debug"| MCU
```

### 블록도 작성 기준

- 전원 입력과 주요 전압 Rail을 표시합니다.
- MCU, 전원 IC, 센서, Driver 및 통신 Transceiver의 부품명을 표시합니다.
- 신호 방향과 인터페이스 종류를 화살표에 표시합니다.
- 제어 출력에서 부하까지, 부하에서 센서 입력까지의 피드백 경로를 표시합니다.
- 비상 정지나 하드웨어 차단 경로가 있으면 일반 제어 경로와 구분해 표시합니다.
- 세부 MCU 핀, Net Name, 전기적 조건은 블록도에 반복하지 않고 `03_HSI.md`에 기록합니다.

복잡한 제품은 전원 구조도와 제어·신호 구조도를 별도로 작성할 수 있습니다.

| 구성 요소 | 부품 | 역할 | 인터페이스 |
|---|---|---|---|
| MCU | TODO(PROJECT) | 시스템 제어 | - |
| Sensor | TODO(PROJECT) | TODO(PROJECT) | ADC/I2C/SPI |
| Actuator | TODO(PROJECT) | TODO(PROJECT) | GPIO/PWM |

## 펌웨어 계층

```text
Application
    |
Service / State Machine / Fault Manager
    |
Device Drivers
    |
MCU Drivers (HAL / LL)
    |
Hardware
```

## 주요 데이터 흐름

| 입력 | 처리 모듈 | 출력 | 주기/이벤트 |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

## 부팅 흐름

1. Reset 원인을 확인합니다.
2. Clock과 필수 MCU 주변장치를 초기화합니다.
3. 출력이 안전 상태인지 확인합니다.
4. 장치 드라이버와 서비스를 초기화합니다.
5. 자체 진단을 수행합니다.
6. 정상 상태 또는 Fault 상태로 진입합니다.

## 안전 구조

| 위험 | 감지 수단 | 안전 동작 | 담당 모듈 |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

## 리소스 예산

| 리소스 | 목표/한도 | 측정 결과 |
|---|---:|---:|
| Flash | TODO KiB | 미측정 |
| RAM | TODO KiB | 미측정 |
| CPU 부하 | TODO % | 미측정 |

## 미결 사항

| ID | 내용 | 영향 | 상태 |
|---|---|---|---|
| ARCH-OPEN-001 | TODO(PROJECT) | TODO | Open |
