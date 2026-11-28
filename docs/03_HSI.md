# Hardware–Software Interface

## 문서 정보

| 항목 | 값 |
|---|---|
| MCU | TODO(PROJECT) |
| MCU Package | TODO(PROJECT) |
| PCB Revision | TODO(PROJECT) |
| Schematic Revision | TODO(PROJECT) |
| Schematic File | N/A 또는 `hardware/schematic/TODO` |
| HSI Revision | 0.1 |

## 작성 규칙

- 회로도의 Net Name을 `Signal`에 그대로 사용합니다.
- 모든 출력에는 Reset 직후 상태와 Fault 상태를 정의합니다.
- Active Level이 없는 아날로그 신호에는 `-`를 사용합니다.
- ADC 신호에는 전압 범위, 환산식, 샘플링 조건을 정의합니다.
- 핀 변경 시 `.ioc`, 회로도 및 이 문서를 함께 검토합니다.

## Pin Assignment

| ID | Package Pin | MCU Pin | Signal | MCU Function | Direction | Reset State | Active Level | Description |
|---|---:|---|---|---|---|---|---|---|
| HSI-ADC-001 | TODO | PA0 | TODO_ADC | ADC1_IN1 | Input | Analog | - | TODO |
| HSI-GPIO-001 | TODO | PB0 | TODO_EN | GPIO Output | Output | Low | High | TODO |

## Analog Inputs

### HSI-ADC-001 — TODO_ADC

| 항목 | 값 |
|---|---|
| 관련 요구사항 | TODO |
| 입력 전압 범위 | TODO V |
| ADC 해상도 | TODO bit |
| ADC 기준 전압 | TODO V |
| Sampling Time | TODO |
| Trigger | TODO |
| Sampling Period | TODO us/ms |
| DMA | 사용/미사용 |
| 환산식 | `physical_value = TODO` |
| 정상 범위 | TODO |
| 범위 이탈 동작 | TODO |

## Digital Inputs

| HSI ID | Pull | Trigger | Debounce/Filter | 정상 상태 | 오류 처리 |
|---|---|---|---|---|---|
| TODO | None/Up/Down | Rising/Falling/Both/Polling | TODO ms | TODO | TODO |

## Digital Outputs

| HSI ID | Reset | Init | Normal | Fault | Drive Type |
|---|---|---|---|---|---|
| HSI-GPIO-001 | Low | Low | TODO | Low | Push-pull/Open-drain |

## PWM and Timers

| HSI ID | Timer/Channel | Frequency | Polarity | Duty Range | Dead Time | Fault State |
|---|---|---:|---|---|---|---|
| TODO | TODO | TODO Hz | TODO | TODO % | TODO ns | Disabled |

## Communication Hardware

| Interface | Pins | Peripheral | Speed | Electrical Standard | Termination/Pull |
|---|---|---|---:|---|---|
| TODO | TODO | TODO | TODO | TODO | TODO |

## Interrupts and DMA

| Source | Trigger | IRQ/DMA | Priority | 처리 정책 |
|---|---|---|---:|---|
| TODO | TODO | TODO | TODO | TODO |

## Power and Initialization Sequence

| 순서 | 조건/지연 | 동작 | 관련 신호 |
|---:|---|---|---|
| 1 | Reset | 모든 위험 출력을 안전 상태로 유지 | TODO |
| 2 | TODO | TODO | TODO |

## 미사용 핀 정책

- TODO: Analog 모드, Pull 설정 또는 보드 정책을 기록합니다.

## 미결 사항

| ID | 내용 | 하드웨어 영향 | 소프트웨어 영향 | 상태 |
|---|---|---|---|---|
| HSI-OPEN-001 | TODO(PROJECT) | TODO | TODO | Open |
