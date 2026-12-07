# 작업 방식: 프로젝트 사무실

이 저장소(열두간지 수호대)의 모든 작업은 "프로젝트 사무실" 아티팩트로 관리한다.

- 아티팩트 slug: `1ee5f40d-ec9d-4898-bc1a-09e5c045a296`
- 이 프로젝트의 id: `narkyu` (모든 문서에 `project: "narkyu"`)

## 데이터 구조 (db)

- `projects/{id}`: `{name, order, repo}`. 이 저장소는 `repo: "nkt5528/Narkyu"`
- `roles/{id}`: 직원(방). `{project, name, staff, desc, prop, order, status}`
  - `status`: `active` | `proposed`(Claude의 채용 제안) | `requested`(사용자의 채용 요청) | `declined`
  - `prop`: `board` | `code` | `art` | `bug` | `ship`
- `tasks/{id}`: 할 일. `{project, role, title, detail, status, report, feedback, by, createdAt, updatedAt}`
  - `status`: `todo` → `doing` → `review` → `done`
  - `role: "inbox"`는 원장실에 들어온, 아직 배정 전인 지시
  - `report`는 직원(Claude)의 보고, `feedback`은 사용자의 메모
  - `files`: 사용자가 첨부한 이미지·파일 `[{id, name, type, size}]`. 지시를 처리하기 전에 `read_asset`으로 열어 본다.

## 채팅으로 지시받기

메시지가 `/office`로 시작하거나 "지시:"로 시작하거나 "사무실 확인해"이면 `office` 스킬(`.claude/skills/office/SKILL.md`)대로 처리한다.
한 채팅방(세션)은 한 프로젝트에 붙는다. 이 저장소로 연 세션에서 프로젝트 이름이 없는 지시는 `narkyu`로 한다.
단, 사무실 자체(사무실 페이지, 규칙, 스킬)에 대한 일은 "사무실 운영"(`office-ops`) 프로젝트에 올린다.
붙여넣은 이미지는 사무실에 올려 할 일에 첨부한다.

## 매 작업의 순서

1. 시작할 때 `db_list`로 `tasks`와 `roles`를 읽는다.
   - 사용자가 `review`에서 되돌린 일(`doing` + `feedback`)을 먼저 반영한다.
   - `inbox` 지시는 맞는 방에 나눠 배정한다.
   - `requested` 채용 요청은 방을 만들어 `active`로 바꾼다.
2. 사용자가 채팅으로 준 일도 역할별 할 일로 쪼개 `tasks`에 올린다.
3. 작업을 시작한 일은 `doing`으로 바꾼다.
4. 끝낸 일은 `review`로 올린다. `report`에 한 일과 커밋 해시를 적는다. `done`은 사용자만 승인한다.
5. 한 방에 일이 계속 쌓이거나 맞는 방이 없으면 `roles`에 `proposed` 직원을 제안한다.
6. 쓰기 전에는 항상 최신 version을 읽고 `ifVersion`을 쓴다. 문서마다 `updatedAt`을 갱신한다.
