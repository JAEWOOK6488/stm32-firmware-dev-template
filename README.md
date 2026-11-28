# STM32 Firmware Template

소규모 STM32 보드의 요구사항, 하드웨어 인터페이스, 펌웨어 설계 및 검증을
일관된 방식으로 관리하기 위한 Markdown 중심 프로젝트 템플릿입니다.

## 시작 방법

1. GitHub에서 **Use this template**으로 새 저장소를 만듭니다.
2. 아래 문서를 번호 순서대로 작성합니다.
3. `AGENTS.md`의 빌드 명령과 프로젝트 규칙을 실제 환경에 맞게 수정합니다.
4. STM32CubeMX 프로젝트와 펌웨어를 `firmware/`에 추가합니다.
5. 회로도와 공개 가능한 하드웨어 자료를 `hardware/`에 추가합니다.

## 문서 구성

| 문서 | 목적 | 작성 시점 |
|---|---|---|
| `docs/01_REQUIREMENTS.md` | 검증 가능한 제품·펌웨어 요구사항 정의 | 개발 시작 전 |
| `docs/02_ARCHITECTURE.md` | 시스템 구성과 책임 분리 | 요구사항 작성 후 |
| `docs/03_HSI.md` | 하드웨어와 소프트웨어의 인터페이스 정의 | 회로 설계와 병행 |
| `docs/04_FW_DESIGN.md` | 펌웨어 모듈, 상태, 실행 구조 정의 | 구현 전 |
| `docs/05_PROTOCOL.md` | 외부 통신 규격 정의 | 통신 기능 설계 시 |
| `docs/06_VERIFICATION_PLAN.md` | 요구사항별 검증 방법과 합격 기준 정의 | 구현 전 |
| `docs/07_TRACEABILITY.md` | 요구사항, 설계, 코드, 검증 결과 연결 | 개발 전 과정 |
| `docs/08_DEVELOPMENT_FLASHING.md` | 개발 보드 Flash와 복구 절차 정의 | 보드 Bring-up 전 |
| `docs/test-reports/` | 버전별 실제 검증 결과 기록 | 릴리스 검증 시 |

통신 기능이 없는 프로젝트에서는 `05_PROTOCOL.md`를 `N/A`로 표시하거나
삭제할 수 있습니다.

## 기본 원칙

- 요구사항은 관찰하거나 측정할 수 있게 작성합니다.
- 핀과 주변장치 설정은 HSI와 STM32CubeMX `.ioc` 파일에 일치시킵니다.
- 요구사항마다 검증 방법과 합격 기준을 정의합니다.
- 테스트 플랜은 재사용하고 테스트 리포트는 검증 대상 버전별로 남깁니다.
- 펌웨어 버전은 CubeIDE 프로젝트의 `Core/Inc/app_version.h`에서 관리합니다.
- 코드, 문서, `.ioc`, 회로도가 충돌하면 추측으로 수정하지 않고 먼저 충돌을 해결합니다.

## 권장 ID 형식

```text
REQ-<영역>-<번호>   요구사항       예: REQ-ADC-001
HSI-<영역>-<번호>   HW/SW 인터페이스 예: HSI-ADC-001
VER-<영역>-<번호>   검증 항목       예: VER-ADC-001
```

## 디렉터리

```text
.
├── AGENTS.md
├── CLAUDE.md
├── CHANGELOG.md
├── docs/
│   ├── 01_REQUIREMENTS.md
│   ├── 02_ARCHITECTURE.md
│   ├── 03_HSI.md
│   ├── 04_FW_DESIGN.md
│   ├── 05_PROTOCOL.md
│   ├── 06_VERIFICATION_PLAN.md
│   ├── 07_TRACEABILITY.md
│   ├── 08_DEVELOPMENT_FLASHING.md
│   └── test-reports/
├── firmware/
├── hardware/
│   ├── schematic/
│   ├── pcb/
│   ├── bom/
│   └── release/
└── test-evidence/
```
