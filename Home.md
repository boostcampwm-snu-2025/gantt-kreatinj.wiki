# 프로젝트 범위

본 프로젝트는 **일정 변경 UX에 대한 PoC(Proof of Concept)** 프로젝트입니다.

## 포함되는 기능
- 드래그 앤 드롭을 통한 일정 이동
- 모서리 드래그를 통한 일정 기간 변경
- 클릭을 통한 일정 추가
- 호버 시 X 버튼을 통한 일정 삭제
- 수정 내역 표시

## 제외되는 기능
- 일정 상세 정보 편집 (제목, 설명, 담당자 등)
- 사용자 인증 및 권한 관리
- 데이터 영속성 (서버 저장)
- 다중 프로젝트 관리
- 일정 공유 및 협업 기능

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
Feature: 간트 차트 일정 관리
  As a 프로젝트 매니저
  I want to 쉽게 간트 차트 일정을 관리한다
  So that 일정을 쉽게 변경할 수 있다

  Rule: 일정 관리 규칙
    - 같은 타임라인에 하나의 일정만 존재하여 일정 간 충돌이 발생하지 않는다
    - 일정이 변경되면 항상 다음이 수행된다:
      - 수정 기록이 남는다
      - 시작일 기준으로 정렬된다
      - 수정된 일정은 제자리에 두고 나머지 일정이 이에 맞춰 스크롤된다

  Background:
    Given 간트 차트가 표시되어 있다

  Scenario: 일정 추가
    When 빈 날짜 영역을 클릭한다
    Then 새로운 일정이 해당 날짜에 추가된다

  Scenario: 일정 이동
    When 일정을 같은 타임라인 내에서 좌우로 드래그 앤 드롭하여 새로운 날짜로 이동한다
    Then 일정이 새로운 날짜로 업데이트된다

  Scenario: 일정 기간 변경
    When 일정의 좌우 모서리를 드래그하여 기간을 변경한다
    Then 일정의 시작일 또는 종료일이 업데이트된다

  Scenario: 일정 삭제
    Given 타임라인에 일정이 존재한다
    When 일정에 마우스를 호버한다
    Then 일정 오른편에 X 버튼이 나타난다
    When X 버튼을 클릭한다
    Then 일정이 삭제된다

  Scenario: 모서리 드래그로 시작일과 종료일 역전
    Given 타임라인에 "2024-01-05"부터 "2024-01-10"까지의 일정이 존재한다
    When 왼쪽 모서리를 "2024-01-15"로 드래그한다
    Then 일정의 시작일은 "2024-01-10"이 된다
    And 일정의 종료일은 "2024-01-15"가 된다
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
