# JSON에서 SQLite로 바꾼 이유

## 처음 구현한 JSON 방식

초기에는 하루 기록을 `DailyLogData`로 만들고, 모든 기록을 하나의 List로 관리했습니다. [데이터 클래스 코드 보기](../Evolution/01_JSON_Prototype/DailyLogManager.cs#L8-L41)

```text
DailyLogDataList
└─ List<DailyLogData> items
   ├─ logGroup
   ├─ checkListLog
   ├─ checkListChecked
   ├─ log
   ├─ rate
   ├─ weather
   ├─ day
   └─ date
```

같은 주의 기록은 별도 부모 객체 없이 [`logGroup` 문자열로 묶었습니다](../Evolution/01_JSON_Prototype/DailyLogManager.cs#L8-L29). [`AddLog()`가 List에 기록을 추가](../Evolution/01_JSON_Prototype/DailyLogManager.cs#L56-L60)한 뒤 [`JsonUtility.ToJson()`으로 전체 목록을 다시 직렬화하고 파일 전체를 덮어쓰는 방식](../Evolution/01_JSON_Prototype/DailyLogManager.cs#L74-L98)입니다.

불러올 때도 [파일 전체를 `ReadToEnd()`로 읽어 List를 복원](../Evolution/01_JSON_Prototype/DailyLogManager.cs#L81-L107)했습니다. 날짜나 그룹별 검색은 [복원된 List에서 `FindAll()`로 처리](../Evolution/01_JSON_Prototype/DailyLogManager.cs#L62-L71)했습니다.

이 구조는 하루 기록만 쌓을 때는 단순했지만, 주간 기록 자체의 상태를 따로 관리하기에는 부모 데이터와 고유 ID가 없었습니다.

## SQLite로 바꾼 뒤

주간 단위 데이터는 `BookData`, 하루 일기는 `DiaryData`로 분리했습니다. [최종 런타임 모델 보기](../Source/SQLite/Classes.cs#L7-L61)

```text
BookData
└─ BookID
   └─ DiaryData rows
      ├─ DiaryID
      └─ BookID
```

`BookID`는 Book과 Diary의 관계를 표현합니다. 저장할 때는 [Book 객체를 Book 행으로 저장하고, Book 안의 Diary List를 각각 Diary 행으로 나눠 저장](../Source/SQLite/DatabaseManager.cs#L112-L164)합니다.

불러올 때는 [Book 행을 먼저 객체로 만든 다음](../Source/SQLite/DatabaseManager.cs#L173-L197) [같은 `BookID`를 가진 Diary 행을 조회](../Source/SQLite/DatabaseManager.cs#L205-L232)합니다. 조회 결과를 `DiaryData` 객체로 변환해 `BookData._diaryDatas`에 추가하면 게임에서 사용하던 부모-자식 객체 구조가 다시 만들어집니다.

## 코드 기준 비교

| 관점 | JSON Prototype | SQLite Final |
|---|---|---|
| 데이터 구조 | 평면 `DailyLogData` 목록 | Book–Diary 부모·자식 구조 |
| 관계 표현 | `logGroup` 문자열 | `BookID` |
| 추가 | 전체 목록 직렬화 및 파일 덮어쓰기 | Book/Diary 행 INSERT |
| 조회 | 전체 로드 후 메모리 `FindAll()` | Diary를 `BookID` 조건으로 SELECT |
| ID | 없음 | BookID PK, DiaryID PK |
| 객체 복원 | 평면 List | Book 내부 Diary List |
| UI 연결 | JSON 코드에서 확인 가능 | 전시한 SQLite 코드에는 포함되지 않음 |
| 현재 지속성 흐름 | `persistentDataPath`의 JSON 파일 | 시작 시 DB 초기화와 샘플 삽입이 남아 있음 |

제가 이 작업에서 보여주고 싶은 부분은 단순한 저장 매체 교체가 아닙니다. 게임에서 데이터를 어떻게 묶고 다시 사용할지 먼저 정한 뒤, 평면 목록을 관계 모델로 바꾸고 DB Row를 런타임 객체 그래프로 복원한 과정입니다.
