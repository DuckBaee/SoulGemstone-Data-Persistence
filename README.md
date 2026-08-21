# Soul Gemstone Data Persistence

이 저장소는 실행 가능한 Unity 프로젝트가 아니다. Soul Gemstone 팀 프로젝트에서 직접 구현한 데이터 저장 코드와 JSON에서 SQLite로 구조를 변경한 과정을 채용 검토 목적으로 전시한다.

## 핵심 사례

초기 구현은 `DailyLogData`의 평면 목록을 JSON 파일 하나에 저장하고 `logGroup` 문자열로 기록을 분류했다. 이후 주간 기록과 일기를 독립적으로 다루기 위해 `BookData`와 `DiaryData`를 분리하고 `BookID`로 연결하는 SQLite 구조로 변경했다.

최종 로드 과정은 다음과 같다.

```text
BookData Row
→ BookData Object
→ SELECT DiaryData WHERE BookID = @BookID
→ DiaryData Objects
→ BookData._diaryDatas
```

## 코드 구성

### Final SQLite

- [`Classes.cs`](Source/SQLite/Classes.cs): `BookData`, `DiaryData` 런타임 모델
- [`DatabaseManager.cs`](Source/SQLite/DatabaseManager.cs): Table 생성, Book/Diary 저장, ID 기반 조회, 객체 그래프 복원

먼저 검토할 메서드:

1. `LoadBookData()` / `LoadDiaryDataForBook()`
2. `CreateBookTable()` / `CreateDiaryTable()`
3. `InsertBookData()` / `InsertDiaryData()`

### Evolution

- [`DailyLogManager.cs`](Evolution/01_JSON_Prototype/DailyLogManager.cs): SQLite 전환 직전 JSON Prototype (`c7ba958`)

```text
JSON Prototype
DailyLogData[] + logGroup + whole-file serialization
                       ↓
SQLite Final
BookData 1:N DiaryData + BookID + row mapping
```

## 문서

- [`Architecture.md`](Docs/Architecture.md): 스키마와 저장·복원 흐름
- [`BeforeAfter.md`](Docs/BeforeAfter.md): JSON과 SQLite 구조 비교
- [`Provenance.md`](Docs/Provenance.md): Git 작성자 및 원본 Commit 근거
- [`KnownLimitations.md`](Docs/KnownLimitations.md): 원본 코드에서 확인된 제한사항

## 저장소 범위

포함:

- 본인 작성이 확인된 C# 원본 파일
- JSON → SQLite 전환을 보여주는 실제 Git 과거 버전
- 코드 관계와 제한사항을 설명하는 문서

포함하지 않음:

- Unity Scene, Prefab, GameObject, `.meta`
- `Assets`, `Packages`, `ProjectSettings` 구조
- SQLite DLL 및 Android native binary
- 실행을 위한 Stub, Mock, Interface 또는 대체 구현
- 팀원의 코드와 외부 Asset

## 원본 의존성

원 프로젝트는 Unity 2022.3, `Mono.Data.Sqlite`, desktop/Android native SQLite library를 사용했다. 이 저장소는 소스 검토용이므로 해당 실행 의존성을 포함하지 않는다.

## Android 자료

![Soul Gemstone Android 실행 화면](Docs/Images/android-running.png)

위 이미지는 1080×2340 Android 기기 실행 화면이다. 주간 Book 기간과 일기 작성 UI가 기기에서 표시되는 결과를 보여준다.

원 프로젝트에는 Android용 SQLite native plugin 설정이 존재하지만, 해당 바이너리는 이 저장소에 포함하지 않는다. 이 화면은 Android 앱 실행 결과이며, 화면만으로 SQLite 저장·조회 성공까지 검증했다고 주장하지 않는다.

## 작성자

데이터 관련 코드는 Git 사용자 `duckbaee <joy1655918@gmail.com>`가 작성했다. 자세한 근거는 [`Provenance.md`](Docs/Provenance.md)를 참고한다.
