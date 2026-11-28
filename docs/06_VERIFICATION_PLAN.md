# Verification Plan

## 목적

모든 요구사항에 대해 검증 방법, 환경, 절차 및 합격 기준을 정의합니다.
이 문서는 반복해서 사용하며 실제 결과는 버전별 Verification Report에 기록합니다.

## 검증 방법

| 방법 | 용도 | 예시 |
|---|---|---|
| Test | 입력이나 사건을 가해 동작 확인 | 상태 전이, 통신, Fault 처리 |
| Measurement | 시간이나 전기적 값을 계측 | 응답 시간, PWM 주기, 전압 |
| Inspection | 문서, 코드 또는 설정 검토 | 핀 설정, 코딩 규칙 |
| Analysis | 계산이나 도구 결과로 확인 | Flash/RAM, CPU 부하 |
| Demonstration | 실제 사용 시나리오 수행 | 부팅, 조작, 업데이트 |

## 공통 시험 환경

| 항목 | 값 |
|---|---|
| 대상 보드 | TODO(PROJECT) |
| 전원 | TODO V / TODO A |
| Debugger | TODO(PROJECT) |
| Compiler | TODO(PROJECT) |
| 계측 장비 | TODO(PROJECT) |
| 주변 장치 | TODO(PROJECT) |

## Verification Matrix

| 검증 ID | 요구사항 ID | 검증 방법 | 합격 기준 요약 | 자동/수동 |
|---|---|---|---|---|
| VER-BOOT-001 | REQ-BOOT-001 | Measurement | 초기화 시간이 요구 한도 이내 | Manual |
| VER-APP-001 | REQ-APP-001 | Test | TODO | TODO |
| VER-SAFE-001 | REQ-SAFE-001 | Test | 위험 출력이 제한 시간 내 Safe 상태 | Manual |

## VER-BOOT-001 — 부팅 시간 검증

- 관련 요구사항: `REQ-BOOT-001`
- 목적: 전원 인가 후 초기화 완료 시간을 측정합니다.
- 사전 조건: TODO
- 장비: 오실로스코프, 전원공급기
- 측정 지점: TODO

### 절차

1. 시험 장비와 보드를 연결합니다.
2. 보드 전원을 인가합니다.
3. 전원 신호와 초기화 완료 신호의 시간 차를 측정합니다.
4. 정해진 반복 횟수만큼 측정합니다.

### 합격 기준

- 최대 부팅 시간: TODO ms 이하
- 비정상 출력 발생: 0회

### 기록할 데이터

- 최소, 최대 및 평균 부팅 시간
- 반복 횟수
- 파형 파일 경로

## VER-APP-001 — TODO

- 관련 요구사항: `REQ-APP-001`
- 목적: TODO
- 사전 조건: TODO
- 장비: TODO

### 절차

1. TODO

### 합격 기준

- TODO

### 기록할 데이터

- TODO

## 회귀 검증 정책

- 변경된 요구사항과 직접 연결된 검증 항목을 재실행합니다.
- 공통 드라이버, Clock, 인터럽트, 메모리 또는 상태 머신 변경 시 영향받는 전체 검증을 재실행합니다.
- 릴리스 후보는 모든 Must 요구사항의 검증 결과가 PASS여야 합니다.

## 판정 값

| 판정 | 의미 |
|---|---|
| PASS | 합격 기준 충족 |
| FAIL | 합격 기준 미충족 |
| BLOCKED | 환경 또는 선행 조건 때문에 수행 불가 |
| NOT_RUN | 아직 수행하지 않음 |
