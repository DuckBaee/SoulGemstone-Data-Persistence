# 당시 구현에서 아쉬웠던 점

포트폴리오에 맞춰 코드를 새로 고치기보다 게임잼 당시 구현을 그대로 남겼습니다. 아래 내용은 지금 코드를 다시 보면서 확인한 범위와 개선점입니다.

## DB 초기화 흐름

- [`Start()`에서 DB와 테이블 생성, 전체 삭제, 샘플 삽입, 로드를 한 번에 실행](../Source/SQLite/DatabaseManager.cs#L12-L20)합니다.
- [`ClearDatabase()`가 기존 Book과 Diary를 모두 삭제](../Source/SQLite/DatabaseManager.cs#L80-L95)합니다.
- [실제 UI 입력 대신 Book 2개와 Diary 4개를 하드코딩](../Source/SQLite/DatabaseManager.cs#L97-L110)해 구조를 확인합니다.

현재 코드는 장기 저장을 완성한 형태보다 Book–Diary 구조와 저장·복원 흐름을 확인하는 데모에 가깝습니다.

## Android 경로

- [SQLite 경로로 `Application.dataPath + "/Plugins/DiaryDatabase.sqlite"`를 사용](../Source/SQLite/DatabaseManager.cs#L12-L15)합니다.
- [초기 JSON 코드는 `Application.persistentDataPath`를 사용](../Evolution/01_JSON_Prototype/DailyLogManager.cs#L43-L53)했습니다.
- 다시 구현한다면 Android에서 쓰기 가능한 `persistentDataPath`로 DB 위치를 바꿔야 합니다.
- 저장소의 스크린샷은 Android 앱 실행 화면이며 SQLite 쓰기·조회 성공을 보여주는 별도 로그 화면은 아닙니다.

## 관계 제약

- [스키마에는 `FOREIGN KEY(BookID)`가 선언](../Source/SQLite/DatabaseManager.cs#L53-L74)되어 있지만 `PRAGMA foreign_keys = ON`을 실행하는 코드는 없습니다.
- `BookID`에는 `NOT NULL` 제약이 없습니다.
- `ClearDatabase()`는 Book을 Diary보다 먼저 삭제합니다. FK 검사를 활성화한다면 삭제 순서를 자식부터 처리해야 합니다.

## ID와 CRUD 범위

- [BookID는 런타임 객체](../Source/SQLite/Classes.cs#L7-L51)와 [DB 양쪽에 유지](../Source/SQLite/DatabaseManager.cs#L39-L73)됩니다.
- [DiaryID는 DB에서 자동 생성](../Source/SQLite/DatabaseManager.cs#L60-L62)하지만 [런타임 `DiaryData`에는 보존하지 않습니다](../Source/SQLite/Classes.cs#L34-L61).
- 구현된 ID 기반 기능은 [BookID 저장](../Source/SQLite/DatabaseManager.cs#L112-L164)과 [BookID별 Diary 조회](../Source/SQLite/DatabaseManager.cs#L205-L232)입니다.
- UPDATE와 개별 행 DELETE, DiaryID 기반 조회는 구현하지 않았습니다.

## 조회와 transaction

- [Book 전체를 읽은 뒤 Book마다 Diary SELECT를 실행](../Source/SQLite/DatabaseManager.cs#L173-L232)하는 N+1 구조입니다.
- Book과 Diary 저장을 하나의 transaction으로 묶지 않았습니다.
- 자식 저장 중 오류가 나면 부모 행만 남을 수 있습니다.
- `SELECT *`를 사용하며 정렬 조건은 없습니다.

데이터가 커진다면 JOIN 또는 한 번의 자식 조회로 묶고, 부모·자식 저장은 transaction으로 처리하는 편이 안전합니다.

## 타입 변환

- [`bool`은 INTEGER 0/1로 저장](../Source/SQLite/DatabaseManager.cs#L119-L127)합니다.
- [Weather와 Day enum은 이름 문자열로 저장](../Source/SQLite/DatabaseManager.cs#L151-L164)한 뒤 [`Enum.Parse`로 복원](../Source/SQLite/DatabaseManager.cs#L218-L229)합니다.
- [Date는 `yyyy MMMM dd` 문자열로 저장](../Source/SQLite/Classes.cs#L49-L61)합니다. 코드 주석에는 ISO 8601이라고 적혀 있지만 실제 형식은 ISO 8601이 아닙니다.
- enum과 날짜 parsing 실패에 대한 예외 처리는 없습니다.

## UI 연결 범위

- JSON 코드에는 UI 입력으로 `DailyLogData`를 만드는 흐름이 있습니다.
- 전시한 최종 SQLite 코드에는 UI가 저장 메서드를 호출하거나 로드 결과를 출력하는 부분이 포함되어 있지 않습니다.
- 복원된 `bookDataList`도 private 필드입니다.

그래서 이 저장소에서는 UI 연동 완료를 주장하지 않고, 제가 작성한 데이터 모델과 저장·복원 코드만 다룹니다.

## 클래스 책임

`DatabaseManager` 하나가 DB lifecycle, 스키마, 샘플 데이터, 저장, 조회, 객체 변환을 함께 담당합니다. 다시 구성한다면 connection 관리, repository, mapper 역할을 나누고 테스트 가능한 형태로 분리할 것입니다.
