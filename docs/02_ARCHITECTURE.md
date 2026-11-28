# System Architecture

## 시스템 개요

TODO: 제품의 목적, 사용자 및 주요 동작을 3~5문장으로 설명합니다.

## 하드웨어 구성

```text
Power Input
    |
Power Supply ---> STM32 ---> Output / Actuator
                    ^
                    |
              Sensor Inputs
                    |
              External Interface
```

실제 회로에 맞게 위 다이어그램을 수정합니다.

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
