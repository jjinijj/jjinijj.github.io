---
layout: doc
title: nepnep AI 서비스 데이터 구조
nav_title: 데이터 구조
project: nepnep
order: 4
permalink: /docs/nepnep/data/
updated: 2026-12-10
mermaid: true
description: "AI 서비스 DB의 ERD와 테이블 명세. 백엔드에서 받는 ID가 어디로 이어지는지, API 필드와 어떻게 맞물리는지 정리했다."
---

## 범위

AI 서비스 DB의 테이블만 다룬다. 음성 인식 서버는 DB가 없다. 회의마다 인식 상태를 메모리에 두고, 전사 줄은 0.5초마다 백엔드로 보내고, 저장은 백엔드가 한다. 서버가 다시 시작되면 진행 중이던 회의의 인식 상태는 사라지고, 브라우저가 `start`의 `offsetMs`로 이어 붙인다([음성 인식 서버](/docs/nepnep/stt/) 참고).

`minutes`(회의록)와 `meeting_materials`(첨부 자료)는 백엔드 DB의 테이블이다. AI 서비스는 두 테이블의 ID만 저장하고 백엔드 DB를 읽지 않는다. 그래서 그림에서 두 테이블은 ID만 표시했고, 이어지는 선은 외래키가 없다는 뜻으로 점선을 썼다.

## ERD

