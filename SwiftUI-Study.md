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

#### * Loop 사용하기

- ForEach() 를 사용하면 됨
```swift
struct ContentView : View {
    let colors: [Color] = [.red, .green, .blue]

    var body: some View {
        VStack {
            ForEach(colors.identified(by: \.self)) { color in
                Text(color.description.capitalized)
                    .padding()
                    .background(color)
            }
        }
    }
}
```

특정 타입의 값을 가져오기위해서는 identified(by:)를 사용해야 함. 
뷰를 찾기 위해서 필요한 값

#### * Environment 가져오기  (**동작 안하는 듯??**)

```swift
struct ContentView : View {
    @Environment(\.horizontalSizeClass) var horizontalSizeClass: UserInterfaceSizeClass?

    var body: some View {
        if horizontalSizeClass == .compact {
            return Text("Compact")
        } else {
            return Text("Regular")
        }
    }
}
```

- 왜 인지 동작 안함. 

// https://www.hackingwithswift.com/quick-start/swiftui/how-to-create-different-layouts-using-size-classes

#### * 뷰를 safe area 넘어에 위치 시키기

- 기본적으로 SwiftUI 는 safeArea 안에 놓이게 되어있음.

```swift
Text("Hello World")
    .frame(minWidth: 0, maxWidth: .infinity, minHeight: 0, maxHeight: .infinity)
    .background(Color.red)
    .edgesIgnoringSafeArea(.all)
```

// 프리뷰상에서 safe area를 넘지 않음. 왜 동작 안하는지 모르겠음 -_-)
- [ ] 기기에서 돌려봐야 알 듯

// https://www.hackingwithswift.com/quick-start/swiftui/how-to-place-content-outside-the-safe-area


#### * Preview 여러 장비 세팅하기

```swift
#if DEBUG
struct ContentView_Previews : PreviewProvider {
   static var previews: some View {
      Group {
         ContentView()
            .previewDevice(PreviewDevice(rawValue: "iPhone SE"))
            .previewDisplayName("iPhone SE")

         ContentView()
            .previewDevice(PreviewDevice(rawValue: "iPhone XS Max"))
            .previewDisplayName("iPhone XS Max")
      }
   }
}
#endif
```

// rawValue를 쓰는게 불편. 아마도 정식에서는 enum 같은걸로 바로 붙일 수 있지 않을라나

// https://www.hackingwithswift.com/quick-start/swiftui/how-to-preview-your-layout-in-different-devices



#### * 상태 이용하기

- 선언형 vs 명령형 프로그래밍
- Reactive 스타일 = 선언형 프로그래밍 스타일
    - 명령형은 하나하나 열거하는데 반해 , 선언형은 결국 뭘 하고 싶은지를 정해놓는다고 생각하면 될 듯.
    - 예를 들어 식당에 가서 밥을 먹으려고 하면...
    - 명령형은 식당에 간다 -> 둘러본다 -> 자리를 확인한다 -> 인원수에 맞는지 체크한다 -> 자리에 가서 앉는다.
    - 선언형은 식당에서 인원수에 해당하는 인원이 앉을 수 있는지 물어본다. 

    - (-_- 설명이 뭔가 이상하지만...)
    - 자세한건 Reactive 쪽을 살펴보는게...


- 암튼 Binding 을 이제 이용할 수 있게 되었음.
@State 로 변수 만들고, 각 UI에서 binding 지원하는 곳에서 $변수 로 세팅 가능, 사용은 그냥 변수 이름으로 사용 할 수 있음 

```swift
struct ContentView : View {
    @State var showGreeting = true

    var body: some View {
        VStack {
            Toggle(isOn: $showGreeting) {
                Text("Show welcome message")
            }.padding()

            if showGreeting {
                Text("Hello World!")
            }
        }
    }
}
```

@State 를 이용해서 상태값을 활용할 수 있게 됨

- [ ] Toggle 안에는 $showGreeting 인데 if 에는 showGreeting이 바로 들어감. 무슨 차이일까?


#### Picker 사용
```
struct ContentView : View {
    var dateFormatter: DateFormatter {
        let formatter = DateFormatter()
        formatter.dateStyle = .long
        return formatter
    }

    @State var birthDate = Date()

    var body: some View {
        VStack {
            DatePicker(
                $birthDate,
                maximumDate: Date(),
                displayedComponents: .date
            )

            Text("Date is \(birthDate, formatter: dateFormatter)")
        }
    }
}
```

#### Gesture 달기

```
Image("example-image")
    .tapAction(count: 2) {
        print("Double tapped!")
    }
```

```
struct ContentView : View {
    @State private var scale: Length = 1.0

    var body: some View {
        Image("example-image")
            .scaleEffect(scale)

            .gesture(
                TapGesture()
                    .onEnded { _ in
                        self.scale += 0.1
                    }
            )
    }
}
```


#### 뷰 생명 주기 이벤트 받기 (appear / disappear)

```
struct ContentView : View {
    var body: some View {
        NavigationView {
            NavigationButton(destination: DetailView()) {
                Text("Hello World")
            }
        }.onAppear {
            print("ContentView appeared!")
        }.onDisappear {
            print("ContentView disappeared!")
        }
    }
}

struct DetailView : View {
    var body: some View {
        VStack {
            Text("Second View")
        }.onAppear {
                print("DetailView appeared!")
        }.onDisappear {
                print("DetailView disappeared!")
        }
    }
}
```

.onAppear { } 
.onDisappear { }

활용해서 사용 가능 