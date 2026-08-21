# Provenance

## Original project

- Project: Soul Gemstone
- Unity version: 2022.3.27f1
- Original working tree: `C:\Users\joy16\Soul-Gemstone`
- Personal Git identity: `duckbaee <joy1655918@gmail.com>`

이 저장소는 실행 가능한 프로젝트 복제본이 아니다. 원본 팀 프로젝트에서 본인 작성이 확인된 데이터 관련 C# 파일만 복사하여 전시한다.

## Selected source

| Portfolio file | Original source | Commit | Author status |
|---|---|---|---|
| `Source/SQLite/Classes.cs` | `Assets/Scripts/SQLite/Classes.cs` | Working tree, identical to `df06673` | 본인 작성 확인 |
| `Source/SQLite/DatabaseManager.cs` | `Assets/Scripts/SQLite/DatabaseManager.cs` | Working tree, identical to `df06673` | 본인 작성 확인 |
| `Evolution/01_JSON_Prototype/DailyLogManager.cs` | `Assets/Scripts/DailyLogManager.cs` | `c7ba958` | 본인 작성 확인 |

현재 Git blame 기준:

- `DatabaseManager.cs`: 238/238 lines authored by `duckbaee`
- `Classes.cs`: 63/63 lines authored by `duckbaee`
- `c7ba958`의 `DailyLogManager.cs`: 전체 line authored by `duckbaee`

## Meaningful history

| Stage | Commit | Date | Meaning |
|---|---|---|---|
| JSON Prototype | `c7ba958` | 2024-07-17 | 평면 JSON 로그, 문자열 그룹, UI 입력과 전체 파일 저장 |
| SQLite Redesign | `711d501` | 2024-07-17 | Book/Diary Table, BookID 관계, INSERT/SELECT/Mapping 도입 |
| Final Data Model | `df06673` | 2024-07-17 | 최종 데이터 필드와 저장 매개변수 반영 |

`c5d97e1`, `52c1376`, `f41bd78`은 중간 구현 및 필드 조정 이력으로, 별도 코드 Snapshot을 전시하지 않는다.

## Excluded ownership and dependencies

- Unity, TextMesh Pro, URP: external packages
- Mono.Data.Sqlite and native sqlite library: external dependencies
- Cube/Tetrahedron test code: Alice 계정이 추가한 코드
- Scene/Prefab/ProjectSettings: 코드 검토 범위에서 제외
- Merge commits by `jacob015`: 개인 구현 코드로 분류하지 않음

## Copy policy

선정된 `.cs` 파일은 using, 주석, 공백, 줄바꿈을 포함해 수정하지 않고 복사한다. 코드 품질 관련 평가는 `KnownLimitations.md`에만 기록한다.
