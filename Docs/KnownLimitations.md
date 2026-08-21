# Known Limitations

이 문서는 원본 코드에서 확인된 제한사항을 기록한다. 전시된 `.cs` 파일은 과거 구현을 보존하기 위해 수정하지 않는다.

## Database lifecycle

- `Start()`가 DB 생성, Schema 생성, 전체 삭제, 샘플 삽입, 로드를 모두 수행한다.
- `ClearDatabase()`가 실행할 때마다 기존 BookData와 DiaryData를 삭제한다.
- `InsertSampleData()`가 실제 입력 대신 하드코딩된 Book 두 개와 Diary 네 개를 저장한다.
- 따라서 현재 흐름은 장기 persistence보다 DB 구조 검증용 Demo 성격이 강하다.

## Android path

- SQLite 경로가 `Application.dataPath + "/Plugins/DiaryDatabase.sqlite"`로 설정되어 있다.
- Android에서 `Application.dataPath`는 일반적으로 APK 또는 OBB를 가리키므로 쓰기 가능한 영속 데이터 경로로 보기 어렵다.
- 초기 JSON 구현은 `Application.persistentDataPath`를 사용했다.
- Android native plugin 구성은 존재하지만 앱 실행 화면만으로 SQLite 쓰기·조회 성공까지 증명할 수는 없다.

## Relational integrity

- Schema에는 `FOREIGN KEY(BookID)`가 선언되어 있다.
- 코드에는 `PRAGMA foreign_keys = ON`이 없다.
- `BookID`에 `NOT NULL` 제약이 없다.
- `ClearDatabase()`는 BookData를 DiaryData보다 먼저 삭제하므로 FK enforcement가 활성화되면 문제가 될 수 있다.

## Identity and CRUD scope

- BookID는 Runtime과 DB 양쪽에 보존된다.
- DiaryID는 DB에서 `AUTOINCREMENT`로 생성되지만 Runtime `DiaryData`에는 포함되지 않는다.
- ID 기반 구현 범위는 BookID 저장과 BookID별 Diary 조회다.
- UPDATE, BookID별 Book 조회, DiaryID별 조회/수정/삭제는 존재하지 않는다.
- DELETE는 시작 시 전체 초기화에만 사용된다.

## Query and transaction scope

- Book 전체 조회 후 Book마다 Diary SELECT를 실행하는 N+1 형태다.
- Book과 Diary 저장에 동일 connection을 사용하지만 transaction은 없다.
- 자식 저장 중 오류가 발생하면 부모 행만 남을 가능성이 있다.
- `SELECT *`를 사용하고 정렬 조건은 없다.

## Type mapping

- bool은 INTEGER 0/1로 변환된다.
- Weather와 Day enum은 이름 문자열로 저장한 뒤 `Enum.Parse`로 복원한다.
- Date는 `yyyy MMMM dd` 문자열로 저장하지만 코드 주석은 이를 ISO 8601이라고 설명한다. 해당 형식은 ISO 8601이 아니다.
- enum 및 날짜 parsing 실패에 대한 예외 처리가 없다.

## Integration scope

- JSON Prototype에는 UI 입력에서 `DailyLogData`를 생성하는 흐름이 존재한다.
- 최종 SQLite 코드에는 UI 입력 호출자나 로드된 `bookDataList`를 UI에 출력하는 코드가 없다.
- 복원된 `bookDataList`는 private 필드다.
- 원본 Build Settings에는 SampleScene만 포함되고 DatabaseManager는 JHScene2에서 확인된다.

## Code organization

- `DatabaseManager`가 lifecycle, schema, seed data, write, read, mapping 책임을 함께 가진다.
- 사용되지 않는 namespace import와 Debug/Demo 코드가 남아 있다.
- 이 저장소는 당시 코드를 재작성하는 목적이 아니므로 위 사항을 코드에서 수정하지 않는다.
