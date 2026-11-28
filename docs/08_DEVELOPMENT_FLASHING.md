# Development Flashing Guide

개발 및 디버깅 단계에서 STM32 보드에 펌웨어를 기록하는 절차를 정의합니다.
양산 보안, 키 Provisioning 및 영구 보호 정책은 실제 제품 프로젝트에서 별도의
`SECURITY_POLICY.md`로 정의합니다.

## Target Information

| 항목 | 값 |
|---|---|
| MCU | TODO(PROJECT) |
| PCB Revision | TODO(PROJECT) |
| Debugger | ST-LINK / J-LINK / TODO |
| Interface | SWD / JTAG / TODO |
| Programming Tool | STM32CubeIDE / STM32CubeProgrammer / TODO |
| Firmware Format | ELF / HEX / BIN |
| Application Address | TODO(PROJECT) |

## Development Security Defaults

| 항목 | 개발 기본값 | 비고 |
|---|---|---|
| Debug Port | Enabled | SWD/JTAG 디버깅 허용 |
| RDP | Level 0 | 별도 승인 없이 변경하지 않음 |
| WRP | Disabled | 필요한 시험에서만 적용 |
| PCROP | Disabled | 필요한 시험에서만 적용 |
| Secure Boot | Project dependent | 적용 시 별도 설계 필요 |

## Safety Rules

- 대상 MCU와 PCB Revision을 확인한 후 Flash합니다.
- 전원 전압과 Debugger 연결 방향을 확인합니다.
- 실제 MCU의 Reference Manual을 확인하지 않고 Option Byte를 변경하지 않습니다.
- 개발 단계에서는 별도 결정이 없으면 RDP Level 0을 유지합니다.
- RDP Level 2 또는 복구 불가능한 보호 설정을 적용하지 않습니다.
- Bootloader가 있는 제품은 Application 시작 주소를 확인합니다.
- Flash 후 Verify를 수행합니다.

## Flash Procedure

1. 보드 전원을 끈 상태에서 Debugger를 연결합니다.
2. 대상 MCU와 PCB Revision을 확인합니다.
3. 보드에 규정된 전원을 공급합니다.
4. Debugger 연결을 확인합니다.
5. 빌드 대상과 Build Configuration을 확인합니다.
6. 펌웨어를 Flash합니다.
7. Flash Verify 결과를 확인합니다.
8. Reset 후 `app_version.h`의 버전이 표시되는지 확인합니다.
9. 최소 기능 점검을 수행합니다.

## Commands

프로젝트에서 사용하는 실제 명령으로 교체합니다.

```text
Build:  TODO(PROJECT)
Flash:  TODO(PROJECT)
Verify: TODO(PROJECT)
Erase:  TODO(PROJECT)
```

## Recovery Procedure

연결 또는 Flash가 실패했을 때의 프로젝트별 복구 절차를 작성합니다.

1. 전원과 SWD 배선을 확인합니다.
2. Reset 상태에서 연결하는 방법을 시도합니다.
3. 현재 Option Byte 값을 읽고 프로젝트 기준값과 비교합니다.
4. 필요한 경우 승인된 방법으로 Mass Erase합니다.
5. 기준 펌웨어를 다시 Flash하고 Verify합니다.

## Development Flash Record

정식 검증이나 릴리스 기록이 필요할 때 사용합니다.

| Date | Board/Serial | PCB Rev | Firmware | Git Commit | Result | Notes |
|---|---|---|---|---|---|---|
| YYYY-MM-DD | TODO | TODO | vX.Y.Z | TODO | PASS/FAIL | TODO |

## Production Handoff

양산 단계로 전환하기 전에 다음 항목을 별도 보안 정책에서 결정합니다.

- RDP, WRP, PCROP 및 Debug Port 정책
- Bootloader와 Application 보호 영역
- 펌웨어 서명과 무결성 검증
- Anti-rollback 정책
- 장치별 Key와 Serial Number Provisioning
- 양산 Programmer, 작업 순서 및 생산 기록
- 복구, 재작업 및 폐기 절차
