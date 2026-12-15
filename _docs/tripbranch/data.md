---
layout: doc
title: TripBranch 데이터 구조
nav_title: 데이터 구조
project: TripBranch
order: 3
permalink: /docs/tripbranch/data/
updated: 2026-12-16
description: "Supabase 테이블 26개와 컬럼 293개의 명세, 테이블 관계도(ERD). 장소 데이터·대화 세션·사용자·독립 테이블로 나눠 정리했다."
---

## 범위

서울 여행지를 대화로 추천하는 서비스 TripBranch의 데이터베이스다. Supabase(PostgreSQL) 테이블 전체를 컬럼 단위로 정리했다.

- 장소 데이터는 한국관광공사 TourAPI와 서울시 공공데이터를 적재하고, 리뷰·블로그·사진으로 만든 임베딩(pgvector)을 함께 둔다.
- 모든 테이블에 RLS(행 수준 보안)를 켜고 정책을 두지 않았다. 브라우저는 DB에 직접 접근할 수 없고, FastAPI 서버만 서버 권한으로 읽고 쓴다.
- `fk`는 다른 테이블의 값을 담지만 DB에 FK 제약을 걸지 않은 컬럼이다. 대화 세션 테이블은 오래된 게스트 계정을 지울 때 대화 기록 때문에 삭제가 막히거나 대화 기록이 함께 지워지지 않도록, FK 대신 값으로만 연결했다.
- 계정에 붙는 사용자 테이블 3개만 로그인 계정(`auth.users`)에 FK를 걸어, 회원 탈퇴 시 함께 지워지게 했다.

## ERD

<p class="doc-figure"><a href="/docs/tripbranch/erd.svg"><img src="/docs/tripbranch/erd.svg" alt="TripBranch ERD — 테이블 26개의 관계" loading="lazy"></a></p>

그림을 누르면 원본 크기로 열린다.

## 테이블 목록