<pre class="mermaid">
erDiagram
    rag_documents {
        text source_type PK "minutes, upload"
        bigint doc_id PK "회의록 ID 또는 첨부 자료 ID"
        text doc_version "회의록 확정 버전 번호 또는 파일 해시"
        bigint workspace_id "워크스페이스 단위 삭제"
        text title "회의 제목 또는 파일 이름"
        text status "queued, processing, ready, failed"
        text error_code
        int chunk_count
        text embed_model
        int embed_done "임베딩이 끝난 조각 수"
        int embed_total "전체 조각 수"
        timestamp meeting_started_at "첨부 자료는 NULL"
        timestamptz received_at "지금 버전을 받은 시각"
        timestamptz created_at
        timestamptz updated_at
    }

    rag_chunks {
        bigserial id PK
        text source_type FK
        bigint doc_id FK
        text doc_version
        bigint workspace_id
        int chunk_index
        text content "조각 글"
        jsonb location "근거 위치와 label"
        int token_count
        vector_384 embedding
        timestamptz created_at
    }

    minutes {
        bigint id PK "백엔드 DB"
    }

    meeting_materials {
        bigint id PK "백엔드 DB"
    }

    rag_documents ||--o{ rag_chunks : "(source_type, doc_id)"
    minutes ||..o| rag_documents : "doc_id (minutes)"
    meeting_materials ||..o| rag_documents : "doc_id (upload)"
</pre>

`rag_chunks`는 `(source_type, doc_id)`로 `rag_documents`를 가리키고, 문서를 지우면 조각도 함께 지워진다(`ON DELETE CASCADE`). 작업 대기열 테이블 두 개(`rag_jobs`, `minutes_jobs`)는 다른 테이블과 외래키로 이어지지 않아서 그림에서 뺐다. [아래](#작업-대기열)에 따로 정리했다.

## 공통 규칙

- DB는 PostgreSQL이고, 임베딩은 pgvector 확장의 `vector` 타입에 저장한다. AI 서비스만 쓰는 DB다.
- 원문 파일, 사용자 정보, 질문과 답변은 저장하지 않는다.
- 작업 대기열의 `payload`(요청 본문)는 작업이 끝나면 비운다. 회의 내용이 DB에 남지 않게 하려는 것이다.
- 백엔드 DB의 테이블(`minutes`, `meeting_materials`)은 ID만 저장하고 외래키를 걸지 않는다.

| 테이블 | 기능 | 하는 일 | 지우는 시점 |
|---|---|---|---|
| `rag_documents` | RAG | 검색 대상 문서 한 건(회의록 또는 첨부 자료)의 상태 | 문서 삭제 API, 워크스페이스 삭제 API |
| `rag_chunks` | RAG | 문서를 나눈 조각과 임베딩 | 문서가 지워질 때(CASCADE). 새 버전이 오면 교체 |
| `rag_jobs` | RAG | 문서 넣기 작업 대기열 | 끝난 작업은 일정 기간 뒤 |
| `minutes_jobs` | 회의록 초안 | 초안 생성 작업 대기열 | 끝난 작업은 일정 기간 뒤 |

## rag_documents

검색 대상 문서 하나가 한 줄이다. 키가 `(source_type, doc_id)`라서 회의록 200번과 첨부 자료 200번은 다른 문서다.

| 컬럼 | 타입 | NULL | 기본값 | 키·제약 | 설명 |
|---|---|---|---|---|---|
| `source_type` | text | N | | PK, CHECK | `minutes`(회의록) 또는 `upload`(첨부 자료). API `sourceType` |
| `doc_id` | bigint | N | | PK | 백엔드가 발급한 회의록 ID 또는 첨부 자료 ID. API `docId` |
| `doc_version` | text | N | | | 마지막으로 접수한 버전. 회의록은 확정 버전 번호, 첨부 자료는 파일 해시. API `docVersion` |
| `workspace_id` | bigint | N | | INDEX | 소속 워크스페이스. 워크스페이스를 지울 때 이 값으로 찾는다. API `workspaceId` |
| `title` | text | N | | | 회의 제목 또는 파일 이름 |
| `status` | text | N | | CHECK | `queued` / `processing` / `ready` / `failed`. DB의 `queued`는 API에서 `accepted`로 보인다 |
| `error_code` | text | Y | | | 실패 이유 코드 (예: `too_large`, `internal_error`). API `errorCode` |
| `chunk_count` | int | N | 0 | | 지금 버전의 조각 수 |
| `embed_model` | text | Y | | | 조각을 만든 모델. `모델이름@revision` 형식 |
| `embed_done` | int | N | 0 | | 임베딩이 끝난 조각 수. 묶음 하나를 끝낼 때마다 늘어난다 |
| `embed_total` | int | N | 0 | | 전체 조각 수. 문서를 나누기 전에는 0 |
| `meeting_started_at` | timestamp | Y | | | 회의 시작 시각. 시간대 없이 받은 시각 그대로 저장한다. 첨부 자료는 NULL |
| `received_at` | timestamptz | N | `now()` | | 지금 버전을 받은 시각. 첨부 자료는 이 값을 올린 날로 쓴다 |
| `created_at` | timestamptz | N | `now()` | | |
| `updated_at` | timestamptz | N | `now()` | | |

| 인덱스 | 컬럼 | 용도 |
|---|---|---|
| `rag_documents_pkey` | `(source_type, doc_id)` | 기본 키 |
| `rag_documents_workspace_idx` | `(workspace_id)` | 워크스페이스 단위 삭제 |

- 상태 조회 응답의 `progress`(0~100)는 `embed_done / embed_total`로 계산하고, 처리 중에는 99를 넘지 않는다. `ready`이면 값과 관계없이 100이다.
- 같은 문서의 같은 `doc_version`을 다시 보내도 결과는 하나다.

## rag_chunks

문서를 나눈 조각 하나가 한 줄이다. 검색은 이 테이블에서 한다.

| 컬럼 | 타입 | NULL | 기본값 | 키·제약 | 설명 |
|---|---|---|---|---|---|
| `id` | bigserial | N | | PK | |
| `source_type` | text | N | | FK | 문서 키의 앞부분 |
| `doc_id` | bigint | N | | FK | 문서 키의 뒷부분 |
| `doc_version` | text | N | | UNIQUE 일부 | 이 조각을 만든 문서 버전 |
| `workspace_id` | bigint | N | | INDEX 일부 | 검색 범위를 좁힐 때 쓴다 |
| `chunk_index` | int | N | | UNIQUE 일부 | 문서 안 순번 |
| `content` | text | N | | | 조각 글. 256토큰 이하. 답변 근거(`citations`)의 `text`로 나간다 |
| `location` | jsonb | N | | | 근거 위치와 표시용 `label`. API `location` |
| `token_count` | int | N | | | 조각의 토큰 수 |
| `embedding` | vector(384) | N | | | [`dragonkue/multilingual-e5-small-ko`](https://huggingface.co/dragonkue/multilingual-e5-small-ko) 임베딩 |
| `created_at` | timestamptz | N | `now()` | | |

`location`은 문서 종류에 따라 모양이 다르다.

```json
{"type": "time",    "startMs": 754000, "endMs": 791000, "label": "12:34~13:11"}
{"type": "section", "heading": "결정 사항", "label": "결정 사항"}
```

| 제약·인덱스 | 내용 | 용도 |
|---|---|---|
| `rag_chunks_doc_fkey` | FK `(source_type, doc_id)` → `rag_documents`, `ON DELETE CASCADE` | 문서를 지우면 조각도 지운다 |
| `rag_chunks_doc_version_chunk_key` | UNIQUE `(source_type, doc_id, doc_version, chunk_index)` | 같은 버전을 두 번 넣지 않는다 |
| `rag_chunks_workspace_doc_idx` | `(workspace_id, source_type, doc_id)` | 검색 전에 범위를 좁힌다 |

- 벡터 인덱스(HNSW 등)는 아직 없다. 검색은 워크스페이스와 문서로 먼저 좁힌 뒤, 남은 조각을 모두 비교한다.
- 버전 교체(옛 조각 삭제와 새 조각 삽입)는 한 트랜잭션에서 한다. 교체가 끝나기 전까지는 옛 버전이 검색된다.

## 작업 대기열

202로 접수한 요청은 대기열 테이블에 쌓였다가 작업자가 하나씩 꺼내 처리한다. 두 테이블은 같은 방식으로 움직인다.

- **꺼내기**: `status = 'queued' AND run_after <= now()`인 줄을 `FOR UPDATE SKIP LOCKED`로 하나씩 가져간다. 작업자가 여럿이어도 같은 작업을 두 번 잡지 않는다.
- **재시도**: 실패하면 `run_after`를 뒤로 미뤄 다시 `queued`로 돌린다. 정해진 횟수를 넘으면 `failed`로 끝낸다.
- **멈춘 작업**: `running`인 채로 오래 멈춰 있으면 다시 잡는다.
- **정리**: 끝난 작업(`done`, `failed`)은 일정 기간 보관한 뒤 지운다.

### rag_jobs — 문서 넣기

| 컬럼 | 타입 | NULL | 기본값 | 키·제약 | 설명 |
|---|---|---|---|---|---|
| `id` | bigserial | N | | PK | |
| `source_type` | text | N | | CHECK | `minutes` 또는 `upload` |
| `doc_id` | bigint | N | | INDEX 일부 | 외래키 없음. 문서가 지워져도 기록은 남는다 |
| `doc_version` | text | N | | | 처리할 버전 |
| `workspace_id` | bigint | Y | | INDEX | 워크스페이스를 지울 때 대기 중인 작업도 지운다 |
| `payload` | jsonb | N | | | 요청 본문. 작업이 끝나면 비운다 |
| `status` | text | N | `queued` | CHECK | `queued` / `running` / `done` / `failed` |
| `attempts` | int | N | 0 | | 시도 횟수 |
| `request_id` | text | Y | | | 요청 추적 ID |
| `last_error` | text | Y | | | 마지막 실패 이유 |
| `run_after` | timestamptz | N | `now()` | | 이 시각이 지나야 꺼낸다. 재시도를 미룰 때 쓴다 |
| `started_at` | timestamptz | Y | | | `running`이 된 시각 |
| `created_at` | timestamptz | N | `now()` | | |
| `updated_at` | timestamptz | N | `now()` | | |

| 인덱스 | 컬럼 | 조건 | 용도 |
|---|---|---|---|
| `rag_jobs_ready_idx` | `(run_after, id)` | `status = 'queued'` | 다음 작업 꺼내기 |
| `rag_jobs_running_idx` | `(started_at)` | `status = 'running'` | 멈춘 작업 찾기 |
| `rag_jobs_finished_idx` | `(updated_at)` | `status IN ('done', 'failed')` | 끝난 작업 정리 |
| `rag_jobs_doc_idx` | `(source_type, doc_id)` | | 문서별 작업 찾기 |
| `rag_jobs_workspace_idx` | `(workspace_id)` | | 워크스페이스 단위 삭제 |

### minutes_jobs — 회의록 초안

| 컬럼 | 타입 | NULL | 기본값 | 키·제약 | 설명 |
|---|---|---|---|---|---|
| `id` | bigserial | N | | PK | |
| `request_id` | text | N | | UNIQUE | 요청 ID. 중복 요청을 가려낸다. API `requestId` |
| `minutes_id` | bigint | N | | | 백엔드의 회의록 ID. 외래키 없음. API `minutesId` |
| `payload` | jsonb | N | | | 요청 본문. 작업이 끝나면 비운다 |
| `status` | text | N | `queued` | CHECK | `queued` / `running` / `done`(콜백 보냄) / `failed`(콜백을 못 보냈거나 시도 횟수 초과) |
| `result_status` | text | Y | | CHECK | 콜백으로 보낸 결과. `SUCCEEDED` 또는 `FAILED` |
| `error_code` | text | Y | | | 실패 결과의 코드 |
| `attempts` | int | N | 0 | | 시도 횟수 |
| `last_error` | text | Y | | | 마지막 실패 이유 |
| `run_after` | timestamptz | N | `now()` | | 이 시각이 지나야 꺼낸다 |
| `started_at` | timestamptz | Y | | | `running`이 된 시각 |
| `created_at` | timestamptz | N | `now()` | | |
| `updated_at` | timestamptz | N | `now()` | | |

| 인덱스 | 컬럼 | 조건 | 용도 |
|---|---|---|---|
| `minutes_jobs_request_id_key` | `(request_id)` | UNIQUE | 중복 요청 막기 |
| `minutes_jobs_ready_idx` | `(run_after, id)` | `status = 'queued'` | 다음 작업 꺼내기 |
| `minutes_jobs_running_idx` | `(started_at)` | `status = 'running'` | 멈춘 작업 찾기 |
| `minutes_jobs_finished_idx` | `(updated_at)` | `status IN ('done', 'failed')` | 끝난 작업 정리 |

- 같은 `request_id`가 다시 오면, 앞 요청이 `SUCCEEDED`로 끝났거나 아직 처리 중일 때만 `DUPLICATE`로 답한다. 실패로 끝난 요청은 새로 받는다.
