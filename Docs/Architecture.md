# Architecture

## Runtime model

```text
BookData
├─ Period
├─ IsCompleted
├─ Seed
├─ Weekly checklist results
├─ Week summary
└─ List<DiaryData>
   ├─ BookID
   ├─ Checklists
   ├─ Log
   ├─ Rates
   ├─ Weather
   ├─ Day
   └─ Date
```

## Relational schema

```mermaid
erDiagram
    BOOK_DATA o|..o{ DIARY_DATA : groups

    BOOK_DATA {
        INTEGER BookID PK
        TEXT Period
        INTEGER IsCompleted
        INTEGER Seed
        TEXT CheckListComp
        TEXT CheckListComp2
        TEXT WeekSum
    }

    DIARY_DATA {
        INTEGER DiaryID PK
        INTEGER BookID FK
        TEXT CheckListLog
        INTEGER CheckListChecked
        TEXT CheckListLog2
        INTEGER CheckListChecked2
        TEXT Log
        INTEGER Rate
        INTEGER Rate2
        TEXT Weather
        TEXT Day
        TEXT Date
    }
```

`BookData.BookID`는 코드에서 직접 할당한다. `DiaryData.DiaryID`는 SQLite `AUTOINCREMENT`이지만 현재 런타임 `DiaryData`에는 보존되지 않는다. `DiaryData.BookID`는 부모 Book을 찾는 관계 ID로 사용된다.

## Save flow

```mermaid
flowchart LR
    bookObject[BookData Object]
    insertBook[Insert BookData]
    diaryList[DiaryData List]
    insertDiary[Insert each DiaryData]
    bookTable[(BookData Table)]
    diaryTable[(DiaryData Table)]

    bookObject --> insertBook
    insertBook --> bookTable
    bookObject --> diaryList
    diaryList --> insertDiary
    insertDiary --> diaryTable
```

저장 경계에서 C# `bool`은 SQLite INTEGER 0/1로, enum은 이름 문자열로 변환된다. SQL 값은 parameter binding으로 전달된다.

## Load and reconstruction flow

```mermaid
flowchart LR
    bookTable[(BookData Table)]
    selectBooks[Select all books]
    bookObject[Create BookData]
    selectDiaries[Select by BookID]
    diaryTable[(DiaryData Table)]
    diaryObjects[Create DiaryData]
    attach[Add to diary list]
    result[List of BookData]

    bookTable --> selectBooks
    selectBooks --> bookObject
    bookObject --> selectDiaries
    diaryTable --> selectDiaries
    selectDiaries --> diaryObjects
    diaryObjects --> attach
    attach --> result
```

`LoadBookData()`가 Book 행을 객체로 변환한 뒤 `LoadDiaryDataForBook()`을 호출한다. 이 메서드는 BookID가 같은 Diary 행을 읽고 `bookData._diaryDatas`에 추가한다.

## Source relationship

```text
DatabaseManager
├─ creates and reads BookData
├─ creates and reads DiaryData
├─ depends on Mono.Data.Sqlite
└─ depends on UnityEngine.Application

Legacy DailyLogManager
├─ owns List<DailyLogData>
├─ depends on UnityEngine.JsonUtility
└─ depends on System.IO
```

외부 라이브러리와 Unity 실행 환경은 이 코드 전시 저장소에 포함하지 않는다.
