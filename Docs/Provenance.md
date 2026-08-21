# 원본 코드와 변경 이력

팀 프로젝트에서 제가 작성한 데이터 관련 코드만 구분하기 위해 원본 위치와 커밋을 남겼습니다. 전시한 `.cs` 파일은 가독성을 이유로 다시 작성하지 않고 원본 그대로 복사했습니다.

## 프로젝트 정보

- 프로젝트: Soul Gemstone
- Unity: 2022.3.27f1
- 원본 저장소 경로: `C:\Users\joy16\Soul-Gemstone`
- 작업 당시 Git 사용자: `duckbaee <joy1655918@gmail.com>`

## 가져온 코드

| 이 저장소의 파일 | 원본 위치 | 기준 시점 |
|---|---|---|
| `Source/SQLite/Classes.cs` | `Assets/Scripts/SQLite/Classes.cs` | Working tree, `df06673`과 동일 |
| `Source/SQLite/DatabaseManager.cs` | `Assets/Scripts/SQLite/DatabaseManager.cs` | Working tree, `df06673`과 동일 |
| `Evolution/01_JSON_Prototype/DailyLogManager.cs` | `Assets/Scripts/DailyLogManager.cs` | `c7ba958` |

원본 Git blame에서 `DatabaseManager.cs`, `Classes.cs`, 그리고 `c7ba958` 시점의 `DailyLogManager.cs`는 모두 `duckbaee`가 작성한 것으로 확인했습니다.

## 구현 변화

| 단계 | Commit | 날짜 | 변경 내용 |
|---|---|---|---|
| JSON Prototype | `c7ba958` | 2024-07-17 | 평면 JSON 로그, 문자열 그룹, UI 입력과 전체 파일 저장 |
| SQLite Redesign | `711d501` | 2024-07-17 | Book/Diary 테이블, BookID 관계, INSERT/SELECT/Mapping 도입 |
| Final Data Model | `df06673` | 2024-07-17 | 최종 데이터 필드와 저장 parameter 반영 |

중간 커밋인 `c5d97e1`, `52c1376`, `f41bd78`에는 구현 중 필드 조정이 들어 있습니다. 변화가 가장 잘 보이는 JSON 시점과 최종 SQLite 코드만 이 저장소에 넣었습니다.

## 포함하지 않은 것

Unity Scene과 Prefab, 팀원이 작성한 코드, Unity·TextMesh Pro·URP 같은 외부 패키지, SQLite DLL과 Android native library는 제외했습니다. 이 저장소의 목적은 게임을 다시 실행하는 것이 아니라 제가 맡았던 저장 구조와 코드를 보여주는 것입니다.
