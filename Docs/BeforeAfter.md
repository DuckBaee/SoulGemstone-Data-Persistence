# JSON to SQLite

## Before: JSON prototype

Commit `c7ba958`의 `DailyLogManager.cs`는 다음 구조를 사용했다.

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

- 별도의 Book 부모 객체나 ID가 없다.
- 기록 관계는 `logGroup` 문자열로 표현한다.
- `AddLog()`는 메모리 목록에 항목을 추가한 뒤 전체 목록을 다시 JSON으로 직렬화한다.
- `StreamWriter`는 `dailylogs.json` 전체를 덮어쓴다.
- 시작 시 `ReadToEnd()`와 `FromJson()`으로 전체 목록을 복원한다.
- 날짜와 그룹 검색은 로드된 메모리 목록에서 `FindAll()`로 수행한다.

## After: SQLite final

```text
BookData
└─ BookID
   └─ DiaryData rows
      ├─ DiaryID
      └─ BookID
```

- 주간 기록인 Book과 일일 기록인 Diary를 독립 Table로 분리했다.
- BookID를 부모·자식 관계 기준으로 사용한다.
- Book 객체를 부모 행으로 저장하고 Diary 리스트를 자식 행으로 분해한다.
- 로드 시 Book 행을 생성한 뒤 BookID로 Diary 행을 조회한다.
- 조회된 Diary 객체를 `BookData._diaryDatas`에 연결한다.

## Comparison

| 관점 | JSON Prototype | SQLite Final |
|---|---|---|
| 데이터 구조 | 평면 `DailyLogData` 목록 | Book–Diary 부모·자식 구조 |
| 관계 표현 | `logGroup` 문자열 | BookID |
| 추가 | 전체 목록 직렬화 및 파일 덮어쓰기 | Book/Diary 행 INSERT |
| 조회 | 전체 로드 후 메모리 `FindAll` | Diary를 BookID 조건으로 SELECT |
| ID | 없음 | BookID PK, DiaryID PK |
| 객체 복원 | 평면 List | Book 내부 Diary List |
| UI 연결 | JSON Prototype에서 존재 | Final SQLite 코드에서는 확인되지 않음 |
| 지속성 | persistentDataPath JSON | 시작 시 전체 삭제와 샘플 재삽입이 남아 있음 |

## Portfolio interpretation

이 변화는 “SQLite를 사용했다”보다 “데이터 사용 방식을 분석하여 평면 목록을 관계 모델로 바꾸고, 관계형 행을 다시 게임 객체 구조로 해석했다”는 사례로 설명하는 것이 적절하다.
