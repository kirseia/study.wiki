### SwiftUI 공부 (with hackingwithswift.com)
- Ref. https://www.hackingwithswift.com/quick-start/swiftui

- 준비물
    - osx 10.15 beta + xcode 11 beta 
    - **osx 10.15 beta 가 없으면 SwiftUI 의 Preview가 동작하지 않습니다**

#### [UIKit -> SwiftUI 만들기](https://www.hackingwithswift.com/quick-start/swiftui/migrating-from-uikit-to-swiftui)
- 모든 UIKit을 SwiftUI로 대체할 순 없음
- UICollectionView / UITextView 는 대체 불가


#### * 기본 뷰 만들기
```swift
struct 뷰_이름: View {
    var body: some View {
        VStack(.leading) {
            Text("Hello")
            Text("World")
        }
    }
}
```

Text(), Rectangle(), Circle(), HStack(), VStack(), ZStack() 등등
배경색, 채움색, padding, scale 등등 다양한 옵션 선택 가능

#### * 타입이 정해져있지 않은 뷰 
// https://www.hackingwithswift.com/quick-start/swiftui/how-to-return-different-view-types

```swift
var body: some View {
    Group {
        if Bool.random() {
            Image("example-image")
        } else {
            Text("Better luck next time")
        }
    }
}
```

와 같이 Group 을 묶어서 특정 뷰 타입을 return 하지 않을 때 처리 할 수 있음.
AnyView를 써도 되지만 좀 더 복잡함. 