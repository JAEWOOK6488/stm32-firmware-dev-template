# Firmware Design

## 설계 정보

| 항목 | 값 |
|---|---|
| MCU | TODO(PROJECT) |
| Framework | STM32 HAL / LL / Bare metal / RTOS |
| Toolchain | TODO(PROJECT) |
| STM32Cube Package | TODO(PROJECT) |
| C Standard | TODO(PROJECT) |

## 설계 원칙

- 하드웨어 접근은 MCU 또는 Device Driver 계층으로 제한합니다.
- Application 계층은 핀 번호 대신 기능 인터페이스를 사용합니다.
- ISR에서는 이벤트 저장이나 플래그 설정만 수행하고 긴 처리는 실행 컨텍스트로 넘깁니다.
- 오류 발생 시 `03_HSI.md`에 정의된 안전 상태를 적용합니다.

## 모듈 구성

| 모듈 | 계층 | 책임 | 입력 | 출력 | 관련 요구사항 |
|---|---|---|---|---|---|
| TODO | Application | TODO | TODO | TODO | TODO |
| Fault Manager | Service | 오류 수집, 우선순위 판단, 안전 동작 요청 | 오류 이벤트 | 시스템 Fault 상태 | REQ-SAFE-001 |

## 실행 모델

Bare-metal super loop 또는 RTOS 중 실제 구조를 남기고 나머지는 삭제합니다.

### Bare-metal 예시

```text
Initialize
   |
while (1)
   +-- Process fast events
   +-- Run periodic tasks
   +-- Process communication
   +-- Update state machine
   +-- Service watchdog
```

### RTOS 태스크 표

| Task | Period/Event | Priority | Worst-case Time | Stack | 책임 |
|---|---|---:|---:|---:|---|
| TODO | TODO | TODO | TODO us | TODO B | TODO |

## Interrupt and DMA Design

| ISR/DMA | 발생 조건 | ISR 처리 | 후속 처리 | 공유 데이터 보호 |
|---|---|---|---|---|
| TODO | TODO | TODO | TODO | TODO |

## State Machine

```text
RESET -> INIT -> STANDBY -> RUN
           |        |       |
           +--------+-------+-> FAULT
```

| 상태 | 진입 조건 | 수행 동작 | 이탈 조건 | 출력 상태 |
|---|---|---|---|---|
| INIT | Reset 완료 | 주변장치 및 서비스 초기화 | 초기화 성공/실패 | Safe |
| STANDBY | 초기화 성공 | 명령 대기 | Enable/Fault | Safe |
| RUN | Enable 조건 충족 | 정상 제어 | Disable/Fault | Active |
| FAULT | 오류 감지 | 위험 출력 차단 및 진단 기록 | 복구 조건 | Safe |

## Fault Handling

| Fault ID | 감지 조건 | 즉시 동작 | 복구 조건 | 저장/보고 |
|---|---|---|---|---|
| FAULT-001 | TODO | TODO | TODO | TODO |

## Data Ownership

| 데이터 | 소유 모듈 | Writer | Reader | 동시 접근 방식 |
|---|---|---|---|---|
| TODO | TODO | TODO | TODO | TODO |

## Memory Policy

- 동적 메모리: 사용/미사용
- Stack 한도 및 측정 방법: TODO
- 비휘발성 저장 데이터: TODO
- 데이터 무결성 방법: CRC/이중화/없음/TODO

## Watchdog

- 종류: IWDG/WWDG/없음
- Timeout: TODO ms
- Refresh 주체: TODO
- Refresh 허용 조건: TODO

## Bootloader and Update

- Bootloader 사용 여부: TODO
- 업데이트 인터페이스: TODO
- 이미지 검증: TODO
- 실패 시 복구 방법: TODO

## Coding and Generated Code Policy

- STM32CubeMX 생성 파일과 사용자 모듈의 경계를 기록합니다.
- USER CODE 블록 사용 규칙을 기록합니다.
- 정적 분석, 포매터 및 컴파일 경고 정책을 기록합니다.

## 미결 사항

| ID | 내용 | 영향 | 상태 |
|---|---|---|---|
| FW-OPEN-001 | TODO(PROJECT) | TODO | Open |
