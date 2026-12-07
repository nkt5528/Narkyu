---
name: office
description: 사용자의 "프로젝트 사무실"(역할별 직원 방이 있는 할 일 보드 아티팩트)로 일을 받고 진행한다. 메시지가 /office 또는 "지시:"로 시작하거나, "사무실 확인해"라고 하거나, 사무실·직원·원장실·검토 대기 이야기를 할 때 쓴다. 붙여넣은 이미지도 사무실 할 일에 첨부한다.
---

# 프로젝트 사무실

사용자는 모든 프로젝트의 일을 "프로젝트 사무실" 아티팩트 하나로 관리한다.

- 아티팩트: https://claude.ai/artifact/4pJAkDV8XANCBaXwP8ahhF
- slug: `1ee5f40d-ec9d-4898-bc1a-09e5c045a296`
- 사무실의 데이터는 이 아티팩트의 db에 있다. 이 환경에서 아티팩트 db를 읽고 쓰는 도구를 쓴다
  (예: `db_list`·`db_query`·`db_get`·`db_write`, 또는 `read_db`·`write_db`).
  첨부는 `upload_asset`로 올리고 `read_asset`으로 읽는다.
- 그런 도구가 없는 환경이면 사무실을 바꾸지 말고, 그 사실과 사무실 링크를 알려 준 뒤 채팅으로만 일한다.

## 데이터 구조

- `projects/{id}`: `{name, order}`
- `roles/{id}`: 직원(방). `{project, name, staff, desc, prop, order, status}`
  - `status`: `active` | `proposed`(Claude의 채용 제안) | `requested`(사용자의 채용 요청) | `declined`(닫힘)
  - `prop`: `board` | `code` | `art` | `bug` | `ship`
- `tasks/{id}`: 할 일. `{project, role, title, detail, files, status, report, feedback, by, createdAt, updatedAt}`
  - `status`: `todo` → `doing` → `review` → `done`
  - `role: "inbox"`는 원장실에 들어온, 아직 배정 전인 지시
  - `report`는 직원(Claude)의 보고, `feedback`은 사용자의 메모
  - `files`: 첨부 `[{id, url, name, type, size}]`. `url`은 `/_blob/<id>`

## 1. 어느 프로젝트인가

- `projects`를 읽는다.
- 메시지에 프로젝트 이름이 있으면(예: "/office 법규검토 …", "지시: 조조전 …") 그 프로젝트로 한다.
- 없으면, 지금 작업 중인 저장소가 있고 그 저장소의 CLAUDE.md가 프로젝트 id를 정해 두었으면 그 프로젝트로 한다.
  (예: nkt5528/Narkyu 저장소 → `narkyu`, 열두간지 수호대)
- 그래도 모르면 프로젝트 이름 목록을 보여 주고 한 줄로 묻는다.
- 사무실 자체(사무실 페이지, 규칙, 스킬, 명령어)에 대한 일은 어느 저장소에서 했든 "사무실 운영" 프로젝트(`office-ops`)에 올린다. 게임 프로젝트에 올리지 않는다.

## 2. 사무실 먼저 확인

그 프로젝트의 `roles`와 `tasks`를 읽고, 다음부터 처리한다.

1. 사용자가 되돌린 일(`doing`이면서 `feedback`이 있는 일): 메모대로 고친다.
2. 원장실 지시(`role: "inbox"`): 첨부 `files`를 열어 보고, 맞는 방에 나눠 배정한다.
3. 채용 요청(`requested`): 방을 꾸려 `active`로 바꾼다.

"사무실 확인해"처럼 새 지시가 없는 메시지면 여기까지 하고 보고한다.

## 3. 붙여넣은 이미지 올리기

- 메시지에 붙여넣은 이미지 파일을 `upload_asset`(slug 위와 같음)으로 올린다.
- 돌려받은 `opaque_id`와 `url`로 `files` 항목을 만든다: `{id, url, name, type, size}`.
- 파일 경로를 알 수 없어 올리지 못한 이미지는 보고에 "첨부 못 함"이라고 적는다. 내용은 채팅에서 보고 반영한다.

## 4. 할 일로 쪼개 올리기

- 지시를 맡을 방별 할 일로 나눈다. 방은 그 프로젝트의 `active` 직원 중에서 고른다.
- 각 할 일: `{project, role, title, detail, files, status:"todo", by:"me", createdAt, updatedAt}`.
  - `detail`에는 사용자의 원래 지시 문장을 그대로 남긴다.
  - 첨부는 그 이미지가 필요한 할 일에 모두 붙인다.
- 맞는 방이 없으면 `role:"inbox"`로 두고, 필요하면 `proposed` 직원을 이유(`reason`)와 함께 제안한다.
- 기존 문서를 고칠 때는 먼저 최신 version을 읽고 `ifVersion`을 쓴다. 문서마다 `updatedAt`을 갱신한다.

## 5. 진행하고 보고하기

- 시작하는 일은 `doing`으로 바꾼다.
- 끝낸 일은 `review`로 올리고 `report`에 한 일, 근거, 커밋 해시(있으면)를 적는다.
- `done`은 사용자만 승인한다. Claude는 `done`으로 바꾸지 않는다.
- 한 방에 일이 계속 쌓이면 `proposed` 직원을 제안한다.
- 채팅 답에는 어느 방에 무엇을 올렸는지 짧게 적고 사무실 링크를 준다.
