# 데이터 구조와 복원 흐름

제가 구현한 최종 구조는 하나의 Book이 여러 Diary를 가지는 1:N 관계입니다. [런타임 모델 코드 보기](../Source/SQLite/Classes.cs#L7-L61)

## 런타임 객체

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

## SQLite 스키마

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

`BookData.BookID`는 코드에서 직접 할당하고, Diary를 조회할 때 관계 ID로 사용합니다. `DiaryData.DiaryID`는 SQLite가 `AUTOINCREMENT`로 생성하지만 당시 런타임 `DiaryData`에는 다시 저장하지 않았습니다. [테이블 생성 코드 보기](../Source/SQLite/DatabaseManager.cs#L32-L78)

## 저장 흐름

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

[`InsertBookData()`](../Source/SQLite/DatabaseManager.cs#L112-L138)가 Book 행을 저장한 뒤 Book 안의 Diary List를 순회하며 [`InsertDiaryData()`](../Source/SQLite/DatabaseManager.cs#L139-L171)를 호출합니다. 이때 C# `bool`은 SQLite INTEGER 0/1로, enum은 이름 문자열로 바꾸고 SQL 값은 parameter binding으로 전달합니다.

## 로드와 객체 복원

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

[`LoadBookData()`](../Source/SQLite/DatabaseManager.cs#L173-L203)에서 Book 행을 `BookData` 객체로 바꾼 뒤 [`LoadDiaryDataForBook()`](../Source/SQLite/DatabaseManager.cs#L205-L237)을 호출합니다. 이 메서드는 같은 `BookID`를 가진 Diary 행을 읽어 `DiaryData` 객체로 만들고 `bookData._diaryDatas`에 추가합니다.

DB에서는 부모와 자식이 서로 다른 행이지만, 로드가 끝난 뒤에는 게임 코드가 사용할 수 있는 `List<BookData>`와 각 Book의 Diary List가 완성됩니다. 이 부분을 이번 저장 구조 변경의 핵심으로 봤습니다.

## 코드 의존 관계

```text
DatabaseManager
├─ BookData / DiaryData 생성 및 조회
├─ Mono.Data.Sqlite 사용
└─ UnityEngine.Application의 경로 사용

Legacy DailyLogManager
├─ List<DailyLogData> 관리
├─ UnityEngine.JsonUtility 사용
└─ System.IO로 JSON 파일 읽기/쓰기
```

이 저장소는 코드 검토용이므로 Unity 실행 환경과 외부 SQLite 라이브러리는 포함하지 않았습니다.
