# 서비스 목적

1 뎁스로 쉽게 수정 가능한 간트 차트

# 서비스 타겟

일정 변경이 잦은 씬에서 일정을 관리하는 사람들

e.g. 프로젝트 매니저

# 서비스 핵심 가치

일정을 쉽게 변경할 수 있는 UI/UX, 그러나 실수는 예방해주는 UI/UX

# Pain point

- 간트 차트에 등록된 일감을 누르면, 일감 상세 페이지가 나오고, 해당 페이지에서 일감을 수정할 수 있습니다.
- 일감 페이지에 수정 기록이 남습니다.
- 캘린더 뷰로 제공되는 서비스는 일주일 단위로 줄바꿈이 있어서 긴 일정의 일감을 한 눈에 보기 어렵습니다.
- 횡스크롤 뷰로 제공되는 서비스는 휴일이나 주요 날짜 표시가 없어 날짜 감각을 잃기 쉽습니다.

# Wow point

- 드래그 앤 드롭으로 일정 이동
- 좌우 모서리를 드래그하여 일정 변경
- 수정 내용 표기
- ~주요 날짜 마킹~

# 스케치

![view1&view2](https://raw.githubusercontent.com/wiki/boostcampwm-snu-2025/gantt-kreatinj/images/view1_view2.png)

첫번째 뷰: 간트 차트 전체 뷰
두번째 뷰: 마우스 인터렉션이 가능한 위치 표시

![view3&view4](https://raw.githubusercontent.com/wiki/boostcampwm-snu-2025/gantt-kreatinj/images/view3_view4.png)

세번째 뷰: 기간 변경 예시
네번째 뷰: 일정 이동 예시

# BDD

```gherkin
Feature: 간트 차트 일정 추가
  As a 프로젝트 매니저
  I want to 쉽게 간트 차트 일정을 추가한다
  So that 일정을 쉽게 등록할 수 있다

  Scenario: 일정 추가
    Given 간트 차트가 표시되어 있다
    When 빈 날짜 영역을 클릭한다
    Then 새로운 일정이 해당 날짜에 추가된다
    And 수정(추가) 기록이 남는다
    And 같은 타임라인에 두 일정이 존재하지 않도록 시작일 기준으로 정렬된다
    And 추가한 일정은 제자리에 두고 나머지 일정이 이에 맞춰 스크롤된다

Feature: 간트 차트 일정 수정
  As a 프로젝트 매니저
  I want to 쉽게 간트 차트 일정을 수정한다
  So that 일정을 쉽게 변경할 수 있다

  Scenario: 일정 이동
    Given 간트 차트에 일정이 표시되어 있다
    When 일정을 드래그 앤 드롭하여 새로운 날짜로 이동한다
    Then 일정이 새로운 날짜로 업데이트된다
    And 수정 기록이 남는다
    And 시작일 기준으로 정렬된다
    And 추가한 일정은 제자리에 두고 나머지 일정이 이에 맞춰 스크롤된다

  Scenario: 기간 변경
    Given 간트 차트에 일정이 표시되어 있다
    When 일정의 좌우 모서리를 드래그하여 기간을 변경한다
    Then 일정의 시작일 또는 종료일이 업데이트된다
    And 수정 기록이 남는다
    And 시작일 기준으로 정렬된다
    And 추가한 일정은 제자리에 두고 나머지 일정이 이에 맞춰 스크롤된다
```

# SDD

| 바뀌는 것      | 타입                       |
| -------------- | -------------------------- |
| 일정 ID        | String                     |
| 일정 시작일    | Date                       |
| 일정 종료일    | Date                       |
| 일정 수정 기록 | List\<ModificationRecord\> |
| 수정 시각      | Date                       |
| 수정 내용      | String                     |

# UML

```mermaid
classDiagram
    class GanttChart {
        +List~Schedule~ schedules
        +addSchedule(startDate: Date, endDate: Date) void
        +moveSchedule(scheduleId: String, newStartDate: Date, newEndDate: Date) void
        +resizeSchedule(scheduleId: String, newStartDate: Date, newEndDate: Date) void
    }
    class Schedule {
        +String id
        +Date startDate
        +Date endDate
        +List~ModificationRecord~ modificationRecords
    }
    class ModificationRecord {
        +Date modificationDate
        +String changeDescription
    }
    GanttChart "1" o-- "*" Schedule : contains
    Schedule "1" o-- "*" ModificationRecord : has
```
