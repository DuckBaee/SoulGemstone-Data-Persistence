# Soul Gemstone - Data Persistence

게임잼 팀 프로젝트 **Soul Gemstone**에서 제가 맡았던 데이터 저장 구조를 정리한 저장소입니다.

처음에는 일기 기록을 JSON 파일 하나에 저장했습니다. 모든 기록이 `DailyLogData` 목록에 들어가고, 같은 주차의 기록은 `logGroup` 문자열로 구분하는 구조였습니다. [초기 데이터 구조 보기](Evolution/01_JSON_Prototype/DailyLogManager.cs#L8-L41)

개발을 진행하면서 주간 기록 자체에도 기간, 완료 여부, 체크리스트 결과 같은 데이터가 필요해졌습니다. 그래서 주간 기록을 `BookData`, 하루 일기를 `DiaryData`로 나누고 `BookID`로 연결하는 SQLite 구조로 변경했습니다.

이 저장소는 당시 작성한 코드를 보여주기 위한 소스 저장소입니다. 실행 가능한 Unity 프로젝트로 다시 만들지는 않았습니다.

## 제가 구현한 부분

- [`BookData`와 `DiaryData`의 1:N 런타임 모델](Source/SQLite/Classes.cs#L7-L61)
- [Book/Diary 테이블 생성](Source/SQLite/DatabaseManager.cs#L32-L78)과 [객체 그래프 저장](Source/SQLite/DatabaseManager.cs#L112-L171)
- [`BookID`를 이용한 Diary 조회](Source/SQLite/DatabaseManager.cs#L205-L232)
- [DB Row를 C# 객체로 변환하고 `BookData._diaryDatas`에 다시 연결하는 로드 과정](Source/SQLite/DatabaseManager.cs#L173-L232)
- 기존 JSON 방식과 SQLite 방식의 구조 비교

UI 코드는 팀 작업 범위와 섞여 있어 이 저장소에는 포함하지 않았습니다.

## 가장 중요하게 본 부분

SQLite를 사용했다는 사실보다, DB에 나뉘어 저장된 Book과 Diary를 게임에서 사용하던 객체 구조로 다시 복원하는 과정에 집중했습니다.

```text
BookData Row
→ BookData Object 생성
→ BookID가 같은 DiaryData 조회
→ DiaryData Object List 생성
→ BookData._diaryDatas에 연결
```

저장할 때는 [객체 그래프를 부모 행과 자식 행으로 나누고](Source/SQLite/DatabaseManager.cs#L112-L164), 불러올 때는 반대로 [관계 ID를 기준으로 객체 그래프를 복원](Source/SQLite/DatabaseManager.cs#L173-L232)합니다.

## 코드 보기

- [`DatabaseManager.cs`](Source/SQLite/DatabaseManager.cs)
  - [`CreateBookTable()` / `CreateDiaryTable()`](Source/SQLite/DatabaseManager.cs#L32-L78)
  - [`InsertBookData()` / `InsertDiaryData()`](Source/SQLite/DatabaseManager.cs#L112-L171)
  - [`LoadBookData()` / `LoadDiaryDataForBook()`](Source/SQLite/DatabaseManager.cs#L173-L237)
- [`Classes.cs`](Source/SQLite/Classes.cs)
  - [`BookData`, `DiaryData` 런타임 모델](Source/SQLite/Classes.cs#L7-L61)
- [`DailyLogManager.cs`](Evolution/01_JSON_Prototype/DailyLogManager.cs)
  - [SQLite로 바꾸기 전 JSON 저장·조회 구현](Evolution/01_JSON_Prototype/DailyLogManager.cs#L43-L114) (`c7ba958` 시점)

## Before / After

| 관점 | JSON 방식 | SQLite 방식 |
|---|---|---|
| 데이터 구조 | `DailyLogData`의 평면 목록 | `BookData` 1:N `DiaryData` |
| 관계 표현 | `logGroup` 문자열 | `BookID` |
| 추가 | [전체 목록을 다시 직렬화해 파일 덮어쓰기](Evolution/01_JSON_Prototype/DailyLogManager.cs#L56-L98) | [Book/Diary 행 단위 INSERT](Source/SQLite/DatabaseManager.cs#L112-L164) |
| 조회 | [전체 로드 후 `FindAll()`](Evolution/01_JSON_Prototype/DailyLogManager.cs#L62-L71) | [`BookID` 조건으로 SELECT](Source/SQLite/DatabaseManager.cs#L205-L232) |
| 객체 복원 | `List<DailyLogData>` | Book 안에 Diary List 연결 |

자세한 흐름은 [`Architecture.md`](Docs/Architecture.md), 코드 기준 비교는 [`BeforeAfter.md`](Docs/BeforeAfter.md)에서 볼 수 있습니다.

## Android 실행 화면

![Soul Gemstone Android 실행 화면](Docs/Images/android-running.png)

Android 기기에서 실행한 화면입니다. 주간 Book의 기간과 일기 작성 화면이 실제 기기에서 표시되는 모습을 확인했습니다.

원 프로젝트에는 Android용 SQLite native plugin 설정이 있지만 외부 바이너리는 이 저장소에 넣지 않았습니다. 이 스크린샷은 앱 실행 결과이며, SQLite 저장 성공 자체를 증명하는 로그 화면은 아닙니다.

## 당시 구현에서 아쉬웠던 점

게임잼 당시 코드를 그대로 보존했기 때문에 데모용 초기화와 샘플 데이터가 남아 있습니다. [`DatabaseManager.Start()`에서 DB를 비운 뒤 샘플 데이터를 넣으며](Source/SQLite/DatabaseManager.cs#L12-L20), [Android DB 경로도 `Application.dataPath`를 사용](Source/SQLite/DatabaseManager.cs#L12-L15)합니다.

또한 Book 전체를 읽은 뒤 Book마다 Diary를 조회하는 구조이고 transaction이나 UPDATE 구현은 없습니다. 지금 다시 만든다면 `persistentDataPath`, transaction, 명확한 CRUD 분리와 조회 최적화를 먼저 적용할 것입니다.

더 자세한 내용은 [`KnownLimitations.md`](Docs/KnownLimitations.md)에 정리했습니다.

## 저장소 구성

```text
SoulGemstone-Data-Persistence/
├─ Source/SQLite/                 # 최종 SQLite 구현
├─ Evolution/01_JSON_Prototype/  # 전환 전 JSON 구현
└─ Docs/                          # 구조, 비교, 출처, 실행 화면
```

Unity Scene, Prefab, 외부 SQLite 바이너리와 팀원의 코드는 포함하지 않았습니다. 전시한 `.cs` 파일은 원본을 수정하지 않고 복사했으며, 파일 출처와 커밋은 [`Provenance.md`](Docs/Provenance.md)에 남겼습니다.

## 개발 환경

- Unity 2022.3.27f1
- C#
- SQLite / `Mono.Data.Sqlite`
- JSON / `JsonUtility`
- Android
