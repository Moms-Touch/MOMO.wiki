## FSCalendar를 걷어낸 이유
FSCalendar를 걷어낸 이유는 FSCalendar로 디자인을 맞추는 것이 어려웠기 때문이다. FSCalendar는 달력을 이용할 때 편리한 라이브러리이지만, MOMO를 개발할 때는 맞지 않았고, 그에 따라 달력을 만들었다.

## 달력화면
![달력](https://user-images.githubusercontent.com/69891604/188078943-39ba70cf-c07a-4977-8962-039f8ad2cb05.png)

## 달력을 만드는 로직
### 현재 달의 메타데이터를 구하기
현재 달의 메타데이터의 구성은 다음과 같다. 메타데이터를 활용해서 달력을 만들 수 있다. 첫째 날이 무슨 요일인지 확인하는 이유는 달력의 경우 해당 달의 첫째 날 앞에 전 달의 날짜를 붙여주기 때문이다.
* 현재 달의 총 날짜 `Int`
* 현재 달의 첫째 날 `Date`
* 첫째 날이 무슨 요일인지 `Int`

```swift
  private func monthMetadata(for baseDate: Date) throws -> MonthMetadata {
    guard let numberOfDaysInMonth = calendar.range(of: .day, in: .month, for: baseDate)?.count, let firstDayOfMonth = calendar.date(from: calendar.dateComponents([.year, .month], from: baseDate)) else {
      throw CalendarDataError.metadataGeneration
    }
    
    let firstDayWeekday = calendar.component(.weekday, from: firstDayOfMonth) // 첫째날이 무슨요일인지 구하는것은 앞에 요일을 붙여주기 위한 과정
    
    return MonthMetadata(numberOfDays: numberOfDaysInMonth, firstDay: firstDayOfMonth, firstDayWeekday: firstDayWeekday)
    
  }
```
### Day 객체 만들기
Day 객체는 달력의 칸 안에 들어있는 날짜의 객체이다. Day의 객체의 구성요소는 다음과 같다.
* date `Date` 날짜
* number `String` 달력에서 보여줘야하는 숫자
* isSelected `Bool` 눌렸을 때
* isWithDisplayMonth `Bool` 현재 달력에서 보이는지
* mood `DiaryEmotion` 감정 (모모에서는 감정일기이고, 달력에서 그날의 감정을 보여줘야하기 때문에 존재한다.)

