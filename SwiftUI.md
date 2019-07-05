#### 정리
- Code로 쉽게 Custom View를 만들 수 있게 되었음.
- preview도 쉽게 볼 수 있음

- import SwiftUI 를 하고, View를 상속받아서 만들면 됨
- PreviewProvider를 상속받아서 만든 뷰를 프리뷰 할 수 있음
- 내용을 dyanmic 하게 로드해서 테스트도 할 수 있음
- 디바이스를 종류별로 미리 설정해서 프리뷰도 할 수 있음 (iphone 8, iphone xs 등 다른 타입 2가지를 동시에 로드 가능)

- 겁나 빠르다고 함.
- Autolayout 은 SwiftUI에서 사용하지 않음, flexible box layout system을 사용함
- 아직은 UITableView 같은건 SwiftUI로 완전 대체할 수 없음
- 색이 약간 다름. dark mode / light mode에 적합하게 알아서 컨트롤 됨
- UIKit / SwiftUI 섞어서 사용 가능함 

#### 간단 공부하고 난 뒤 정리
- SwiftUI 는 기존 Xib / Storyboard / UIKit의 View만 대체하는게 아니라 앞에거 포함해서 ViewController까지 대체되는 것 같은 느낌
    - 실제 내부에서는 controller 영역은 UIViewControllerRepresentable 같은걸로 대체되긴 함
    - 근데 gesture 처리나 기존 로직 처리하던 부분 상당수가 binding 때문에 SwiftUI 내부로 들어오게 됨. 
    - SwiftUI 는 control code + view 가 합쳐지고, 작은 부분으로 쪼개서 사용할 수 있어서 코드가 더 단순해지는 듯

### 참고 자료
- [퀵 스타트](https://www.hackingwithswift.com/quick-start/swiftui)
    - [정리](https://github.com/kirseia/study/wiki/SwiftUI-Study)

- SwiftUI Data Flow
    - https://qiita.com/shiz/items/6eaf87fa79499623306a
    - https://developer.apple.com/videos/play/wwdc2019/226/

- 애플 Tutorial
    - https://developer.apple.com/tutorials/swiftui/tutorials

- [SwiftUI WWDC 세션 모음](https://developer.apple.com/videos/)
    - [Introducing SwiftUI: Building Your First App](https://developer.apple.com/videos/play/wwdc2019/204/)
        - 간단한 앱 만들면서 binding 이 왜 좋은지에 대해 (선언적 프로그래밍이 왜 좋은지) 설명
    - [SwiftUI Essentials](https://developer.apple.com/videos/play/wwdc2019/216/)
        - 간단한 앱 만들면서 View 작성법, binding, Environment 사용, TabbedView 사용 등 
        - 추천 ! 
    - [Integrating SwiftUI](https://developer.apple.com/videos/play/wwdc2019/231/)
    - [Building Custom Views with SwiftUI](https://developer.apple.com/videos/play/wwdc2019/237/)
    - [SwiftUI On All Devices](https://developer.apple.com/videos/play/wwdc2019/240/)
    - [SwiftUI on watchOS](https://developer.apple.com/videos/play/wwdc2019/219/)
    - [Data Flow Through SwiftUI](https://developer.apple.com/videos/play/wwdc2019/226/)
    - [Accessibility in SwiftUI](https://developer.apple.com/videos/play/wwdc2019/238/)


- 공부 자료
    - https://github.com/Juanpe/About-SwiftUI