| 테이블 | 용도 | 컬럼 |
|---|---|---|
| **장소 데이터** | | |
| [`places`](#places) | 장소 기본정보와 운영정보 캐시. 추천이 읽는 중심 테이블 | 39 |
| [`place_sync_runs`](#place_sync_runs) | 장소 동기화 작업 한 번의 실행 기록 | 16 |
| [`place_sync_locks`](#place_sync_locks) | 같은 지역 동기화가 겹치지 않게 막는 잠금 | 5 |
| [`place_enrichments`](#place_enrichments) | TourAPI에 없는 자체 정보. 재동기화해도 덮이지 않게 분리 | 12 |
| [`place_concentration_mappings`](#place_concentration_mappings) | 장소와 관광지 집중률 API 이름의 연결 | 9 |
| [`place_barrier_free`](#place_barrier_free) | 장소별 편의시설(무장애) 원문과 휠체어·유모차 접근 판정 | 22 |
| [`place_associations`](#place_associations) | 관광공사 연관 관광지 데이터로 만든 장소 간 연결 | 6 |
| [`place_embeddings`](#place_embeddings) | 블로그·리뷰·소개글을 잘게 나눈 문장 임베딩 | 22 |
| [`place_image_embeddings`](#place_image_embeddings) | 장소 사진 한 장당 이미지 임베딩(보관용) | 8 |
| [`place_mood_vectors`](#place_mood_vectors) | 사진 임베딩 평균으로 만든 장소별 분위기 벡터 | 8 |
| [`place_preference_tags`](#place_preference_tags) | 리뷰에서 뽑은 장소별 취향 태그와 언급 수 | 12 |
| [`place_preference_evidence`](#place_preference_evidence) | 취향 태그마다 보여 줄 대표 후기 문장 | 13 |
| **대화 세션** | | |
| [`agent_states`](#agent_states) | 대화 세션 하나의 현재 상태 | 18 |
| [`recommendation_histories`](#recommendation_histories) | 세션에서 추천·거절·폐점 제외한 장소 이력 | 6 |
| [`condition_change_logs`](#condition_change_logs) | 대화 중 조건이 바뀐 기록(변경 한 건당 한 행) | 10 |
| [`trace_records`](#trace_records) | 요청 실행 단계별 지연시간·버전·지표 기록 | 13 |
| [`response_feedback`](#response_feedback) | 답변에 누른 좋아요·싫어요와 사유 | 10 |
| [`session_messages`](#session_messages) | 화면에 나갔던 답변을 턴 단위로 그대로 보관 | 7 |
| [`saved_place_lists`](#saved_place_lists) | 세션에서 담아 둔 장소 보관함 | 4 |
| **사용자** | | |
| [`user_preferences`](#user_preferences) | 계정별 취향 설정 | 3 |
| [`user_favorites`](#user_favorites) | 계정별 즐겨찾기 장소 | 3 |
| [`saved_schedules`](#saved_schedules) | 사용자가 쓰기로 고른 일정을 계정에 보관 | 8 |
| **독립 테이블** | | |
| [`place_mood_axes`](#place_mood_axes) | 분위기 축(예: 차분함) 방향 벡터와 기준 문장 | 9 |
| [`place_mood_center`](#place_mood_center) | 사진 검색에서 빼는 전체 평균 벡터(한 행) | 4 |
| [`municipal_parking_lots`](#municipal_parking_lots) | 서울시 공영주차장 주소·좌표 카탈로그 | 9 |
| [`public_toilets`](#public_toilets) | 서울시 공중화장실 위치 전량 | 17 |

## 장소 데이터

TourAPI에서 적재한 장소와, 장소 하나에 붙는 보강·검색용 데이터

### places

**장소 기본정보와 운영정보 캐시. 추천이 읽는 중심 테이블**

한국관광공사 TourAPI의 장소 목록과 상세 운영정보를 함께 저장한 테이블이다. 추천할 때 TourAPI를 직접 부르지 않고 이 테이블을 읽어 응답 시간을 줄인다. 원문(`*_raw`)과 파싱한 운영시간(`operating_schedule`)을 함께 보관해, 파서를 고쳐도 API를 다시 부르지 않고 재처리할 수 있다.

- 기본키: `content_id`
- 규모: 컬럼 39개
- 참조하는 테이블: `last_sync_run_id` → `place_sync_runs` (삭제 시 NULL로)
- 참조받는 테이블: `place_associations`, `place_barrier_free`, `place_concentration_mappings`, `place_embeddings`, `place_enrichments`, `place_image_embeddings`, `place_mood_vectors`, `place_preference_tags`

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `content_id` | text | N |  | PK | TourAPI `contentid`. 이 저장소 전체에서 장소를 가리키는 기준 식별자이며 PK이다.<br>빈 문자열·공백만 있는 값 불가 |
| `content_type_id` | text | N |  |  | TourAPI `contenttypeid`. 12 관광지, 14 문화시설, 15 축제공연행사, 25 여행코스, 28 레포츠, 32 숙박, 38 쇼핑, 39 음식점이다.<br>빈 문자열·공백만 있는 값 불가 |
| `title` | text | N |  |  | 장소명이다. 공백만 있는 값은 제약으로 막는다.<br>빈 문자열·공백만 있는 값 불가 |
| `address` | text | Y |  |  | TourAPI `addr1` 도로명 주소다. |
| `latitude` | float8 | Y |  |  | 위도다. TourAPI 응답의 `mapy`에서 온다. −90~90 범위를 제약으로 강제한다.<br>조건: `((latitude IS NULL) OR ((latitude >= ('-90')) AND (latitude <= (90))))` |
| `longitude` | float8 | Y |  |  | 경도다. TourAPI 응답의 `mapx`에서 온다. −180~180 범위를 제약으로 강제한다.<br>조건: `((longitude IS NULL) OR ((longitude >= ('-180')) AND (longitude <= (180))))` |
| `area_code` | text | N |  |  | TourAPI 지역코드다. 서울이 `11`이다.<br>빈 문자열·공백만 있는 값 불가 |
| `district_code` | text | N |  |  | 시·군·구 코드다. TourAPI 응답의 법정동 시군구 코드(`lDongSignguCd`)를 그대로 쓴다(예: 종로구 `110`).<br>빈 문자열·공백만 있는 값 불가 |
| `lcls_systm1` | text | Y |  |  | TourAPI 분류체계 대분류 코드다(예: `SH` 쇼핑, `FD` 음식, `VE` 관람시설, `HS` 역사, `EV` 행사, `NA` 자연). |
| `lcls_systm2` | text | Y |  |  | 분류체계 중분류다. 값이 있으면 `lcls_systm1`도 반드시 있어야 한다. |
| `lcls_systm3` | text | Y |  |  | 분류체계 소분류다. 값이 있으면 대·중분류가 모두 있어야 한다. |
| `operating_hours_raw` | text | Y |  |  | `detailIntro2` 운영시간 원문이다. 유형별 응답 키(`usetime`, `opentimefood` 등)를 모은다. |
| `rest_date_raw` | text | Y |  |  | `detailIntro2` 휴무일 원문이다. |
| `operating_schedule` | jsonb | Y |  |  | 운영시간·휴무일 원문을 파싱한 결과다. `rules`(요일·기간별 시간대), `closure_rules`(휴무 규칙), `availability`(`scheduled`·`all_day`·`unknown`), `warnings`, `assumption_reason`을 담는다.<br>JSON 객체만 허용 |
| `operating_parse_status` | text | N | `'unknown'` |  | 파싱 결과의 신뢰도다. `parsed`·`partial`·`unknown`·`assumed` 중 하나이며 기본값은 `unknown`이다.<br>허용값: `parsed`, `partial`, `unknown`, `assumed` |
| `operating_parser_version` | text | N | `'operating-hours-1.0.0'` |  | 이 행을 파싱한 파서 버전이다. 컬럼 기본값은 `operating-hours-1.0.0`이지만 현재 대부분 `operating-hours-1.2.0`이다.<br>빈 문자열·공백만 있는 값 불가 |
| `source_modified_at` | timestamptz | Y |  |  | TourAPI가 알려준 원본 수정 시각(`modifiedtime`)이다. |
| `list_fetched_at` | timestamptz | N |  |  | 이 장소를 목록 조회로 마지막에 받아온 시각이다. |
| `detail_fetched_at` | timestamptz | Y |  |  | `detailIntro2` 상세조회를 마지막으로 성공한 시각이다. |
| `last_seen_at` | timestamptz | N |  |  | 목록 응답에서 이 장소를 마지막으로 본 시각이다. `list_fetched_at`과 같은 값이 들어간다. |
| `detail_fetch_status` | text | N | `'pending'` |  | 상세조회 상태다. `pending`·`success`·`empty`·`failed` 중 하나이며 기본값은 `pending`이다. `empty`는 조회는 됐지만 운영시간·휴무일이 둘 다 없었다는 뜻이다.<br>허용값: `pending`, `success`, `empty`, `failed` |
| `detail_error_code` | text | Y |  |  | 상세조회 실패 원인 코드다. `failed`일 때만 값이 있고 그 외 상태에서는 반드시 `NULL`이어야 한다는 제약이 걸려 있다. |
| `is_active` | boolean | N | `true` |  | 추천 후보로 쓸 수 있는 장소인지 여부다. 기본값은 `true`이다. |
| `inactive_reason` | text | Y |  |  | 비활성 사유다. `missing_from_source`·`closed`·`moved_outside_area`·`invalid_data`·`manual_exclusion` 중 하나다.<br>허용값: `missing_from_source`, `closed`, `moved_outside_area`, `invalid_data`, `manual_exclusion` |
| `inactive_at` | timestamptz | Y |  |  | 비활성으로 바꾼 시각이다. |
| `last_sync_run_id` | uuid | Y |  | FK | 이 행을 마지막으로 건드린 동기화 실행의 ID이다. `place_sync_runs.id`를 참조하며, 실행 이력을 지워도 장소는 남도록 `on delete set null`이다. |
| `created_at` | timestamptz | N | `now()` |  | 이 장소 행이 처음 저장된 시각이다. |
| `updated_at` | timestamptz | N | `now()` |  | 마지막으로 수정된 시각이다. `places_set_updated_at` 트리거가 관리한다. |
| `parking_info_raw` | text | Y |  |  | `detailIntro2` 주차 안내 원문이다. 유형별 필드(`parking`, `parkingculture` 등)를 모은다. 축제(15)는 해당 필드가 없어 항상 `NULL`이다. |
| `parking_fee_raw` | text | Y |  |  | `detailIntro2` 주차 요금 원문(`parkingfee`·`parkingfeeleports`)이다. 이용요금과 구분한다. |
| `use_fee_raw` | text | Y |  |  | `detailIntro2` 이용요금 원문(`usefee`·`usefeeleports`·`usetimefestival`)이다. 축제는 필드명이 `usetimefestival`이지만 내용은 요금이다. |
| `discount_info_raw` | text | Y |  |  | `detailIntro2` 할인정보 원문(`discountinfo`·`discountinfofestival`·`discountinfofood`)이다. |
| `first_image_url` | text | Y |  |  | 목록 응답 `firstimage`의 대표 이미지 URL이다. `list_fetched_at` 주기로 갱신된다. |
| `thumbnail_url` | text | Y |  |  | 목록 응답 `firstimage2`의 썸네일 URL이다. `list_fetched_at` 주기로 갱신된다. |
| `info_center_raw` | text | Y |  |  | `detailIntro2` 안내처 원문이다. 유형별 필드(`infocenter`, `infocenterculture` 등)를 모은다. 전화번호 외에 기관명이 섞일 수 있고, 축제(15)는 `sponsor1tel`을 쓰므로 항상 `NULL`이다. |
| `baby_carriage_raw` | text | Y |  |  | `detailIntro2` 유모차 대여 원문(`chkbabycarriage` 계열)이다. 숙박·축제는 항상 `NULL`이다. |
| `pet_raw` | text | Y |  |  | `detailIntro2` 반려동물 동반 원문(`chkpet` 계열)이다. |
| `credit_card_raw` | text | Y |  |  | `detailIntro2` 신용카드 가능 원문(`chkcreditcard` 계열)이다. 쇼핑(38)에 값이 몰려 있다. |
| `restroom_raw` | text | Y |  |  | `detailIntro2` 화장실 설명 원문(`restroom`)이다. 유형 구분 없이 한 키이며 쇼핑(38)에 값이 몰려 있다. |

여러 컬럼에 걸친 제약조건 4개

| 이름 | 종류 | 내용 |
|---|---|---|
| places_active_state_valid | 검사 | 조건: `((is_active AND (inactive_reason IS NULL) AND (inactive_at IS NULL)) OR ((NOT is_active) AND (inactive_reason IS NOT NULL) AND (inactive_at IS NOT NULL)))` |
| places_category_hierarchy_valid | 검사 | 조건: `(((lcls_systm2 IS NULL) OR (lcls_systm1 IS NOT NULL)) AND ((lcls_systm3 IS NULL) OR ((lcls_systm1 IS NOT NULL) AND (lcls_systm2 IS NOT NULL))))` |
| places_detail_error_matches_status | 검사 | 조건: `(((detail_fetch_status = 'failed') AND (detail_error_code IS NOT NULL)) OR ((detail_fetch_status <> 'failed') AND (detail_error_code IS NULL)))` |
| places_successful_detail_has_fetched_at | 검사 | 조건: `((detail_fetch_status <> 'success') OR (detail_fetched_at IS NOT NULL))` |

인덱스 7개

| 이름 | 정의 |
|---|---|
| places_active_area_district_idx | `USING btree (area_code, district_code) WHERE is_active` |
| places_active_content_type_idx | `USING btree (content_type_id) WHERE is_active` |
| places_active_lcls_systm3_idx | `USING btree (lcls_systm3) WHERE is_active` |
| places_detail_refresh_idx | `USING btree (detail_fetch_status, detail_fetched_at)` |
| places_last_sync_run_id_idx | `USING btree (last_sync_run_id)` |
| places_pkey | `UNIQUE USING btree (content_id)` |
| places_source_modified_at_idx | `USING btree (source_modified_at)` |

### place_sync_runs

**장소 동기화 작업 한 번의 실행 기록**

한 자치구의 장소 동기화(목록 조회 + 상세 조회) 한 번을 한 행으로 기록한다. 배치가 중간에 끊겨 일부만 반영된 상황은 장소 데이터만 보고 알 수 없어, 실행 단위로 처리 범위와 실패를 남긴다.

- 기본키: `id`
- 규모: 컬럼 16개
- 참조받는 테이블: `place_sync_locks`, `places`

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `id` | uuid | N | `gen_random_uuid()` | PK | 실행 식별자다. PK이며 `gen_random_uuid()`로 생성한다. |
| `area_code` | text | N |  |  | 동기화한 지역코드다. 서울이 `11`이다.<br>빈 문자열·공백만 있는 값 불가 |
| `district_code` | text | N |  |  | 동기화한 시·군·구 코드다.<br>빈 문자열·공백만 있는 값 불가 |
| `started_at` | timestamptz | N | `now()` |  | 실행을 시작한 시각이다. 기본값은 `now()`이며 내림차순 인덱스가 걸려 있다. |
| `completed_at` | timestamptz | Y |  |  | 실행이 끝난 시각이다. `running` 상태에서는 반드시 비어 있고, 종료 상태에서는 반드시 값이 있으며 `started_at` 이후여야 한다. |
| `status` | text | N | `'running'` |  | 실행 결과다. `running`·`success`·`partial_failure`·`failed` 중 하나이며 기본값은 `running`이다. `success`인 행은 `failed_count`가 0이어야 한다는 제약이 함께 걸려 있다.<br>허용값: `running`, `success`, `partial_failure`, `failed` |
| `api_total_count` | integer | Y |  |  | TourAPI 목록 응답이 알려준 전체 건수다. |
| `processed_count` | integer | N | `0` |  | 이번 실행이 실제로 처리한 장소 수다. 기본값 0이다. |
| `success_count` | integer | N | `0` |  | 처리에 성공한 장소 수다. 기본값 0이다. |
| `failed_count` | integer | N | `0` |  | 처리에 실패한 장소 수다. 기본값 0이다. |
| `new_count` | integer | N | `0` |  | 이번 실행에서 새로 추가된 장소 수다. 기본값 0이다. |
| `updated_count` | integer | N | `0` |  | 기존 장소 중 값이 갱신된 수다. 기본값 0이다. |
| `deactivated_count` | integer | N | `0` |  | 이번 목록에서 보이지 않아 비활성으로 바뀐 장소 수다. 기본값 0이다. |
| `error_summary` | jsonb | Y |  |  | 오류 코드별 발생 횟수다. JSON 객체여야 한다는 제약이 걸려 있다.<br>JSON 객체만 허용 |
| `created_at` | timestamptz | N | `now()` |  | 이 행이 만들어진 시각이다. 기본값 `now()`이며 실무적으로 `started_at`과 같다. |
| `detail_attempted_count` | integer | Y |  |  | 이 실행이 `detailIntro2`를 부른 장소 수다. `NULL`이면 "0회 불렀다"가 아니라 "재지 않은 실행"(열 추가 이전이거나 중단된 실행)이다.<br>조건: `((detail_attempted_count IS NULL) OR (detail_attempted_count >= 0))` |

여러 컬럼에 걸친 제약조건 3개

| 이름 | 종류 | 내용 |
|---|---|---|
| place_sync_runs_completion_valid | 검사 | 허용값: `success`, `partial_failure`, `failed` |
| place_sync_runs_counts_nonnegative | 검사 | 조건: `(((api_total_count IS NULL) OR (api_total_count >= 0)) AND (processed_count >= 0) AND (success_count >= 0) AND (failed_count >= 0) AND (new_count >= 0) AND (updated_count >= 0) AND (deactivated_count >= 0))` |
| place_sync_runs_success_has_no_failures | 검사 | 조건: `((status <> 'success') OR (failed_count = 0))` |

인덱스 3개

| 이름 | 정의 |
|---|---|
| place_sync_runs_area_district_started_at_idx | `USING btree (area_code, district_code, started_at DESC)` |
| place_sync_runs_pkey | `UNIQUE USING btree (id)` |
| place_sync_runs_started_at_idx | `USING btree (started_at DESC)` |

### place_sync_locks

**같은 지역 동기화가 겹치지 않게 막는 잠금**

같은 자치구의 동기화가 겹쳐 실행되지 않게 막는 잠금 테이블이다. REST 요청은 DB 세션을 유지하지 않아 세션 기반 잠금을 쓸 수 없으므로, 지역별 잠금 행과 만료 시각으로 한 번에 하나만 실행되게 한다.

- 기본키: `area_code`, `district_code`
- 규모: 컬럼 5개
- 참조하는 테이블: `sync_run_id` → `place_sync_runs` (삭제 시 함께 삭제)

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `area_code` | text | N |  | PK | 잠금을 건 지역코드다. `district_code`와 묶어 PK를 이룬다. 공백만 있는 값은 제약으로 막는다.<br>빈 문자열·공백만 있는 값 불가 |
| `district_code` | text | N |  | PK | 잠금을 건 시·군·구 코드다. `area_code`와 함께 PK이다.<br>빈 문자열·공백만 있는 값 불가 |
| `sync_run_id` | uuid | N |  | FK, UK | 이 잠금을 쥔 실행의 ID이다. `place_sync_runs.id`를 참조하며 유니크 제약이 걸려 있어 한 실행이 두 지역을 동시에 잠글 수 없다. 실행 이력이 지워지면 잠금도 함께 지워진다(`on delete cascade`). |
| `acquired_at` | timestamptz | N | `now()` |  | 잠금을 획득한 시각이다. 기본값은 `now()`이다. |
| `expires_at` | timestamptz | N |  |  | 잠금 만료 시각이다. 반드시 `acquired_at`보다 뒤여야 한다. |

여러 컬럼에 걸친 제약조건 1개

| 이름 | 종류 | 내용 |
|---|---|---|
| place_sync_locks_expiration_valid | 검사 | 조건: `(expires_at > acquired_at)` |

인덱스 2개

| 이름 | 정의 |
|---|---|
| place_sync_locks_pk | `UNIQUE USING btree (area_code, district_code)` |
| place_sync_locks_sync_run_unique | `UNIQUE USING btree (sync_run_id)` |

### place_enrichments

**TourAPI에 없는 자체 정보. 재동기화해도 덮이지 않게 분리**

TourAPI가 주지 않는 정보(장소 유형, 예상 체류 시간, 날씨 태그, 공식 출처로 확인한 보강값)를 담는다. `places`와 분리해, 외부 데이터를 다시 동기화해도 직접 채운 값이 덮이지 않게 했다.

- 기본키: `content_id`
- 규모: 컬럼 12개
- 참조하는 테이블: `content_id` → `places` (삭제 시 함께 삭제)

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `content_id` | text | N |  | PK, FK | `places.content_id`와 같은 장소 식별자다. PK이자 FK이다. |
| `place_type` | text | N |  |  | TripBranch가 정한 장소 유형이다. `attraction`·`cultural_facility`·`festival`·`leisure`·`shopping`·`restaurant` 중 하나로 제약돼 있다.<br>허용값: `attraction`, `cultural_facility`, `festival`, `leisure`, `shopping`, `restaurant` |
| `place_tags` | text[] | N | `'{}'` |  | 장소의 세부 분류 태그 목록이다. 기본값은 빈 배열이고 원소에 `NULL`이 들어갈 수 없다. GIN 인덱스가 걸려 있다.<br>배열 안에 NULL 불가 |
| `estimated_visit_minutes` | integer | Y |  |  | 예상 체류 시간(분)이다. 값이 있으면 0보다 커야 한다.<br>조건: `((estimated_visit_minutes IS NULL) OR (estimated_visit_minutes > 0))` |
| `recommendation_tags` | text[] | N | `'{}'` |  | 추천 상황을 나타내는 태그 목록이다. 기본값은 빈 배열이며 GIN 인덱스가 걸려 있다.<br>배열 안에 NULL 불가 |
| `weather_tags` | text[] | N | `'{}'` |  | 날씨 조건 태그 목록이다. 기본값은 빈 배열이다.<br>배열 안에 NULL 불가 |
| `reservation_required` | boolean | Y |  |  | 예약이 필요한 장소인지 여부다. |
| `source_type` | text | N |  |  | 이 보강값의 출처 종류다. `manual_research`·`external_data`·`derived` 중 하나로 제약돼 있다.<br>허용값: `manual_research`, `external_data`, `derived` |
| `verified_at` | timestamptz | Y |  |  | 값을 마지막으로 확인한 시각이다. |
| `created_at` | timestamptz | N | `now()` |  | 이 행이 처음 저장된 시각이다. |
| `updated_at` | timestamptz | N | `now()` |  | 마지막으로 수정된 시각이다. `place_enrichments_set_updated_at` 트리거가 관리한다. |
| `official_facts` | jsonb | N | `'{}'` |  | TourAPI 누락을 공식 출처로 보강한 필드별 객체다. 기본값은 빈 객체이고 JSON 객체여야 한다는 제약(`place_enrichments_official_facts_is_object`)이 걸려 있다. 각 값은 `value`·`status`·`merge_policy`·`verified_at`·`sources`를 보존한다. `status`는 `verified`·`needs_review`·`not_applicable`, `merge_policy`는 `fallback_if_places_missing`·`do_not_merge`가 관측된다.<br>JSON 객체만 허용 |

인덱스 4개

| 이름 | 정의 |
|---|---|
| place_enrichments_pkey | `UNIQUE USING btree (content_id)` |
| place_enrichments_place_tags_idx | `USING gin (place_tags)` |
| place_enrichments_place_type_idx | `USING btree (place_type)` |
| place_enrichments_recommendation_tags_idx | `USING gin (recommendation_tags)` |

### place_concentration_mappings

**장소와 관광지 집중률 API 이름의 연결**

한국관광공사 관광지 집중률 API의 장소 이름과 `places`의 장소를 연결한다. 집중률 API는 장소 ID 없이 이름으로만 조회되므로, 장소마다 조회에 쓸 검색어 목록을 관리한다.

- 기본키: `content_id`
- 규모: 컬럼 9개
- 참조하는 테이블: `content_id` → `places` (삭제 시 함께 삭제)

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `content_id` | text | N |  | PK, FK | `places.content_id`와 같은 장소 식별자다. PK이자 FK이다. |
| `primary_concentration_name` | text | N |  |  | 집중률 API가 쓰는 정식 장소명이다. 공백만 있는 값은 제약으로 막고, 인덱스가 걸려 있다.<br>빈 문자열·공백만 있는 값 불가 |
| `concentration_aliases` | text[] | N | `'{}'` |  | 같은 장소를 가리키는 다른 표기 목록이다. 기본값은 빈 배열이고 원소에 `NULL`이 들어갈 수 없다.<br>배열 안에 NULL 불가 |
| `match_method` | text | N |  |  | 이 매핑을 만든 방법이다. `exact`·`normalized`·`manual`·`exact_with_alias` 중 하나로 제약돼 있다.<br>허용값: `exact`, `normalized`, `manual`, `exact_with_alias` |
| `confidence_score` | numeric(5,4) | Y |  |  | 매칭 신뢰도이며 0~1 범위로 제약돼 있다. 현재 모든 행이 `1`이다.<br>조건: `((confidence_score IS NULL) OR ((confidence_score >= (0)) AND (confidence_score <= (1))))` |
| `verified_at` | timestamptz | Y |  |  | 사람이 이 매핑을 확인한 시각이다. 현재 값이 있는 행은 없다. |
| `created_at` | timestamptz | N | `now()` |  | 이 행이 처음 저장된 시각이다. |
| `updated_at` | timestamptz | N | `now()` |  | 마지막으로 수정된 시각이다. `place_concentration_mappings_set_updated_at` 트리거가 관리한다. |
| `concentration_search_keys` | text[] | N | `'{}'` |  | 집중률 API의 `tAtsNm` 파라미터에 넣을 검색어 목록이다. 앞에서부터 시도하고 결과가 나오면 멈춘다. 1순위는 이관 전 단수 컬럼의 값이며, 나머지는 긴 토큰 우선·동률 시 뒤쪽 우선으로 붙인다.<br>배열 안에 NULL 불가<br>조건: `(array_to_string(concentration_search_keys, ',') !~ '\s')`<br>조건: `(NOT (''= ANY (concentration_search_keys)))`<br>조건: `(cardinality(concentration_search_keys) > 0)` |

인덱스 2개

| 이름 | 정의 |
|---|---|
| place_concentration_mappings_pkey | `UNIQUE USING btree (content_id)` |
| place_concentration_mappings_primary_name_idx | `USING btree (primary_concentration_name)` |

### place_barrier_free

**장소별 편의시설(무장애) 원문과 휠체어·유모차 접근 판정**

TourAPI 무장애 여행 정보의 원문을 장소별로 저장한다. 원문을 읽어 휠체어·유모차 접근과 시각 안내 가능 여부를 `possible`·`partial`·`impossible`로 판정한 값도 함께 둔다. 무장애 목록에 등록된 장소만 행이 있다.

- 기본키: `content_id`
- 규모: 컬럼 22개
- 참조하는 테이블: `content_id` → `places` (삭제 시 함께 삭제)

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `content_id` | text | N |  | PK, FK | `places.content_id`와 같은 장소 식별자다. PK이자 FK이며, 장소가 삭제되면 이 행도 함께 지워진다(`on delete cascade`). |
| `approach_route_raw` | text | Y |  |  | 응답 키 `route`. 도로·주차장에서 출입문 앞까지의 접근로 서술이다. |
| `entrance_access_raw` | text | Y |  |  | 응답 키 `exit`. 주출입구의 단차·경사로·문 종류다. 출구가 아니다. |
| `elevator_raw` | text | Y |  |  | 응답 키 `elevator`. 엘리베이터·실내 경사로 안내다. |
| `accessible_restroom_raw` | text | Y |  |  | 응답 키 `restroom`. 장애인 화장실 안내다. 일반 화장실은 `places.restroom_raw`(`detailIntro2`)가 따로 담는다. |
| `accessible_parking_raw` | text | Y |  |  | 응답 키 `parking`. 장애인 주차구역 안내다. |
| `braille_block_raw` | text | Y |  |  | 응답 키 `braileblock`(응답 키의 철자가 이렇다). 점자블록 설치 안내다. |
| `braille_promotion_raw` | text | Y |  |  | 응답 키 `brailepromotion`. 점자 안내판·홍보물 안내다. |
| `audio_guide_raw` | text | Y |  |  | 응답 키 `audioguide`. 음성 안내 제공 여부다. |
| `guide_dog_raw` | text | Y |  |  | 응답 키 `helpdog`. 안내견 동반 가능 여부다. |
| `wheelchair_rental_raw` | text | Y |  |  | 응답 키 `wheelchair`. 휠체어 대여 여부이며, 휠체어 출입 가능 여부가 아니다. |
| `stroller_rental_raw` | text | Y |  |  | 응답 키 `stroller`. 유모차 대여 여부다. |
| `nursing_room_raw` | text | Y |  |  | 응답 키 `lactationroom`. 수유실 안내다. |
| `infant_family_etc_raw` | text | Y |  |  | 응답 키 `infantsfamilyetc`. 기저귀 교환대·어린이실 등 영유아 가족 편의시설이다. |
| `public_transport_raw` | text | Y |  |  | 응답 키 `publictransport`. 저상버스 운행·역 엘리베이터 등 접근 교통편 안내다. 원문에 `<br>` 태그가 섞여 있다. |
| `disability_etc_raw` | text | Y |  |  | 응답 키 `handicapetc`. 위 항목에 들어가지 않는 장애인 편의 서술이다. |
| `fetched_at` | timestamptz | N |  |  | 이 장소의 무장애 정보를 확인한 시각이다. 행의 존재 자체가 "무장애 목록에 있어 조회했다"는 뜻이고, 값이 전부 비어 있으면 "조회했더니 항목이 미입력이더라"는 뜻이다. |
| `created_at` | timestamptz | N | `now()` |  | 이 행이 처음 저장된 시각이다. |
| `updated_at` | timestamptz | N | `now()` |  | 마지막으로 갱신된 시각이다. `place_barrier_free_set_updated_at` 트리거가 관리한다. |
| `wheelchair_access_verdict` | text | Y |  |  | 접근로·주출입구·엘리베이터 원문을 읽어 내린 휠체어 접근 판정이다. `null`이면 판단할 원문이 없다는 뜻이라 휠체어 조건 검색에서 제외된다.<br>허용값: `possible`, `partial`, `impossible` |
| `stroller_access_verdict` | text | Y |  |  | 같은 원문을 유모차 기준으로 읽은 판정이다. 통로가 좁아 휠체어가 막히는 곳도 유모차는 지나갈 수 있고, 턱·계단은 둘 다 막힌다.<br>허용값: `possible`, `partial`, `impossible` |
| `visual_guide_verdict` | text | Y |  |  | 점자블록·점자 안내·음성 안내·안내견 원문을 읽어 내린 시각 안내 판정이다. 원문이 스스로 부족함을 밝힐 때만 `partial`이다.<br>허용값: `possible`, `partial`, `impossible` |

인덱스 1개

| 이름 | 정의 |
|---|---|
| place_barrier_free_pkey | `UNIQUE USING btree (content_id)` |

### place_associations

**관광공사 연관 관광지 데이터로 만든 장소 간 연결**

한국관광공사 연관 관광지 정보(실제 이동 동선 기반)를 장소 간 연결로 저장한다. 원본은 TourAPI 장소 ID와 다른 코드를 쓰므로 이름과 자치구로 매칭한 결과만 적재하며, 기준 연월별로 이력을 남긴다.

- 기본키: `from_content_id`, `to_content_id`, `base_ym`
- 규모: 컬럼 6개
- 참조하는 테이블: `from_content_id` → `places` (삭제 시 함께 삭제)<br>`to_content_id` → `places` (삭제 시 함께 삭제)

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `from_content_id` | text | N |  | PK, FK | 기준 관광지의 `places.content_id`이다. FK이며 복합 PK의 일부다. |
| `to_content_id` | text | N |  | PK, FK | 연관 관광지의 `places.content_id`이다. FK이며 복합 PK의 일부다. `from_content_id`와 같을 수 없다(자기참조 제약). |
| `category` | text | N |  |  | 연관 관광지의 대분류다. `전체`·`관광지`·`음식`·`숙박` 중 하나로 제약돼 있다(현재 적재된 값은 `관광지`·`음식`·`숙박`뿐이다).<br>허용값: `전체`, `관광지`, `음식`, `숙박` |
| `rank` | smallint | N |  |  | 기준 관광지 기준 연관도 순위(1~50)이다. 값이 작을수록 연관도가 높다.<br>조건: `((rank >= 1) AND (rank <= 50))` |
| `base_ym` | text | N |  | PK | 원본 데이터의 기준 연월(`YYYYMM`)이다. 복합 PK의 일부라 같은 두 장소라도 월이 다르면 별도 행으로 이력이 쌓인다.<br>조건: `(base_ym ~ '^[0-9]{6}$')` |
| `created_at` | timestamptz | N | `now()` |  | 이 행이 처음 저장된 시각이다. 같은 `base_ym`을 재수집해 upsert해도 이 값은 바뀌지 않는다(적재 스크립트가 upsert 페이로드에 `created_at`을 아예 안 보낸다). |

여러 컬럼에 걸친 제약조건 1개

| 이름 | 종류 | 내용 |
|---|---|---|
| place_associations_not_self | 검사 | 조건: `(from_content_id <> to_content_id)` |

인덱스 3개

| 이름 | 정의 |
|---|---|
| place_associations_from_content_id_idx | `USING btree (from_content_id, rank)` |
| place_associations_pk | `UNIQUE USING btree (from_content_id, to_content_id, base_ym)` |
| place_associations_to_content_id_idx | `USING btree (to_content_id)` |

### place_embeddings

**블로그·리뷰·소개글을 잘게 나눈 문장 임베딩**

네이버 블로그, Google 리뷰, TourAPI 소개글을 문장 단위로 잘라 임베딩한 검색 근거 저장소다(768차원). 후보 장소를 먼저 좁힌 뒤, 같은 원문에서는 가장 관련 높은 조각 하나만 써서 장소별 근거 점수를 계산한다.

- 기본키: `id`
- 규모: 컬럼 22개
- 참조하는 테이블: `content_id` → `places` (삭제 시 함께 삭제)

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `id` | bigint | N | `자동 증가` | PK | DB 내부 행 식별자 |
| `content_id` | text | N |  | FK | `places`와 연결되는 장소 ID |
| `place_title` | text | N |  |  | 장소 표시명 |
| `source_type` | text | N |  |  | 원문 출처<br>허용값: `naver_post`, `google_review`, `tour_overview` |
| `source_text` | text | N |  |  | 임베딩한 청크 본문<br>빈 문자열·공백만 있는 값 불가 |
| `source_url` | text | Y |  |  | 원문 확인 URL |
| `source_ref` | text | N |  |  | 원본 문서 식별자다(네이버 글 주소, Google 리뷰 키, TourAPI 고정 참조값). 조각 번호는 붙이지 않는다.<br>빈 문자열·공백만 있는 값 불가 |
| `published_at` | timestamptz | Y |  |  | 원문 게시 시각 |
| `embedding` | vector(768) | N |  |  | 정규화된 본문 임베딩 |
| `model_name` | text | N |  |  | 임베딩 모델명 |
| `created_at` | timestamptz | N | `now()` |  | DB 최초 적재 시각 |
| `rating` | smallint | Y |  |  | Google 리뷰 별점<br>조건: `((rating IS NULL) OR ((rating >= 1) AND (rating <= 5)))` |
| `language` | text | Y |  |  | 원문 언어 |
| `is_translated` | boolean | Y |  |  | Google 자동번역 여부 |
| `chunk_index` | smallint | Y |  |  | 원문 내 0부터 시작하는 청크 순번 |
| `chunk_count` | smallint | Y |  |  | 원문의 전체 청크 수 |
| `token_count` | smallint | Y |  |  | jhgan 토크나이저 기준 청크 길이 |
| `document_id` | text | Y |  |  | 전처리 문서 고유 ID<br>빈 문자열·공백만 있는 값 불가 |
| `chunk_id` | text | Y |  |  | 문서·본문·설정 기반 청크 고유 ID<br>빈 문자열·공백만 있는 값 불가 |
| `content_hash` | text | Y |  |  | 전처리 원문 전체 SHA-256<br>빈 문자열·공백만 있는 값 불가 |
| `preprocessing_version` | text | Y |  |  | 원문 정제 규칙 버전<br>빈 문자열·공백만 있는 값 불가 |
| `embedding_version` | text | Y |  |  | 모델·청킹 운영 버전<br>빈 문자열·공백만 있는 값 불가 |

여러 컬럼에 걸친 제약조건 3개

| 이름 | 종류 | 내용 |
|---|---|---|
| place_embeddings_content_chunk_id_unique | 유일 | `content_id, chunk_id` 조합이 겹칠 수 없음 |
| place_embeddings_chunk_fields_nonnegative | 검사 | 조건: `(((chunk_index IS NULL) OR (chunk_index >= 0)) AND ((chunk_count IS NULL) OR (chunk_count > 0)) AND ((token_count IS NULL) OR (token_count > 0)))` |
| place_embeddings_chunk_index_within_count | 검사 | 조건: `((chunk_index IS NULL) OR (chunk_count IS NULL) OR (chunk_index < chunk_count))` |

인덱스 5개

| 이름 | 정의 |
|---|---|
| place_embeddings_content_chunk_id_unique | `UNIQUE USING btree (content_id, chunk_id)` |
| place_embeddings_content_id_idx | `USING btree (content_id)` |
| place_embeddings_document_id_idx | `USING btree (document_id) WHERE (document_id IS NOT NULL)` |
| place_embeddings_embedding_version_idx | `USING btree (embedding_version) WHERE (embedding_version IS NOT NULL)` |
| place_embeddings_pkey | `UNIQUE USING btree (id)` |

### place_image_embeddings

**장소 사진 한 장당 이미지 임베딩(보관용)**

장소 사진 한 장당 한 행인 이미지 임베딩이다(SigLIP 2, 768차원). 검색에 직접 쓰지 않고, 장소별 평균 벡터를 다시 계산하거나 "올린 사진과 이 사진이 닮았다"는 추천 근거를 보여 줄 때 읽는다. 문장 임베딩과는 벡터 공간이 달라 별도 테이블로 분리했다.

- 기본키: `id`
- 규모: 컬럼 8개
- 참조하는 테이블: `content_id` → `places` (삭제 시 함께 삭제)

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `id` | bigint | N | `자동 증가` | PK | 행 식별자다. 자동 증가한다. |
| `content_id` | text | N |  | FK | 사진이 속한 장소 ID이다. `places.content_id`를 참조하며 장소가 지워지면 함께 지워진다. `photo_order`와 묶어 유일하다. |
| `photo_order` | integer | N |  |  | TourAPI 이미지 API가 준 사진 순서다. 대표성이 높은 사진이 앞에 오므로 1이 가장 대표적이다.<br>조건: `(photo_order >= 1)` |
| `origin_url` | text | N |  |  | 사진 원본 주소다. 파일을 따로 저장하지 않고 이 주소로 다시 받는다. |
| `image_name` | text | Y |  |  | TourAPI가 준 사진 이름이다. 무장애 실측 사진처럼 성격이 다른 사진을 걸러낼 단서로 남긴다. |
| `embedding` | vector(768) | N |  |  | 사진 임베딩 벡터(768차원)이다. |
| `model_name` | text | N |  |  | 벡터를 만든 모델 이름이다. 모델이 바뀌면 벡터 공간이 달라져 기존 벡터와 섞어 쓸 수 없다. |
| `created_at` | timestamptz | N | `now()` |  | 행 생성 시각이다. |

여러 컬럼에 걸친 제약조건 1개

| 이름 | 종류 | 내용 |
|---|---|---|
| place_image_embeddings_content_photo_unique | 유일 | `content_id, photo_order` 조합이 겹칠 수 없음 |

인덱스 2개

| 이름 | 정의 |
|---|---|
| place_image_embeddings_content_photo_unique | `UNIQUE USING btree (content_id, photo_order)` |
| place_image_embeddings_pkey | `UNIQUE USING btree (id)` |

### place_mood_vectors

**사진 임베딩 평균으로 만든 장소별 분위기 벡터**

장소 사진 임베딩의 평균으로 만든 분위기 벡터다. 리뷰에 적히지 않는 공간의 인상(예: "미술관 같은 카페")을 사진으로 찾기 위해 둔다. 분위기 축 점수를 미리 계산해 두어, 발화로 검색할 때는 벡터 연산 없이 정렬만 한다.

- 기본키: `content_id`
- 규모: 컬럼 8개
- 참조하는 테이블: `content_id` → `places` (삭제 시 함께 삭제)

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `content_id` | text | N |  | PK, FK | `places.content_id`를 참조하는 PK이다. `on delete cascade`라 장소가 지워지면 함께 지워진다. |
| `embedding` | vector(768) | N |  |  | 그 장소 사진 벡터들의 평균을 길이 1로 다시 정규화한 값이다. 정규화돼 있어 내적이 곧 코사인 유사도다. |
| `axis_scores` | jsonb | N | `'{}'` |  | 분위기 축 점수를 미리 계산한 값이다. 장소 벡터와 축 벡터의 내적이며 −1~1 범위다. |
| `photo_count` | integer | N |  |  | 평균에 쓴 사진 수다. 1 이상이어야 한다는 제약이 걸려 있다.<br>조건: `(photo_count >= 1)` |
| `model_name` | text | N |  |  | 이 벡터를 만든 모델이다. |
| `anchors_version` | text | N |  |  | `axis_scores`를 계산한 축 정의 판본이다. 모델 이름과 켠 축 문구의 sha256 앞 10자리를 잇는다. |
| `created_at` | timestamptz | N | `now()` |  | 처음 저장된 시각이다. |
| `updated_at` | timestamptz | N | `now()` |  | 마지막 수정 시각이다. `place_mood_vectors_set_updated_at` 트리거가 관리한다. |

인덱스 2개

| 이름 | 정의 |
|---|---|
| place_mood_vectors_embedding_hnsw_idx | `USING hnsw (embedding vector_cosine_ops)` |
| place_mood_vectors_pkey | `UNIQUE USING btree (content_id)` |

### place_preference_tags

**리뷰에서 뽑은 장소별 취향 태그와 언급 수**

Google 리뷰와 네이버 블로그에서 추출한 장소별 취향 태그(예: 사진 찍기 좋은, 산책하기 좋은)이다. 같은 문서에서 같은 태그가 반복돼도 한 번만 세고, 긍정·부정 문서 수를 따로 집계한다.

- 기본키: `content_id`, `preference_code`
- 규모: 컬럼 12개
- 참조하는 테이블: `content_id` → `places` (삭제 시 함께 삭제)
- 참조받는 테이블: `place_preference_evidence`

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `content_id` | text | N |  | PK, FK | `places.content_id`와 같은 장소 식별자다. |
| `preference_code` | text | N |  | PK | 프로그램에서 사용하는 취향 코드다.<br>빈 문자열·공백만 있는 값 불가 |
| `preference_label` | text | N |  |  | 사용자 화면에 표시할 문구다.<br>빈 문자열·공백만 있는 값 불가 |
| `display_rank` | smallint | N |  |  | 장소 안에서 태그를 보여줄 우선순위다.<br>조건: `(display_rank > 0)` |
| `mention_count` | integer | N |  |  | 해당 태그를 언급한 문서 수다. 문서 하나당 최대 1회다. |
| `positive_document_count` | integer | N | `0` |  | 긍정 문맥으로 판정된 문서 수다. |
| `negative_document_count` | integer | N | `0` |  | 부정 문맥으로 판정된 문서 수다. |
| `source_count` | smallint | N | `0` |  | 태그가 발견된 출처 유형 수다. |
| `confidence` | numeric(5,4) | Y |  |  | 기존 규칙이 계산한 태그 신뢰도다.<br>조건: `((confidence IS NULL) OR ((confidence >= (0)) AND (confidence <= (1))))` |
| `extraction_version` | text | N |  |  | 취향 추출 규칙·사전 버전이다. |
| `created_at` | timestamptz | N | `now()` |  | 최초 적재 시각이다. |
| `updated_at` | timestamptz | N | `now()` |  | 마지막 갱신 시각이다. |

여러 컬럼에 걸친 제약조건 1개

| 이름 | 종류 | 내용 |
|---|---|---|
| place_preference_tags_counts_nonnegative | 검사 | 조건: `((mention_count >= 0) AND (positive_document_count >= 0) AND (negative_document_count >= 0) AND (source_count >= 0))` |

인덱스 2개

| 이름 | 정의 |
|---|---|
| place_preference_tags_content_rank_idx | `USING btree (content_id, display_rank)` |
| place_preference_tags_pkey | `UNIQUE USING btree (content_id, preference_code)` |

### place_preference_evidence

**취향 태그마다 보여 줄 대표 후기 문장**

장소 상세 화면에서 취향 태그마다 보여 줄 대표 후기 문장이다. 원문 전체를 저장하지 않고, 장소·태그·판정(긍정/혼합/부정)별로 최대 두 문장만 보관한다.

- 기본키: `content_id`, `preference_code`, polarity, `evidence_rank`
- 규모: 컬럼 13개
- 참조하는 테이블: `content_id`, `preference_code` → `place_preference_tags` (삭제 시 함께 삭제)

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `content_id` | text | N |  | PK, FK | `places`와 연결하는 장소 식별자다. |
| `preference_code` | text | N |  | PK, FK | 연결된 취향 태그 코드다. |
| `polarity` | text | N |  | PK | 문장 판정값이다.<br>허용값: `positive`, `mixed`, `negative` |
| `evidence_rank` | smallint | N |  | PK | 같은 장소·태그·판정 안의 대표 문장 순서다.<br>조건: `((evidence_rank >= 1) AND (evidence_rank <= 2))` |
| `document_id` | text | N |  |  | 후기·게시글 단위 식별자다. |
| `source_evidence_id` | text | N |  |  | 전처리 결과의 근거 문장 식별자다. |
| `evidence_text` | text | N |  |  | 사용자에게 보여 줄 전처리된 후기 문장이다.<br>빈 문자열·공백만 있는 값 불가 |
| `source_type` | text | N |  |  | 근거 출처 유형이다.<br>빈 문자열·공백만 있는 값 불가 |
| `source_url` | text | Y |  |  | 원문으로 이동하는 링크다. |
| `match_strength` | smallint | N |  |  | 태그 사전과 문장의 매칭 강도다.<br>조건: `(match_strength >= 0)` |
| `extraction_version` | text | N |  |  | 추출 규칙·사전 버전이다. |
| `created_at` | timestamptz | N | `now()` |  | 최초 적재 시각이다. |
| `updated_at` | timestamptz | N | `now()` |  | 마지막 갱신 시각이다. |

인덱스 2개

| 이름 | 정의 |
|---|---|
| place_preference_evidence_content_tag_idx | `USING btree (content_id, preference_code, polarity, evidence_rank)` |
| place_preference_evidence_pkey | `UNIQUE USING btree (content_id, preference_code, polarity, evidence_rank)` |

## 대화 세션

session_id 값으로 이어진다. DB에 FK 제약은 없다

### agent_states

**대화 세션 하나의 현재 상태**

대화 세션 하나의 현재 상태다. 사용자 발화에서 추출한 조건, 날씨 같은 외부 데이터, 최근 대화 턴, 되묻기 상태를 담는다. 서버가 상태를 통째로 읽고 통째로 다시 쓴다. 대화 목록에 보여 줄 제목과 위치도 여기에 둔다.

- 기본키: `session_id`
- 규모: 컬럼 18개
- 값으로 이어짐: `user_id` → `auth.users.id` (FK 제약 없음)

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `session_id` | text | N |  | PK | 세션 식별자. PK이다. 생성 시각을 앞에 둬 문자열 정렬만으로 시간순이 된다.<br>빈 문자열·공백만 있는 값 불가 |
| `user_conditions` | jsonb | N | `'{}'` |  | 사용자 발화에서 추출한 검색 조건(지역, 동행, 예산, 시간 등)을 담는 JSON 객체다.<br>JSON 객체만 허용 |
| `api_context` | jsonb | N | `'{}'` |  | 날씨처럼 외부 API로 받은 배경 데이터를 담는 JSON 객체다. 조건 변경이 아니라서 조건 버전을 올리지 않는다. 기기 GPS 좌표는 저장 직전에 빼서 DB에 남기지 않는다.<br>JSON 객체만 허용 |
| `condition_version` | integer | N | `0` |  | 조건이 몇 번 바뀌었는지 세는 카운터다. 0 이상이어야 한다.<br>조건: `(condition_version >= 0)` |
| `last_run_id` | text | Y |  |  | 이 세션에서 마지막으로 처리한 요청의 run_id이다. |
| `last_intent` | text | Y |  |  | 마지막으로 분류된 대화 의도다(예: `RECOMMEND`, `SCHEDULE`). |
| `status` | text | N | `'active'` |  | 세션 상태다. `active` 또는 `expired`만 허용된다. 만료 판정은 조회 시점에만 일어나는 lazy 방식이라, 실제로 30분간 활동이 없어도 이 컬럼 값이 즉시 `expired`로 바뀌진 않는다.<br>허용값: `active`, `expired` |
| `created_at` | timestamptz | N | `now()` |  | 세션이 처음 생성된 시각이다. |
| `updated_at` | timestamptz | N | `now()` |  | 조건 변경 등으로 상태가 갱신된 시각이다. 활동 시각만 바뀌는 경우가 있어 자동 갱신 트리거 없이 서버가 관리한다. |
| `last_active_at` | timestamptz | N | `now()` |  | 세션이 마지막으로 활동한 시각이다. 30분 세션 만료 판정과 만료 세션 정리의 기준이다. |
| `pending_clarification` | text | Y |  |  | 직전 턴이 되묻기로 끝났다면 그 사유 코드다(예: `location_required`). |
| `ignore_operating_hours_until` | timestamptz | Y |  |  | "운영 중이 아닌 곳도 볼게요"를 선택하면, 이 시각까지는 매 턴 다시 묻지 않고 폐점 후보도 포함한다. |
| `user_id` | uuid | Y |  | fk | 대화를 시작한 계정 ID이다. 비어 있을 때만 채우고 덮어쓰지 않는다. 오래된 게스트 계정을 정리할 때 대화 기록 삭제가 막히거나 함께 지워지지 않도록 FK는 걸지 않았다. |
| `pending_info_context` | jsonb | Y |  |  | 장소 정보를 묻는 질문에서 장소 후보를 되물었을 때, 원래 질문의 문맥(질문 유형, 장소 문맥, 방문 시각 등)을 보관한다. |
| `recent_turns` | jsonb | N | `'[]'` |  | 최근 완료된 대화 턴 최대 5개를 시간순으로 저장한다. 각 원소는 `user_input`, `intent`, `question_type`, `place_names`, `offered_action`, `at`으로 구성된다. |
| `situation_state` | jsonb | Y |  |  | 상황형 대화에서만 쓰는 단기 상태다. `current_situation`, `recent_constraints`, `rejected_actions`, `pending_offer`를 담는다. |
| `title` | text | Y |  |  | 대화 목록에 보여 줄 제목이다. 첫 턴의 사용자 발화로 채우고, 값이 있으면 덮어쓰지 않는다. 사용자가 이름을 바꾸면 그 값이 남는다. |
| `location` | text | Y |  |  | 대화 목록에서 날짜 옆에 보여 줄 위치다. 처음 잡힌 검색 중심 지역으로 채우고, 대화 중 지역을 옮겨도 덮어쓰지 않는다. |

인덱스 3개

| 이름 | 정의 |
|---|---|
| agent_states_pkey | `UNIQUE USING btree (session_id)` |
| agent_states_user_id_last_active_at_idx | `USING btree (user_id, last_active_at)` |
| agent_states_user_recent_idx | `USING btree (user_id, last_active_at DESC) WHERE (user_id IS NOT NULL)` |

### recommendation_histories

**세션에서 추천·거절·폐점 제외한 장소 이력**

세션에서 보여 준 장소, 사용자가 거절한 장소, 폐점으로 걸러낸 장소를 따로 기록한다. 다음 추천에서 같은 장소를 반복하지 않고, "첫 번째 곳" 같은 지시어를 실제로 보여 준 장소로 해석하는 데 쓴다.

- 기본키: `session_id`
- 규모: 컬럼 6개
- 값으로 이어짐: `session_id` → `agent_states.session_id` (FK 제약 없음)<br>`user_id` → `auth.users.id` (FK 제약 없음)

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `session_id` | text | N |  | PK, fk | 세션 식별자. PK이며 `agent_states.session_id`와 같은 값 체계를 쓴다.<br>빈 문자열·공백만 있는 값 불가 |
| `recommended` | jsonb | N | `'[]'` |  | 사용자에게 보여 준 장소 이력이다.<br>JSON 배열만 허용 |
| `rejected` | jsonb | N | `'[]'` |  | 사용자가 명시적으로 거절한 장소 이력이다.<br>JSON 배열만 허용 |
| `updated_at` | timestamptz | N | `now()` |  | 이력이 마지막으로 갱신된(항목이 추가된) 시각이다. |
| `closed_excluded` | jsonb | N | `'[]'` |  | 폐점으로 판정돼 후보에서 걸러낸 장소 이력이다. 보여 준 장소(`recommended`)와 따로 둬서, "첫 번째 곳"이 실제로 보여 주지 않은 장소를 가리키지 않게 한다. 영업 여부는 시점에 따라 바뀌므로 추천 이력을 비울 때 함께 비운다.<br>JSON 배열만 허용 |
| `user_id` | uuid | Y |  | fk | `agent_states.user_id`와 동일한 규칙(비어 있을 때만 채우고 덮어쓰지 않음, FK 없음). |

인덱스 1개

| 이름 | 정의 |
|---|---|
| recommendation_histories_pkey | `UNIQUE USING btree (session_id)` |

### condition_change_logs

**대화 중 조건이 바뀐 기록(변경 한 건당 한 행)**

대화 중 검색 조건이 바뀔 때마다 남는 변경 기록이다. 새 행만 쌓이고 수정·삭제하지 않는다. 조건이 언제 어떻게 바뀌었는지 되짚어 추천 결과를 디버깅하는 데 쓴다.

- 기본키: `id`
- 규모: 컬럼 10개
- 값으로 이어짐: `session_id` → `agent_states.session_id` (FK 제약 없음)

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `id` | bigint | N | `자동 증가` | PK | 행 고유 식별자. PK. 생성 순서를 그대로 반영한다. |
| `session_id` | text | N |  | fk | 변경이 발생한 세션. `agent_states.session_id`와 같은 값 체계를 쓴다.<br>빈 문자열·공백만 있는 값 불가 |
| `run_id` | text | N |  |  | 변경이 발생한 요청의 run_id.<br>빈 문자열·공백만 있는 값 불가 |
| `seq` | integer | N |  |  | 같은 run_id 안에서 여러 변경이 한 번에 들어올 때의 순서 번호. |
| `op` | text | N |  |  | 변경 방식. `Add`/`Update`/`Remove`/`Reset` 중 하나(자유 문자열이며 DB 레벨 CHECK 제약은 없다).<br>빈 문자열·공백만 있는 값 불가 |
| `field` | text | Y |  |  | 바뀐 조건 필드 이름이다. 조건 전체나 일부를 초기화한 경우에는 `null`이다. |
| `before_value` | jsonb | Y |  |  | 변경 전 값. 타입은 필드마다 다르다(문자열, 배열 등 — `Any`). |
| `after_value` | jsonb | Y |  |  | 변경 후 값. |
| `reset_scope` | text | Y |  |  | `Reset` 작업일 때만 채워지는 초기화 범위(예: `soft`/`history`/`full`, session.py의 3가지 초기화 종류). |
| `applied_at` | timestamptz | N | `now()` |  | 이 변경이 실제로 적용된 시각. |

인덱스 2개

| 이름 | 정의 |
|---|---|
| condition_change_logs_pkey | `UNIQUE USING btree (id)` |
| condition_change_logs_session_id_id_idx | `USING btree (session_id, id)` |

### trace_records

**요청 실행 단계별 지연시간·버전·지표 기록**

대화 한 턴을 처리하는 실행 단계(발화 해석, 외부 API 조회, 점수 계산 등)마다 한 행을 남기는 LLMOps 기록이다. 프롬프트·점수 버전, 지연시간, 토큰 사용량, 품질 지표를 함께 저장해 버전별 성능을 비교한다.

- 기본키: `id`
- 규모: 컬럼 13개
- 값으로 이어짐: `session_id` → `agent_states.session_id` (FK 제약 없음)

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `id` | bigint | N | `자동 증가` | PK | 행 고유 식별자. PK. |
| `session_id` | text | N |  | fk | 이 실행이 속한 세션.<br>빈 문자열·공백만 있는 값 불가 |
| `run_id` | text | N |  |  | 이 실행이 속한 요청(턴)의 run_id.<br>빈 문자열·공백만 있는 값 불가 |
| `trace_id` | text | N |  |  | 이 실행 단계의 고유 식별자다. 기록할 때 서버가 발급한다.<br>빈 문자열·공백만 있는 값 불가 |
| `step` | text | N |  |  | 실행 단계 이름. 값 집합이 고정돼 있지 않고 호출자가 자유롭게 정한다(예: `llm_interpret`, `tool_fetch`, `scoring`).<br>빈 문자열·공백만 있는 값 불가 |
| `prompt_version` | text | Y |  |  | 이 단계가 사용한 프롬프트 슬롯 버전(예: `router.classify@1`). LLM을 호출하지 않는 단계는 `null`. |
| `scoring_version` | text | Y |  |  | 이 단계가 사용한 점수 계산 로직 버전. Scoring 단계가 아니면 `null`. |
| `variant_id` | text | Y |  |  | A/B 실험 실험군 식별자. 현재 실험 자체가 없어 항상 `null`이다(당장 쓰지 않는 기능을 미리 만들지 않는다는 원칙 — YAGNI). |
| `latency_ms` | integer | Y |  |  | 이 단계 소요 시간(밀리초). 0 이상이어야 한다.<br>조건: `((latency_ms IS NULL) OR (latency_ms >= 0))` |
| `token_usage` | integer | Y |  |  | 이 단계에서 사용한 토큰 수. 0 이상이어야 한다. LLM을 호출하지 않는 단계는 `null`.<br>조건: `((token_usage IS NULL) OR (token_usage >= 0))` |
| `error_type` | text | Y |  |  | 이 단계에서 발생한 오류 종류(예: `timeout`, `no_data`). 정상 완료면 `null`. |
| `recorded_at` | timestamptz | N | `now()` |  | 이 기록이 저장된 시각. |
| `metrics` | jsonb | Y |  |  | 시간 준수 판정, 사유별 제외 개수 같은 단계별 품질 지표 JSON이다. 판정·개수만 담고 사용자 텍스트는 담지 않는다. 지표를 보내지 않는 단계는 `null`이다. |

인덱스 2개

| 이름 | 정의 |
|---|---|
| trace_records_pkey | `UNIQUE USING btree (id)` |
| trace_records_session_id_id_idx | `USING btree (session_id, id)` |

### response_feedback

**답변에 누른 좋아요·싫어요와 사유**

답변 하나에 사용자가 누른 좋아요·싫어요와 사유를 담는다. 싫어요에는 사유 코드와 짧은 코멘트를 남길 수 있고, 어떤 질문과 답변에 대한 반응인지 함께 저장한다.

- 기본키: `id`
- 규모: 컬럼 10개
- 값으로 이어짐: `session_id` → `agent_states.session_id` (FK 제약 없음)

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `id` | bigint | N | `자동 증가` | PK | 행 고유 식별자. PK. |
| `session_id` | text | N |  | fk | 반응이 발생한 세션.<br>빈 문자열·공백만 있는 값 불가 |
| `run_id` | text | N |  |  | 반응이 달린 응답의 run_id.<br>빈 문자열·공백만 있는 값 불가 |
| `rating` | text | N |  |  | 반응 값. `like` 또는 `dislike`만 허용(DB CHECK 제약). 화면 버튼이 만드는 고정값이라 `step` 등과 달리 검증한다.<br>허용값: `like`, `dislike` |
| `recorded_at` | timestamptz | N | `now()` |  | 이 반응이 기록된 시각(UTC로 저장). |
| `user_input` | text | Y |  |  | 피드백을 남긴 턴의 사용자 발화 원문. 피드백 남긴 턴에 한해서만 저장하며(대화 전체 로그 아님), 프론트가 텍스트를 못 찾거나 안 보내면 `null`. |
| `assistant_message` | text | Y |  |  | 피드백을 남긴 턴의 챗봇 응답 원문. `user_input`과 동일한 저장 범위·이유. |
| `intent` | text | Y |  |  | 피드백을 남긴 답변의 대화 의도다(예: `RECOMMEND`, `INFO`). |
| `comment` | text | Y |  |  | "싫어요" 클릭 시 사용자가 선택적으로 남기는 짧은 자유 사유(500자 이하 CHECK 제약). `like`에는 입력창이 없어 사실상 dislike 전용이지만, 스키마에서 rating으로 강제하지는 않는다.<br>조건: `((comment IS NULL) OR (char_length(comment) <= 500))` |
| `reason_code` | text | Y |  |  | 개선 집계용 표준 싫어요 사유. 7개 값 중 하나만 허용(DB CHECK 제약): `intent_mismatch`/`clarification_unhelpful`/`context_not_preserved`/`location_misunderstood`/`conditions_not_applied`/`recommendation_not_suitable`/`other`. `like` 행이나 사유를 안 고른 `dislike` 행은 `null`.<br>허용값: `intent_mismatch`, `clarification_unhelpful`, `context_not_preserved`, `location_misunderstood`, `conditions_not_applied`, `recommendation_not_suitable`, `other` |

인덱스 4개

| 이름 | 정의 |
|---|---|
| response_feedback_dislike_reason_recorded_idx | `USING btree (reason_code, recorded_at DESC) WHERE (rating = 'dislike'::text)` |
| response_feedback_pkey | `UNIQUE USING btree (id)` |
| response_feedback_run_id_idx | `USING btree (run_id)` |
| response_feedback_session_id_id_idx | `USING btree (session_id, id)` |

### session_messages

**화면에 나갔던 답변을 턴 단위로 그대로 보관**

한 세션에서 화면에 나갔던 응답을 턴 단위로 그대로 보관한다. 지난 대화를 다시 열었을 때 화면을 그대로 복원하는 데 쓴다. 새 행만 쌓인다.

- 기본키: `id`
- 규모: 컬럼 7개
- 값으로 이어짐: `session_id` → `agent_states.session_id` (FK 제약 없음)<br>`user_id` → `auth.users.id` (FK 제약 없음)

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `id` | bigint | N | `자동 증가` | PK | PK. 조회·정렬 기준이다(시각이 아니라 이 값으로 정렬한다). |
| `session_id` | text | N |  | fk | 세션 식별자. `agent_states.session_id`와 같은 값 체계다. 빈 문자열 금지 제약이 걸려 있다.<br>빈 문자열·공백만 있는 값 불가 |
| `run_id` | text | Y |  |  | 그 턴의 run_id. 같은 턴의 다른 기록(`trace_records`, `recommendation_histories`)과 잇는 열쇠다. 응답이 run_id 없이 끝나는 경로가 있어 not null이 아니다. |
| `user_id` | uuid | Y |  | fk | `agent_states.user_id`와 같은 규칙. |
| `user_input` | text | Y |  |  | 그 턴의 사용자 원문 발화. `payload` 안에도 들어 있지만 밖으로 꺼내 두었다 — 목록을 훑을 때 `payload` 전체를 열지 않으려는 것이다. |
| `payload` | jsonb | N |  |  | 화면에 보낸 응답 전체를 직렬화한 JSON이다. DB는 내용을 해석하지 않고 그대로 보관한다.<br>JSON 객체만 허용 |
| `recorded_at` | timestamptz | N | `now()` |  | 기록된 시각. |

인덱스 2개

| 이름 | 정의 |
|---|---|
| session_messages_pkey | `UNIQUE USING btree (id)` |
| session_messages_session_id_id_idx | `USING btree (session_id, id)` |

### saved_place_lists

**세션에서 담아 둔 장소 보관함**

세션에서 사용자가 담아 둔 장소 보관함이다. 담은 순서를 유지하며, 일정을 짤 때 장소가 너무 많으면 이 순서로 남길 곳을 정한다.

- 기본키: `session_id`
- 규모: 컬럼 4개
- 값으로 이어짐: `session_id` → `agent_states.session_id` (FK 제약 없음)<br>`user_id` → `auth.users.id` (FK 제약 없음)

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `session_id` | text | N |  | PK, fk | 세션 식별자. PK이며 `agent_states.session_id`와 같은 값 체계다. 빈 문자열 금지 제약이 걸려 있다.<br>빈 문자열·공백만 있는 값 불가 |
| `user_id` | text | Y |  | fk | 보관함을 만든 계정 ID이다. 세션 단위 테이블이라 세션이 만료되면 행이 정리되므로 FK를 걸지 않았다. |
| `items` | jsonb | N | `'[]'` |  | 담은 장소 목록이다. 담은 순서(오래된 것이 앞)를 유지한다.<br>JSON 배열만 허용 |
| `updated_at` | timestamptz | N | `now()` |  | 보관함이 마지막으로 바뀐 시각. |

인덱스 1개

| 이름 | 정의 |
|---|---|
| saved_place_lists_pkey | `UNIQUE USING btree (session_id)` |

## 사용자

로그인 계정(auth.users)에 FK로 묶여 계정 삭제 시 함께 지워진다

### user_preferences

**계정별 취향 설정**

계정별 취향 설정이다. 한 사용자당 한 행이며, 사용자가 고른 순서대로 화면에 보여 준다.

- 기본키: `user_id`
- 규모: 컬럼 3개
- 참조하는 테이블: `user_id` → `auth.users` (삭제 시 함께 삭제)

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `user_id` | uuid | N |  | PK, FK | 소유 계정이다. `auth.users(id)`에 FK가 걸려 있어 계정을 지우면 함께 지워진다. |
| `items` | jsonb | N | `'[]'` |  | 취향 설정 배열이다. 사용자가 고른 순서대로 화면에 보여 준다.<br>JSON 배열만 허용 |
| `updated_at` | timestamptz | N | `now()` |  | 취향이 마지막으로 바뀐 시각. |

인덱스 1개

| 이름 | 정의 |
|---|---|
| user_preferences_pkey | `UNIQUE USING btree (user_id)` |

### user_favorites

**계정별 즐겨찾기 장소**

위치 설정 화면에서 출발지로 고르는 계정별 즐겨찾기 장소다(예: "회사"라고 이름 붙인 역삼역). 한 사용자당 한 행이다.

- 기본키: `user_id`
- 규모: 컬럼 3개
- 참조하는 테이블: `user_id` → `auth.users` (삭제 시 함께 삭제)

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `user_id` | uuid | N |  | PK, FK | 소유 계정이다. `auth.users(id)`에 FK가 걸려 있어 계정을 지우면 함께 지워진다. |
| `items` | jsonb | N | `'[]'` |  | 즐겨찾기 장소 배열이다. 담은 순서를 유지한다.<br>JSON 배열만 허용 |
| `updated_at` | timestamptz | N | `now()` |  | 즐겨찾기가 마지막으로 바뀐 시각. |

인덱스 1개

| 이름 | 정의 |
|---|---|
| user_favorites_pkey | `UNIQUE USING btree (user_id)` |

### saved_schedules

**사용자가 쓰기로 고른 일정을 계정에 보관**

사용자가 "이 일정을 쓰겠다"고 고른 일정을 계정에 보관한다. 한 사용자가 여러 일정을 가질 수 있고, 일정 내용은 JSON으로 통째로 저장한다.

- 기본키: `id`
- 규모: 컬럼 8개
- 참조하는 테이블: `user_id` → `auth.users` (삭제 시 함께 삭제)
- 값으로 이어짐: `session_id` → `agent_states.session_id` (FK 제약 없음)

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `id` | uuid | N | `gen_random_uuid()` | PK | 일정 ID이다. DB 기본값으로 서버가 만든다. |
| `user_id` | uuid | N |  | FK | 일정 소유 계정이다. `auth.users(id)`에 FK가 걸려 있어 계정을 지우면 일정도 함께 지워진다. |
| `session_id` | text | Y |  | fk | 출처 표시. 이 일정이 나온 대화다. |
| `run_id` | text | Y |  |  | 출처 표시. 이 일정을 만든 실행이다. `(user_id, run_id)`에 부분 유니크 인덱스가 걸려 있어(run_id가 null이 아닐 때만) 같은 실행 결과를 두 번 저장하면 멱등하게 처리된다. |
| `title` | text | N |  |  | 목록에 보여줄 이름. 빈 문자열 금지 제약이 걸려 있다. `payload` 안의 `route_summary`는 LLM이 쓴 문장이고 이것은 사용자의 것이다.<br>빈 문자열·공백만 있는 값 불가 |
| `payload` | jsonb | N |  |  | 일정 결과 전체를 직렬화한 JSON이다. DB는 내용을 해석하지 않고 그대로 보관한다.<br>JSON 객체만 허용 |
| `created_at` | timestamptz | N | `now()` |  | 저장한 시각. |
| `updated_at` | timestamptz | N | `now()` |  | 마지막으로 고친 시각. |

인덱스 3개

| 이름 | 정의 |
|---|---|
| saved_schedules_pkey | `UNIQUE USING btree (id)` |
| saved_schedules_user_created_idx | `USING btree (user_id, created_at DESC)` |
| saved_schedules_user_run_idx | `UNIQUE USING btree (user_id, run_id) WHERE (run_id IS NOT NULL)` |

## 독립 테이블

다른 테이블과 FK가 없는 기준값·공공데이터

### place_mood_axes

**분위기 축(예: 차분함) 방향 벡터와 기준 문장**

분위기 축(예: 조용함↔북적임, 전통↔현대)의 방향 벡터와 기준 문장이다. 사용자가 올린 사진의 축 점수를 검색 시점에 계산할 때 쓴다. 정의된 축 중 켜진 축만 순위에 반영한다.

- 기본키: `name`
- 규모: 컬럼 9개

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `name` | text | N |  | PK | 축 이름이다. PK이다. |
| `embedding` | vector(768) | N |  |  | 축 방향 벡터다. 사진의 축 점수는 사진 벡터와 이 벡터의 내적이다. |
| `enabled` | boolean | N | `false` |  | 순위 계산에 쓰는 축인지 여부다. |
| `positive_text` | text | N |  |  | 축의 한쪽 끝(점수가 높은 쪽)을 설명하는 기준 문장이다. |
| `negative_text` | text | N |  |  | 축의 반대쪽 끝(점수가 낮은 쪽)을 설명하는 기준 문장이다. |
| `positive_label` | text | Y |  |  | 점수가 높은 쪽 끝의 짧은 이름이다. 비어 있을 수 있다. |
| `negative_label` | text | Y |  |  | 점수가 낮은 쪽 끝의 짧은 이름이다. 비어 있을 수 있다. |
| `anchors_version` | text | N |  |  | 축 정의 판본이다. `place_mood_vectors.anchors_version`과 같아야 한다 — 다르면 장소 점수와 축 벡터가 서로 다른 정의에서 나온 것이다. |
| `updated_at` | timestamptz | N | `now()` |  | 마지막 갱신 시각이다. |

인덱스 1개

| 이름 | 정의 |
|---|---|
| place_mood_axes_pkey | `UNIQUE USING btree (name)` |

### place_mood_center

**사진 검색에서 빼는 전체 평균 벡터(한 행)**

사진 검색에서 빼는 전체 장소의 평균 벡터다. 사진 유사도는 "무슨 장면인가"라는 큰 신호에 분위기 차이가 묻히기 쉬워, 전체 평균을 빼서 분위기 차이를 드러낸다. 매 요청마다 평균을 구하면 약 1.3초가 걸려 한 행으로 저장해 둔다.

- 기본키: `id`
- 규모: 컬럼 4개

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `id` | smallint | N | `1` | PK | 항상 1이다. 여러 벌을 두면 어느 것으로 검색했는지 알 수 없어 한 행만 둔다.<br>조건: `(id = 1)` |
| `embedding` | vector(768) | N |  |  | `place_mood_vectors` 전체의 평균 벡터다. |
| `place_count` | integer | N |  |  | 평균을 낸 장소 수다. 실제 장소 수와 어긋나면 적재 후 갱신을 빠뜨린 것이다. |
| `updated_at` | timestamptz | N | `now()` |  | 평균 벡터를 마지막으로 갱신한 시각이다. |

인덱스 1개

| 이름 | 정의 |
|---|---|
| place_mood_center_pkey | `UNIQUE USING btree (id)` |

### municipal_parking_lots

**서울시 공영주차장 주소·좌표 카탈로그**

서울시 공영주차장 실시간 API의 주차장 코드별 주소와 좌표를 저장한 카탈로그다. 실시간 API가 좌표를 주지 않아 주소를 한 번 좌표로 바꿔 저장하고, 빈자리 수는 질문할 때마다 API에서 새로 받는다.

- 기본키: `parking_code`
- 규모: 컬럼 9개

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `parking_code` | text | N |  | PK | 서울시 `GetParkingInfo`의 주차장 식별 코드(`PKLT_CD`)이다. PK이며 동기화 upsert 기준이다. |
| `name` | text | N |  |  | 주차장 이름이다. |
| `address` | text | Y |  |  | 주차장 주소다. API 원문에서 확보하거나 동기화 과정에서 보강한다. |
| `district` | text | Y |  |  | 주차장이 속한 자치구명이다. |
| `latitude` | float8 | Y |  |  | 한 번 지오코딩해 저장한 위도(WGS84)이다. |
| `longitude` | float8 | Y |  |  | 한 번 지오코딩해 저장한 경도(WGS84)이다. |
| `capacity` | integer | Y |  |  | 주차장 총 주차 가능 대수다. 정적 카탈로그 값이라 실시간 잔여 대수와 다르다. |
| `paid` | boolean | Y |  |  | 유료 여부다. `true`는 유료, `false`는 무료, `NULL`은 정보 미제공이다. |
| `updated_at` | timestamptz | N | `now()` |  | 카탈로그 행이 마지막으로 동기화된 시각이다. 기본값은 `now()`이다. |

인덱스 3개

| 이름 | 정의 |
|---|---|
| municipal_parking_lots_coordinates_idx | `USING btree (latitude, longitude) WHERE ((latitude IS NOT NULL) AND (longitude IS NOT NULL))` |
| municipal_parking_lots_district_idx | `USING btree (district)` |
| municipal_parking_lots_pkey | `UNIQUE USING btree (parking_code)` |

### public_toilets

**서울시 공중화장실 위치 전량**

서울시 공중화장실 위치 API의 전체 데이터를 저장한다. API가 지역·좌표로 거를 수 없어 매번 전체를 돌려주므로, 하루 한 번 적재해 두고 가까운 화장실을 거리순으로 찾는다.

- 기본키: `toilet_id`
- 규모: 컬럼 17개

| 컬럼 | 타입 | NULL | 기본값 | 키 | 설명 |
|---|---|---|---|---|---|
| `toilet_id` | text | N |  | PK | 원본 `OBJECTID`이다. 원본이 `283814.0`처럼 실수로 주므로 소수점을 떼어 저장한다. PK이며 동기화 upsert 기준이다. |
| `name` | text | Y |  |  | 건물·장소명(`CONTS_NAME`)이다. 비어 있으면 `공중화장실`로 채운다. |
| `address_new` | text | Y |  |  | 도로명주소(`ADDR_NEW`)이다. |
| `address_old` | text | Y |  |  | 지번주소(`ADDR_OLD`)이다. |
| `latitude` | float8 | N |  |  | 위도(WGS84, 원본 `COORD_Y`)이다. |
| `longitude` | float8 | N |  |  | 경도(WGS84, 원본 `COORD_X`)이다. |
| `district` | text | Y |  |  | 자치구명(`GU_NAME`)이다. |
| `tel` | text | Y |  |  | 관리 연락처(`TEL_NO`)이다. |
| `open_type` | text | Y |  |  | 개방 유형(`VALUE_01`)이다. `공공개방`과 `민간개방`이 있다. 파이프 구분 원문을 그대로 둔다. |
| `open_hours_raw` | text | Y |  |  | 개방시간 원문(`VALUE_02`)이다. 정규화하지 않고 그대로 보관한다. |
| `restroom_status` | text | Y |  |  | 화장실 현황(`VALUE_04`)이다. 개수가 아니라 남녀 유무만 알려준다. |
| `accessible_status` | text | Y |  |  | 장애인화장실 현황(`VALUE_05`)이다. 전체의 52.7%만 채워져 있다. |
| `amenities` | text | Y |  |  | 부대설비(`VALUE_06`)이다. |
| `safety_signs` | text | Y |  |  | 안전 설비·안내표지(`VALUE_07`)이다. |
| `location_type` | text | Y |  |  | 소재지 용도(`VALUE_08`)이다. |
| `manager` | text | Y |  |  | 관리주체(`VALUE_09`)이다. |
| `updated_at` | timestamptz | N | `now()` |  | 행이 마지막으로 동기화된 시각이다. 기본값은 `now()`이다. |

인덱스 3개

| 이름 | 정의 |
|---|---|
| public_toilets_coordinates_idx | `USING btree (latitude, longitude)` |
| public_toilets_district_idx | `USING btree (district)` |
| public_toilets_pkey | `UNIQUE USING btree (toilet_id)` |
