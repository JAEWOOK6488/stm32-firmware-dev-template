# Agent Instructions

이 저장소에서 작업하기 전에 다음 문서를 읽는다.

1. `docs/01_REQUIREMENTS.md`
2. `docs/03_HSI.md`
3. `docs/04_FW_DESIGN.md`
4. `docs/06_VERIFICATION_PLAN.md`
5. `docs/07_TRACEABILITY.md`
6. Flash 또는 Option Byte 작업 전 `docs/08_DEVELOPMENT_FLASHING.md`

## Source of truth

- 제품과 펌웨어 동작: `docs/01_REQUIREMENTS.md`
- 핀, 신호 및 전기적 조건: `docs/03_HSI.md`
- MCU 주변장치 설정: `firmware/*.ioc`
- 펌웨어 모듈과 실행 구조: `docs/04_FW_DESIGN.md`
- 통신 프레임: `docs/05_PROTOCOL.md`
- 검증 방법과 합격 기준: `docs/06_VERIFICATION_PLAN.md`
- 개발 Flash와 복구 절차: `docs/08_DEVELOPMENT_FLASHING.md`

문서, 회로도, `.ioc` 및 코드가 충돌하면 임의로 하나를 선택하지 않는다.
충돌 항목과 영향을 보고하고 기준을 확정한 후 수정한다.

## Firmware rules

- `TODO(PROJECT)` 표시가 있는 항목을 실제 프로젝트 정보로 교체한다.
- 새 STM32CubeIDE 프로젝트를 초기화하거나 기존 프로젝트를 이 구조에 편입할 때
  CubeIDE 프로젝트 루트의 `Core/Inc/app_version.h`를 생성한다. 같은 역할의
  버전 파일이 이미 있으면 중복 생성하지 않고 기존 파일을 사용한다.
- `app_version.h`에는 Semantic Version의 Major, Minor, Patch, 문자열 버전,
  릴리스 날짜 및 호환 PCB Revision을 정의한다.
- `main.c` 등 진단 인터페이스에서 버전 정보가 필요하면 `app_version.h`를
  포함해 사용한다. 버전 값을 여러 소스 파일에 중복 정의하지 않는다.
- 릴리스할 때 `app_version.h`와 `CHANGELOG.md`를 함께 갱신한다.
- `__DATE__`와 `__TIME__`은 빌드 시각이며 릴리스 날짜나 마지막 수정일로
  사용하지 않는다. 마지막 수정 이력은 Git으로 확인한다.
- 보드에 Flash하기 전에 대상 MCU, PCB Revision, Application 주소 및 Debugger를 확인한다.
- Flash 후 Verify를 수행한다.
- 실제 MCU의 Reference Manual과 프로젝트 정책을 확인하지 않고 Option Byte를 변경하지 않는다.
- RDP Level 2 또는 복구 불가능한 보호 설정을 자동으로 적용하지 않는다.
- STM32CubeMX 생성 영역 밖의 생성 코드를 직접 수정하지 않는다.
- 사용자 코드는 지정된 USER CODE 영역 또는 별도 모듈에 작성한다.
- HSI 변경 없이 핀, 주변장치, Active Level 또는 안전 상태를 변경하지 않는다.
- 인터럽트 서비스 루틴은 짧고 비차단 방식으로 작성한다.
- 인터럽트와 메인 컨텍스트가 공유하는 데이터의 동시 접근을 명시적으로 처리한다.
- 물리량에는 단위가 드러나는 이름을 사용한다. 예: `voltage_mV`, `timeout_ms`.
- 동적 메모리 사용 여부는 `docs/04_FW_DESIGN.md`의 정책을 따른다.
- 하드웨어 특성을 추측하지 않는다. 정의되지 않은 조건은 미결 사항으로 기록한다.

## Workflow

1. 관련 요구사항 ID와 HSI 항목을 찾는다.
2. 현재 코드, `.ioc` 및 관련 문서의 일치 여부를 확인한다.
3. 영향받는 모듈과 검증 항목을 정한다.
4. 가장 작은 일관된 변경을 구현한다.
5. 프로젝트 빌드와 적용 가능한 검증을 수행한다.
6. 영향을 받은 설계 문서와 추적표를 갱신한다.
7. 변경 파일, 검증 결과, 남은 위험을 보고한다.

## Build and verification

프로젝트 생성 시 아래 명령을 실제 명령으로 교체한다.

```text
Configure: TODO(PROJECT)
Build:     TODO(PROJECT)
Test:      TODO(PROJECT)
Flash:     TODO(PROJECT)
```

## Definition of done

- 펌웨어가 경고 없이 빌드된다.
- 펌웨어 버전 변경 시 `app_version.h`와 `CHANGELOG.md`가 일치한다.
- 변경과 관련된 검증 항목이 실행되거나 미실행 사유가 기록된다.
- 핀 또는 주변장치 변경이 HSI와 `.ioc`에 함께 반영된다.
- 통신 변경이 프로토콜 문서에 반영된다.
- 새 동작에 요구사항 ID와 검증 방법이 있다.
- `docs/07_TRACEABILITY.md`가 현재 상태와 일치한다.

## Code review rules

- 요구사항이나 HSI에 근거하지 않은 하드웨어 가정을 지적한다.
- Fault 상태에서 위험 출력이 안전 상태로 전환되는지 확인한다.
- 인터럽트 안의 차단 호출, 긴 처리 및 안전하지 않은 공유 데이터 접근을 지적한다.
- 코드와 `.ioc`, HSI, 프로토콜 정의가 불일치하면 지적한다.
- 변경된 요구사항에 검증 항목이나 결과가 없으면 지적한다.
