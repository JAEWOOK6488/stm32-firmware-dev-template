# Communication Protocol

통신 기능이 없다면 문서 상태를 `N/A`로 표시하고 이유를 기록합니다.

## 문서 정보

| 항목 | 값 |
|---|---|
| 상태 | Draft / Approved / N/A |
| Protocol | CAN / UART / RS-485 / USB / BLE / TODO |
| 문서 버전 | 0.1 |

## Physical and Link Settings

| 항목 | 값 |
|---|---|
| Bitrate/Baudrate | TODO |
| Data bits | TODO |
| Parity | TODO |
| Stop bits | TODO |
| Byte order | Little/Big endian |
| Node address | TODO |
| Timeout | TODO ms |

## Frame Format

| Field | Offset | Size | 설명 |
|---|---:|---:|---|
| Header | 0 | TODO | TODO |
| Payload | TODO | TODO | TODO |
| CRC | TODO | TODO | TODO |

## Message Definitions

| Message ID | 이름 | 방향 | 주기/조건 | 길이 | 관련 요구사항 |
|---|---|---|---|---:|---|
| TODO | TODO | RX/TX | TODO | TODO | TODO |

### Message TODO — 이름

| Byte/Bit | Signal | Type | Scale | Offset | Unit | Range | Invalid Value |
|---|---|---|---:|---:|---|---|---|
| TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO |

## Command and Response

```text
Controller                         Device
    | -------- Command -----------> |
    | <------- Response ------------ |
```

- 응답 제한 시간: TODO ms
- 재시도 횟수: TODO
- 중복 명령 처리: TODO

## Timeout and Error Handling

| 오류 | 검출 조건 | 동작 | 복구 조건 |
|---|---|---|---|
| Timeout | TODO ms 동안 미수신 | TODO | TODO |
| CRC Error | CRC 불일치 | TODO | TODO |

## Version Compatibility

| Protocol Version | Firmware Version | 호환성/변경 사항 |
|---|---|---|
| 0.1 | TODO | Initial draft |
