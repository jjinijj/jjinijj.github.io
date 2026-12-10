---
layout: doc
title: nepnep API 문서 — 개요
nav_title: 개요
project: nepnep
order: 1
permalink: /docs/nepnep/
updated: 2026-12-10
description: "nepnep에서 내가 맡은 AI 서비스와 음성 인식 서버의 API. 공통 규칙과 콜백을 정리했다."
---

## 담당 범위

nepnep(넵넵)은 팀 프로젝트다. API 문서는 그중 내가 만든 두 서비스만 다루고, 프로젝트 전체는 기술서에 정리했다.

| 문서 | 내용 |
|---|---|
| [AI 서비스 API](/docs/nepnep/ai/) | RAG 검색·답변, 회의 중 챗봇, 회의록 초안. OpenAPI 명세를 Redoc으로 보여 준다 |
| [음성 인식 서버](/docs/nepnep/stt/) | 브라우저와 주고받는 WebSocket 규약, 전사 줄 형식 |
| [데이터 구조](/docs/nepnep/data/) | AI 서비스 DB의 ERD와 테이블 명세, API 필드 연결 |
| [nepnep 기술서](/docs/nepnep/nepnep.pdf) (PDF) | 프로젝트 전체: 기획 배경, 화면 기획, 시스템 설계, 구현·검증. 팀원 담당 포함, 역할 분담은 21쪽 |

두 서비스 모두 사용자가 직접 부르지 않는다. AI 서비스는 백엔드가 부르고, 음성 인식 서버는 백엔드가 발급한 입장권을 가진 브라우저만 붙는다. 그래서 이 문서에는 서버 주소와 인증 방법을 적지 않았다. 예시 데이터는 모두 지어낸 값이다.

## 공통 규칙

- 오류 본문은 `{"error": 코드, "detail": 이유}` 하나로 맞춘다.

  | 상태 | 코드 | 경우 |
  |---|---|---|
  | 400 | `INVALID_INPUT` | 요청 값이 형식에 맞지 않음 |
  | 409 | `CONFLICT` | 이미 있는 값과 충돌 (예: 같은 문서의 워크스페이스가 다름) |
  | 503 | `NOT_READY` | 아직 요청을 받을 수 없음 (예: DB 연결 전) |

- 같은 요청이 다시 와도 결과는 하나다. 문서는 문서 버전으로, 회의록 초안은 `requestId`로, 전사 줄은 줄 번호(`seq`)와 버전(`rev`)으로 구분한다.
- 서비스 사이 요청은 `X-Request-Id`로 추적한다. 로그와 콜백에 같은 값을 붙인다.
- 로그에는 질문·답·회의 내용을 남기지 않는다. ID, 개수, 상태, 오류 코드, 걸린 시간만 남긴다.

## 콜백 (AI 서비스 → 백엔드)

오래 걸리는 일은 `202`로 접수만 하고, 끝나면 요청에 담긴 `callbackUrl`로 결과를 보낸다. 콜백은 AI 서비스가 보내는 쪽이라 OpenAPI 명세에는 나오지 않아서 여기에 따로 적었다.

| 콜백 | 보내는 때 | 본문 |
|---|---|---|
| 문서 넣기 결과 | `POST /internal/rag/documents` 처리가 끝났을 때 | `sourceType`, `docId`, `docVersion`, `status`(`ready` / `failed`), `errorCode`, `chunkCount` |
| 회의록 초안 결과 | `POST /internal/minutes/drafts` 처리가 끝났을 때 | `requestId`, `status`(`SUCCEEDED` / `FAILED`), 칸별 `sections`, 넣지 못한 줄, 용어 교정 목록 |

회의록 초안의 용어 교정 목록은 [개발일지 #007](/nepnep/2026/12/02/nepnep-devlog-007.html)에서 회의 용어로 쌓는 데 쓴다.
