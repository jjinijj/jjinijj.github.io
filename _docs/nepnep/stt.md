---
layout: doc
title: nepnep 음성 인식 서버
nav_title: 음성 인식 서버
project: nepnep
order: 3
permalink: /docs/nepnep/stt/
updated: 2026-12-10
description: "회의 소리를 WebSocket으로 받아 한국어 전사 줄을 만든다. 브라우저와 주고받는 메시지와 전사 줄 형식을 정리했다."
---

## 하는 일

브라우저가 보내는 회의 소리를 WebSocket으로 받아 한국어 전사 줄을 만들고, 백엔드로 0.5초마다 보낸다. DB는 없고 회의마다 메모리에 인식 상태를 둔다. 한 프로세스가 모델을 한 번만 올리고 여러 회의를 동시에 받는다.

FastAPI가 만드는 OpenAPI 명세에는 WebSocket 경로가 나오지 않아서, 이 문서에 따로 정리했다. 모델을 고르고 정확도와 자원 사용을 고친 과정은 [nepnep 개발일지](/categories/#nepnep)에 있다.

## 연결

```text
WS /ws/stt/meetings/{meetingId}?ticket=…
```

- `ticket`은 백엔드가 발급한 입장권이다. 연결할 때마다 새로 받는다.
- 연결 주소, `start` 메시지, 입장권의 회의 번호가 모두 같아야 받는다.

## 브라우저 → 서버

- 바이너리: 16kHz 모노 16비트 PCM(little-endian). 100ms = 3,200바이트
- 텍스트:

  ```json
  {"type":"start", "meetingId":"12", "offsetMs":0}
  {"type":"pause"}
  {"type":"resume"}
  {"type":"end"}
  ```

- 다시 붙을 때는 `offsetMs`에 이어 보낼 위치를 넣는다. 겹친 소리는 버리고, 빈 시간은 무음으로 채운다.

## 서버 → 브라우저

```json
{"type":"ready", "meetingId":"12", "meetingMs":0}
{"type":"ended"}
{"type":"error", "message":"…"}
```

시각은 모두 회의 시작 기준 음성 밀리초다. 실제 시각은 백엔드가 받은 때로 기록한다.

## 닫는 코드

| 코드 | 경우 | 브라우저가 할 일 |
|---|---|---|
| 1008 | 입장권이 없거나 맞지 않음, 회의 번호가 서로 다름 | 새 입장권으로 다시 |
| 1013 | 서버가 지금 새 회의를 받을 수 없음. 이미 열린 회의의 다시 연결은 받음 | 잠시 뒤 새 입장권으로 다시 |
| 4001 | 같은 회의로 새 연결이 와서 자리를 내줌 | 다시 붙지 않음 |
| 4002 | 짧은 시간에 한 회의의 연결이 여러 번 바뀜 (두 창이 서로 밀어냄) | 다시 붙지 않음 |

자리를 내준 연결이 닫히기 전까지 보낸 소리는 버린다. 같은 구간이 두 번 들어가 뒤 줄 시각이 밀리는 것을 막기 위해서다.

## 전사 줄 형식

서버가 백엔드로 보내는 전사 줄이다. 0.5초마다 바뀐 줄만 모아 보낸다.

```json
{ "segments": [
  { "seq": 7541, "rev": 3, "text": "1차 배포는 목요일로 하죠",
    "startMs": 754000, "endMs": 757400, "final": true,
    "lowConfidence": false, "kind": null, "recovered": false },
  { "seq": 7542, "rev": 1, "text": "그럼 QA는",
    "startMs": 758100, "final": false },
  { "seq": 7539, "rev": 2, "text": "…", "startMs": 749000,
    "final": false, "deleted": true } ] }
```

- 같은 줄은 같은 `seq`로 매번 줄 전체 글자를 보내고, `rev`가 큰 것이 덮어쓴다. 그래서 같은 요청을 두 번 받아도 결과가 같다.
- 보내지 못한 줄은 다음 주기에 다시 보낸다.

| 필드 | 설명 |
|---|---|
| `seq` | 회의 안 줄 번호. `start`의 `offsetMs ÷ 10`부터 세어 서버가 다시 켜져도 겹치지 않음. 시간 순서는 아님 |
| `rev` | 그 줄의 몇 번째 버전인지 (1부터) |
| `text` · `raw` | 보여 줄 글자 / 용어를 바꾸기 전 원래 글자 (바뀐 줄만, [#007](/nepnep/2026/12/02/nepnep-devlog-007.html)) |
| `startMs` · `endMs` | 회의 기준 음성 밀리초. 말하는 중에는 `endMs` 없음 |
| `final` | 말하는 중(`false`) / 확정. 확정한 줄은 다시 보내지 않음 |
| `lowConfidence` | 글자 중 확신도 0.3 미만이 20% 이상 |
| `kind` | `backchannel`(맞장구) · `filler`(간투사) · `null` |
| `recovered` | 스트리밍 인식이 놓친 말을 VAD로 찾아 다시 인식한 보완 줄. 약 2초 늦게 앞 시각 자리에 끼워짐 |
| `deleted` | 말하는 중으로 보낸 줄을 확정 없이 버림 |
