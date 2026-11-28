# Hardware

프로젝트의 하드웨어 설계 자료를 보관하는 선택적 디렉터리입니다.
사용하지 않는 항목은 비워두거나 삭제할 수 있습니다.

```text
hardware/
├── schematic/   회로도 원본과 검토용 PDF
├── pcb/         PCB 설계 원본
├── bom/         부품 목록
└── release/     보드 Revision별 제조 출력물
```

## 권장 파일

| 디렉터리 | 선택적 파일 예시 |
|---|---|
| `schematic/` | 편집 가능한 회로도, 회로도 PDF |
| `pcb/` | PCB Layout과 프로젝트 설정 |
| `bom/` | BOM CSV 또는 XLSX |
| `release/` | Gerber, Drill, Pick and Place, 제조 메모 |

대용량 3D 모델은 필요한 경우 Git LFS를 사용합니다. 제조사 데이터시트는
저장소에 복사하기보다 부품번호와 공식 링크를 문서에 기록하는 것을 권장합니다.
