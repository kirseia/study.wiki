##### 2021. 12
- SwiftUI 에서 보이는 영역 clipping 은 .clipped() 이고, 터치 영역 clipping 은 contentShape 를 사용한다. 
  - 이미지가 가로로길어서 .clipped() 를 사용해서 줄였으나 터치 영역이 다른 버튼을 침범해서 터치가 안되는 이슈가 있었음 (.clipped() 하고 .contentShape() 를 같이 사용해서 해결) 
- [SF Symbols - symbolVariant(_:) methods (from iOS15)](https://sarunw.com/posts/what-is-variant-in-sf-symbols/)
##### 2021. 11
- [Open Font License - OFL, SIL Open Font License](https://ko.wikipedia.org/wiki/SIL_%EC%98%A4%ED%94%88_%ED%8F%B0%ED%8A%B8_%EB%9D%BC%EC%9D%B4%EC%84%A0%EC%8A%A4)
  - 폰트 수정 후 판매는 금지, 상업적 이용도 가능, 저작권자 명시 필요 (라이선스 텍스트 포함 처리)
- [Disable dark mode for an entire app](https://sarunw.com/posts/how-to-disable-dark-mode-in-ios/)
- [SwiftUI 애니메이션 구현](https://medium.com/hcleedev/swift-matchedgeometryeffect-%EC%95%8C%EC%95%84%EB%B3%B4%EA%B8%B0-150da275b277)
- [Apple Login - Firebase 연동하기](https://medium.com/hcleedev/swift-apple-%EB%A1%9C%EA%B7%B8%EC%9D%B8-firebase%EC%99%80-%EC%97%B0%EB%8F%99%ED%95%B4-%EB%A7%8C%EB%93%A4%EA%B8%B0-swiftui-9e0e3106d4c5)
- [iOS 15에 추가된 기능들](https://medium.com/hcleedev/swift-swiftui%EC%9D%98-%EC%8B%A0%EA%B7%9C-%EA%B8%B0%EB%8A%A5-wwdc21-f978993830f1), [2](https://seons-dev.tistory.com/220)
   - TimelineView 때문에 찾아봄. [TimelineView 샘플](https://www.raywenderlich.com/27594491-using-timelineview-and-canvas-in-swiftui)
- Framework -> Swift Package Manager로 변환하기
  - 변환은 좀 애매, spm init 해서 source 이동처리하는게 더 빠르게 변환 가능, project 로 만드는건 deprecated 됐음.
  - [만들기1](https://eunjin3786.tistory.com/110) , [만들기2](https://jiseobkim.github.io/swift/2021/07/31/swift-SPM-%EB%A7%8C%EB%93%A4%EA%B8%B0.html)
- [Dark mode best practices](https://blog.prototypr.io/dark-mode-ui-best-practices-8101782de93f)
- [CoreData Performance Tips](https://www.avanderlee.com/swift/core-data-performance/)
  - [CoreData Setting up - Cloudkit](https://developer.apple.com/documentation/coredata/mirroring_a_core_data_store_with_cloudkit/setting_up_core_data_with_cloudkit)
- [CoreData Database types - private / shared / public](https://medium.com/apple-developer-academy-federico-ii/icloud-share-data-between-different-users-ec5111bfbd4a)

##### 2021. 10
- [Swift 핵심 정리](https://www.hackingwithswift.com/articles/242/learn-essential-swift-in-one-hour)
- [SwiftUI - A/B 에서 A의 뷰 사이즈를 B 사이즈와 동일하게 맞추기](https://www.swiftbysundell.com/questions/syncing-the-width-or-height-of-two-swiftui-views/)
- [앱 추적 허용하기 설정](https://qiita.com/nkekisasa222/items/d14dbc84e03e95d1ff5d)
- [KeyPath](https://sarunw.com/posts/what-is-keypath-in-swift/)

##### 2021. 9
- [SwiftUI Bottom Sheet](https://sarunw.com/posts/bottom-sheet-in-ios-15-with-uisheetpresentationcontroller/#basic-usage)
  - iOS 15 부터 지원하는 기능 
- [Swift Algorithm](https://github.com/apple/swift-algorithms), [Swift Collections](https://github.com/apple/swift-collections) - [활용](https://eunjin3786.tistory.com/424)
- [iOS CPU Exception 대응](https://swiftrocks.com/debug-cpu-exceptions-xcode-energy-reports)
- [애플워치 Runtime Session 관련 정리](https://yukblog.net/extended-runtime-sessions-force-invalidated/)
- [Swift 에 추가된 Actor](https://zeddios.tistory.com/1290)
  - race condition 을 막기 위한 것, class 대신 actor 를 쓰고, 사용시 async/await 와 함께 쓰게 된다.
- [iOS 15에 추가된 SwiftUI 'task' 기능](https://zeddios.tistory.com/1306)
  - 뷰가 나타날때 비동기 작업을 수행하는 블럭, 기존 onAppear 는 뷰 주기 때문에 까다로운 부분이 있음 
- [iOS 13 에서 onChange(of: perform:) 사용하기](https://eunjin3786.tistory.com/412)
- [Nested View Alert in same View - SwiftUI](https://sarunw.com/posts/how-to-show-multiple-alerts-on-the-same-view-in-swiftui/)
- [SwiftUI - @ViewBuilder](https://eunjin3786.tistory.com/403) 
  - Group / AnyView 대신에 @ViewBuilder 를 활용하자
- [SwiftUI Alert](https://sarunw.com/posts/how-to-present-alert-in-swiftui-ios13/)
- [SwiftUI 에서 debug pring 사용하기](https://sarunw.com/posts/how-to-do-print-debugging-in-swiftui/)
- [앱스토어에서 유료앱을 판매하기 - 통신판매업 신고, 사업자 등록번호 필요](https://eunjin3786.tistory.com/406)
- [다크모드를 이해가기 위한 디자인 가이드 1](https://brunch.co.kr/@dnwhdrb98/7) , [2](https://tech.socarcorp.kr/design/2020/07/10/dark-mode-01.html)
- [개발 더 잘하기, 중급자로 가기 위한 8가지 방법](https://software-creator.tistory.com/33)

##### 2021. 8
- [SwiftGen tutorial](https://www.raywenderlich.com/23709326-swiftgen-tutorial-for-ios)

##### 2021. 7
- [TextKit2](https://zeddios.tistory.com/1292)
  - 이건 나중에 꼭 다시 읽어봐야할 듯... 
- [SPM 만들기 / 공유하기 / 사용하기](https://www.appcoda.com/swift-packages-swiftui-views/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+appcoda+%28AppCoda%3A+Your+iOS+Programming+Community%29)
- [SKStoreReviewController 사용](https://iiroalhonen.medium.com/asking-for-reviews-in-ios-14-apps-b0aaf3a34988)
  - 앱 리뷰는 사용자가 만족스러워 하는 시점을 체크해서 (앱 실행 횟수라던가, 특정 이벤트 n회 반복시 등) 리뷰 요청을 하도록 해야 함

##### 2021. 6
- [SwiftUI - .refreshable modifier 추가 (ios15)](https://www.swiftbysundell.com/articles/making-swiftui-views-refreshable/)
  - async / await 구문을 활용해서 refreshable 이 추가됐음 
  - 환경변수 - @Environment(\.refresh) private var action - 도 추가됨 
- [CLLocationButton 공식문서](https://developer.apple.com/documentation/corelocationui/cllocationbutton), [활용](https://sarunw.com/posts/location-button/)
  - 위치 정보 일회성 요청에 대한 새로운 버튼이 iOS15에 추가됨, 매번 위치 정보를 요청하기 좋음, 한번 거절해도 사용자가 다시 탭하면 다시 물어봐준다.
- [Custom Type Codable 만들기](https://www.swiftbysundell.com/articles/customizing-how-a-type-is-encoded-or-decoded/)
  - CodableByTransform extension 으로 만들어서 좀 더 쉽게 처리
- [SwiftUI - SearchBar 추가하기](https://www.appcoda.com/swiftui-searchable/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+appcoda+%28AppCoda%3A+Your+iOS+Programming+Community%29)
  - .searchable(...) modifier 를 통해서 쉽게 구현 가능
- [접근성 구현 - iOS15](https://blog.prototypr.io/how-ios-15-will-improve-accessibility-f136cde2cf6e)
  - xcode 프리뷰에서도 접근성 미리 보기 가능해졌고, 새로운 접근성 관련 기술 / 함수가 추가됨
- [애플 건강링 3가지 데이터 접근](https://crunchybagel.com/accessing-activity-rings-data-from-healthkit/)
- [AsyncImage - (ios15 이상)](https://www.appcoda.com/asyncimage/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+appcoda+%28AppCoda%3A+Your+iOS+Programming+Community%29)
- [Apple Watch Complication Templates](https://blog.drkaka.com/apple-watch-complication-templates-f78b75a80bb1)
- [Firebase App Check - 앱 보안 확인](https://firebase.google.com/docs/app-check)
- [Firebase Fastlane으로 iOS 앱 배포](https://firebase.google.com/codelabs/appdistribution-udid-collection#0)

##### 2021. 5
- [아기개발자의 성장일기 - 접근성 정리](https://eunjin3786.tistory.com/category/%F0%9F%8D%8F/Accessibility)
- [CoreGraphics Pattern](https://www.raywenderlich.com/21462527-core-graphics-tutorial-patterns)
- [Apple Watch Haptic feedback](https://zeddios.tistory.com/1263)
- [접근성 - 다이나믹 타입 폰트](https://medium.com/flawless-app-stories/embracing-the-dynamic-type-d8df6701aa19) - [more](https://eunjin3786.tistory.com/363)
- [Playground 에서 swiftUI 를 프리뷰 하는 법](https://www.swiftbysundell.com/tips/rendering-a-swiftui-view-in-a-playground/)
- [Resource SPM](https://zeddios.tistory.com/1059) [2](https://useyourloaf.com/blog/add-resources-to-swift-packages/)
- [thread safety in swift](https://swiftrocks.com/thread-safety-in-swift)
- [iOS Search API](https://zeddios.tistory.com/1255) [2](https://zeddios.tistory.com/1257)

##### 2021. 4
- [WatchKit App / WatchKit App Extension 차이?](https://stackoverflow.com/questions/52687924/ios-watchos-what-is-the-difference-between-watchkit-app-and-watchkit-app-exten)
- [info.plist privacy 설정 오류 - 테스트용이라고 해도 12글자 이하를 쓰면 에러남](https://stackoverflow.com/questions/37863093/exception-nsinvalidargumentexception-nshealthupdateusagedescritption/42519744)
- [Resources for learning SwiftUI](https://www.jessesquires.com/blog/2021/04/07/resources-for-learning-swiftui/)
- [인앱 결제 라이센스 처리(검증)](https://swiftrocks.com/creating-a-license-system-for-paid-apps-in-swift)
- [Color & Contrast](https://zeddios.tistory.com/1238)

##### 2021. 3
- [Async ImageLoader - combine](https://www.vadimbulavin.com/asynchronous-swiftui-image-loading-from-url-with-combine-and-swift/)
- [Combine discover - 아티클 모음](https://www.swiftbysundell.com/discover/combine/)
- [접근성 지원구현](https://sungdoo.dev/programming/accessibility-is-not-about-supporting-blind-people/)
- [맥 dmg 파일 배포하기](https://eunjin3786.tistory.com/335)

##### 2021. 2
- [SwiftUI Custom Slider](https://medium.com/better-programming/reusable-components-in-swiftui-custom-sliders-8c115914b856)
- [SwiftUI best practices](https://www.hackingwithswift.com/articles/226/5-steps-to-better-swiftui-views)
- [Realm 을 사용한 SwiftUI 개발](https://benoitpasquier.com/migrating-ios-app-swiftui-part-2-realm-database/)
- [SwiftUI View Lifecycle](https://www.vadimbulavin.com/swiftui-view-lifecycle/)
- [Fastlane 튜토리얼(?)](https://zeddios.tistory.com/837)
- [CollectionViewLayout 화면 회전시에만 invalidateLayout() 적용하기](https://github.com/oleksandrlysenkov/uicollectionview-rotation/blob/develop/UICollectionViewRotation/UICollectionViewRotation/Helpers/CollectionViewLayout.swift)
- AVAsset 파일이 슬로우모션 영상인지 확인하기 - Ref. https://medium.com/@xcadaverx/avfoundation-cmtimemapping-c3521d4da6b1
```swift
var isSlowMotionVideo: Bool {
    guard let segments = avasset.tracks(withMediaType: .video).last?.segments else {
        return false
    }

    if segments.count <= 1 {
        return false
    }

    return segments.contains { (segment) -> Bool in
        let timeMapping = segment.timeMapping
        // 0.5배속 이하의 값을 가진게 있다면
        return (timeMapping.target.duration.seconds / timeMapping.source.duration.seconds) > 2.0
    }
}
```
- [Navigation in SwiftUI](https://sarunw.com/posts/navigation-in-swiftui/)
- AVMutableCompositionTrack.scaleTimeRange 오류
```swift
let sourceTimeRange = CMTimeRange(start: .zero, duration: CMTime(value: 30, timeScale: 30))
let ratedCompositionDuraiton = CMTime(Value: 17, timeScale: 30)

try videoCompositionTrack.insertTimeRange(sourceTimeRange, of: videoAssetTrack, at: startTime)
videoCompositionTrack.scaleTimeRange(CMTimeRange(start: startTime, duration: sourceTimeRange.duration),
                                                         toDuration: ratedCompositionDuration)

이라고 했을 때 videoCompositionTrack.timeRange.duration != ratedCompositionDuration 이 나오는 경우가 간혹 있음.
예를 들어, videoCompositionTrack.timeRange.duration이 CMTime(value: 5666666667, timeScale: 1000000000)
이렇게 나오는 경우가 있는데, 크게 문제가 안되는것처럼 보이나, 이 다음 트랙을 insert 할 때 startTime 에 위 값을 반영해줘야 함
또는, 음악 트랙이 비디오 기준으로 넣어줘야 하는데 이 값을 넘는 경우 추가적인 보정이 필요하다
```

##### 2021. 1
- [SwiftUI Property Wrapper 선택법 !](https://www.hackingwithswift.com/articles/227/which-swiftui-property-wrapper)
- [Form 에서 키보드 올라왔을때 offset 작업 - SwiftUI List 가이드](https://programmingwithswift.com/swiftui-form-beginners-guide/)
- [SwiftUI Segmented Progress bar 만들기](https://scottm.medium.com/creating-a-segmented-progress-bar-in-swiftui-with-swift-playgrounds-dd91df531216)
- [iOS 앱 용량 줄이기](https://medium.com/swift2go/how-to-reduce-and-optimise-the-ios-app-size-6e241f8817e4)
- [iOS Code signing 설명](https://qiita.com/muijp/items/88567365dde2a3b3cc92)
- [SwiftUI var body 내부에서 switch 사용하는 방법들](https://izziswift.com/alternative-to-switch-statement-in-swiftui-viewbuilder-block/)
- [Multicast Delegate](https://www.vadimbulavin.com/multicast-delegate/)
    - 여러개의 delegate 를 등록하는데 array로 관리할 경우 각각의 object는 weak reference 처리하는 방법을 보여줌 (NSHashTable.weakObjects())
    - [WeakWrapper 를 활용한 방법](https://www.gregread.com/2016/02/23/multicast-delegates-in-swift/)
- iOS 보이스오버 접근성 관련 정리 [1](http://minsone.github.io/ios/mac/ios-accessibility), [2](https://hyesunzzang.tistory.com/129), [3](https://developer.apple.com/documentation/uikit/accessibility_for_ios_and_tvos/supporting_voiceover_in_your_app), [Audit 기능](https://zeddios.tistory.com/444?category=682195)
    - iOS에서 소리에 대한 접근성 개발을 해본적이 없어서 조사해봤음. 생각보다 해줘야 할게 많다.;