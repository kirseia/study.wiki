##### 2024. 12
- [iPhone 16 시리즈에 추가된 캡쳐 버튼 기능 대응하기](https://qiita.com/mashunzhe/items/4b04c5afeff16fc56fad)
- [SwiftUI에서 인터랙티브 푸시 네비게이션 사용하기](https://green1229.tistory.com/532)
- [화면 절전 모드 처리 SwiftUI modifier](https://qiita.com/dlxsmd/items/d535d56f74199a41cf34)
- [onAppear와 task의 차이와 구분 - SwiftUI](https://qiita.com/uhooi/items/54c4bbdf80f1551cd319)
- [Cursor로 iOS 앱 개발해보기](https://qiita.com/dokozon0/items/9dc10f90269d83e729e7)
  - 핫리로드까지 연결하면... xcode 대신에도 개발이 가능은 하겠는데 아직 모르겠음. 
- [외부 url 이미지를 개발 단계에서는 대체해보기](https://qiita.com/zrn-ns/items/6d6006802048c507bd19)

- [오랜만에 다시 정복해보기 - 좋은 코드 작성하기](https://qiita.com/alt_yamamoto/items/25eda376e6b947208996)

##### 2024. 11
- [@unchecked, @preconcurrency, @retroactive](https://eunjin3786.tistory.com/670)

##### 2024. 9
- iOS - MeshGradient
  - [1](https://developer.apple.com/documentation/SwiftUI/MeshGradient)
  - [2](https://www.rudrank.com/exploring-swiftui-animating-meshgradient-text-ios-18/)
  - [3](https://www.rudrank.com/exploring-swiftui-animating-mesh-gradient-with-colors-in-ios-18/)

- [iOS - Hang 추적하기](https://green1229.tistory.com/508)

##### 2024. 8
- [Swift - 주석 종류](https://qiita.com/npooh/items/b118eb36c9432d591b15)
  - // ???: (잘 모르는 함수, 취지 기록 용... , // !!!: (주의가 필요한 코드)
- [Swift - TaskLocal](https://eunjin3786.tistory.com/652)
- [SwiftUI - AnyLayout](https://green1229.tistory.com/503)

- SwiftUI - ObservableObject -> @Observable 로 migration 하기 (아래는 참고 문서)
  - https://www.avanderlee.com/swiftui/observable-macro-performance-increase-observableobject/
  - https://eunjin3786.tistory.com/search/observable
  - https://useyourloaf.com/blog/migrating-to-observable/
  - https://developer.apple.com/documentation/swiftui/migrating-from-the-observable-object-protocol-to-the-observable-macro
  - https://xerathcoder.tistory.com/274

- [SwiftUI - Preferences](https://eunjin3786.tistory.com/630)
   - [참고](https://talk.objc.io/episodes/S01E409-environment-preference-updates)
- [SwiftUI - ScenePhase / AppDelegate](https://www.jessesquires.com/blog/2024/06/29/swiftui-scene-phase/)

- PyTorch -> CoreML 변환 시 참고한 문서들
  - https://rockyshikoku.medium.com/convert-rmbg1-4-to-core-ml-model-2e226f053c2b
  - https://github.com/Picsart-AI-Research/MI-GAN - 여기에 있는 변환 script 들 참고해서 작업했음. 
  - https://apple.github.io/coremltools/docs-guides/source/image-inputs.html
  - https://apple.github.io/coremltools/source/coremltools.converters.mil.input_types.html 

  - 까먹을까봐 쓰는 것
    - conda 써서 환경관리하기. pytorch-to-coreml 같은 이름으로 만들어서 같이 관리해도 될 듯. coremltools, torch, torchvision 등등 버전 관리에서 벗어나자;
    - 입력, 출력 관리가 핵심.
    - 결과물을 빠르게 비교할 수 있는 방법 및 성능 비교할 방법을 잘 만들어둬야 함.

##### 2024. 7
- [SwiftUI - Create custom visual effects (feat. WWDC 2024) - ripple shader effects](https://green1229.tistory.com/492)
- [[Swift] Typed throws](https://zeddios.tistory.com/1414)
- [SwiftUI - ViewThatFits](https://green1229.tistory.com/490)
- [Infinite Four-Direction Scrollable Pager with SwiftUI](https://fatbobman.com/en/posts/developing-an-infinite-four-direction-scrollable-pager-with-swiftui/)
- [Demystify SwiftUI containers (feat. WWDC 2024) 한글](https://green1229.tistory.com/489)
- [Pytoch(.pt) 파일 CoreML로 변환하기](https://qiita.com/irohaniohedo/items/11ac0364fb7e46be4c6a)
- [Flutter - 앱 세팅하기 정리](https://qiita.com/ka2goro/items/7eb79c9fe75ce86d801d)
- [Flutter - Future.wait 대신 Future<T1,T2> wait 을 사용하기](https://qiita.com/ShioSyakeYakiNi/items/bc428e1bd1207d0e5bb4)
- [What's new in SwiftUI (feat. WWDC 2024)](https://green1229.tistory.com/488)
  - wwdc24 보다가 놓쳤던게 보여서 링크, shader 를 미리 컴파일 해서 쓸 수 있게 되다니 좋다!

##### 2024. 6
- [Flutter - UI 관련 지식](https://qiita.com/suga_slj/items/b87b64f901c3a892a3ee)
- [iOS18 Translation API](https://www.appcoda.com/translation-api/)
- [WWDC24 Recap](https://www.kodeco.com/45338637-wwdc-2024-recap)
- [iOS18 에 추가되는 SwiftUI 기능들](https://www.appcoda.com/swiftui-ios-18/)
- [WWDC24 - 세션 모음](https://developer.apple.com/wwdc24/sessions/)
  - #1일차
  - [Bring your app’s core features to users with App Intents](https://developer.apple.com/videos/play/wwdc2024/10210/)
    - App Intents framework 설명 - intents, entities, queries... 
    - AppIntent 를 (단축어) 받아들 일 수 있게 코드를 작성하는 법. 어떤 Paramter 를 받고, 앱을 실행할지 여부를 정하고, 어떤 동작을 하고, 어떤 결과를 return 하고...
    - 제어센터에 추가하는 방법, 검색에 노출하는 방법 등등.

  - [Bring your app to Siri](https://developer.apple.com/videos/play/wwdc2024/10133/)
    - 개인화된 화면 인식, 더 자연스러운 목소리, 더 풍부한 언어 이해. 
    - 앱 간의 액션을 위해 app intents 를 더 만들었다. 12개 도메인으로 일단 시작. (사진, 메일 등등)
    - 어제 누구랑 찍은 사진을 어떤 앱으로 필터를 적용해줘. 같은 명령이 가능해짐. 
    - assistant schemas -> @AssistantEntity(schema: ...) 로 시작해서 작성 가능. 
    - 개인화된 context 처리 가능. (내 사진에 있는 뭔가를 검색해서 앱을 연다거나...)

  - [Meet Swift Testing](https://developer.apple.com/videos/play/wwdc2024/10179/) ☆
    - Building Blocks - 테스트 생성시 XCTest 대신에 SwiftTesting 을 선택해서 만들어야 함. 
    - import Testing, 그리고 @Test 로 테스트를 만들기. async / throws 지원. 결과 체크는 #expect() 로 한다.
    - 정리 -> 테스트 함수는 @Test , 결과 체크는 #expect() 로
    - 결과를 상세히 보여준다... ! 굳!
    - #require() 로 not nil 체크, 
    - 조건 줄 수 있음. @Test("제목", .enabled() , .disabled(), .timeLimit(.minute(3)) 등등
    - @Suite 로 그룹화 가능 
    - @Test(arguments: []) 로 여러 번 반복한 Input을 테스트 가능 함. - 반복이 아니라 동시에 돌아감 = 테스트 시간 단축 (!!!)
  - [Migrate your app to Swift 6](https://developer.apple.com/videos/play/wwdc2024/10169/) 
    - 기존 앱을 Swift6 으로 리팩토링 하는 과정을 보여줌. 
    - concurrency check 는 complete 로 해서 발생하는 워닝들을 정리, 
    - global shared 변수 같은거는 read-only 로 바꾸거나, global actor (예- @MainActor) 로 바꿔준다. 또는 nonisolated(unsafe) 로 한다.
    - best 는 read-only 로 처리. (가능하면)
    - 다른 thread 로 데이터를 넘기려면 sendable 로 만들필요가 있음. 
      - 내부 변수가 접근 불가하거나 하면 nonisolate(unsafe) 체크를 붙여줄 수도 있음. 그게 아니면 내부 변수도 sendable 로 만들기. 

  - [SwiftUI essentials](https://developer.apple.com/videos/play/wwdc2024/10150/)
    - SwiftUI 간단히 소개. 기존에 알던 사람은 굳이 안봐도 될 듯. 
    - Text().contentTransition(.numericText(value: ...)) 

  - [What’s new in StoreKit and In-App Purchase](https://developer.apple.com/videos/play/wwdc2024/10061/) ☆
    - SubscriptionStoreView() / group / marketingCOntent - feture 등등을 추가해줄 수 있음. 
    - 어떻게 디자인 할 수 있는지 옵션들 보여주고 있음. 
    - win-back offer (이전 구입자/구독자에게 연장을 위한 프로모션 같은거) 제공 처리 가능 
    - storekit2 - ios 15 부터 가능!

  - [What’s new in SwiftUI](https://developer.apple.com/videos/play/wwdc2024/10144/) ☆
    - 아래에 새로운 view 들이 추가되었음
    - TabView() 
    - ControlWidget() - 제어센터에 추가될 수 있는 위젯 
    - TableView()
    - MeshGradient()
    - ...
    - @Previewable @State 가 추가되어 preview 에서 @state 를 바로 사용가능해졌다.
    - 스크롤 관련해서도 추가된게 많음. (scroll position 으로 동작 처리 같은거) 
    - TextRenderer - 텍스트에 metal / shader 등의 처리 가능 
    

  - [What’s new in watchOS 11](https://developer.apple.com/videos/play/wwdc2024/10205/)
    - Live Activities 를 워치OS 에서 보여줄 수 있게 됐음.
    - interactive widget 도 사용가능해졌음. 
    - double tap 액션이 추가됨. 화면에서 누르면 main 기능을 (지정한) 실행할 수 있음. (워치 os 에서 사용하는 quick button 같이 사용 될 듯)
   
  - #2일차
  - [Bring expression to your app with Genmoji](https://developer.apple.com/videos/play/wwdc2024/10220/)
    - Personalized content 가 이모지 키보드에 추가됨. (스티커, genemoji ...)
    - Genmoji 이미지 기반임 (NSAdaptiveImageGlyph)
    - Square aspect ratio, multiple resolutions
    - 앱에 적용하기
      - rich text view 랑 같이 동작함. supportsAdaptiveImageGlyph 를 활성화 화면 됨 (UITextView, TextView ...)
      - NSAttributedString.DocumentType.rtfd 
      - not Unicode ! 하위호환성 고려해야함. 

    - Genemoji 는 이모지 키보드로 생성되어 입력될 수 있고 (별도 api 는 없는듯) 그 값은 rtfData 로 읽고 쓰여짐. 
    - 이미지로 변환 가능하니까 생성 이미지를 따로 쓸 수는 있을 듯. 

  - [Enhance your UI animations and transitions](https://developer.apple.com/videos/play/wwdc2024/10145/)
    - View Navigation 할 때 hero 처럼 애니메이션 처리 가능해짐. 
      - SwiftUI - .navigationTransitionStyle() 그리고 .matchedTransitionSource(id: ,in: )으로 가능.
    - view appear / disappear 순서 정리 잘 되어있음. (Appearance callbacks 내용) 
    - uikit 에 swiftui 처럼 애니메이션 적용이 가능해짐. (레이어 적용 구조가 바뀐 듯...) 

  - [Extend your app’s controls across the system](https://developer.apple.com/videos/play/wwdc2024/10157/)
    - 제어센터에 WidgetKit 을 사용할 수 있게 되었음. 
    - 토글 / 버튼 2가지 타입으로 제어 가능해짐. (슬라이더는...? -_-?)
    - symbol / title / value 3가지 정보를 제공 가능
    - StaticControlConfiguration ... 
    - 미리 정의된 형식으로 만들면 제어센터, 위젯, 상단 라이브 액티비티 다 적용...?  할 수 있음. (별도 구현 필요)
    - 기존 위젯처럼 configuration 제공 가능, 액션 버튼으로 특정 동작을 On / off 할 수 있음. (controlWidgetActionHint)

  - [Get started with Writing Tools](https://developer.apple.com/videos/play/wwdc2024/10168/)
    - 텍스트뷰의 기능 (복사, 삭제 등의 툴팁 기능)에 writing tools 가 추가 됨.
    - 교정, 요약 등 가능.
    - TextKit2 에 delegate 같은걸로 사용 가능 여부나, writingTools enter / exit 체크 할 수 있고, 기능 제한을 할 수 있음. 
    - 교정 / 요약 기능이 별도 API로 오픈되어있지는 않은 듯 

  - [Go further with Swift Testing](https://developer.apple.com/videos/play/wwdc2024/10195/)
    - Meet Swift Testing 세션에 이어진 내용.
    - error cache -> #expect(throws: AAAError.specificError) ...이런식으로 처리 가능. 
    - known issues -> withKnownIssue { }
    - parameter 넘기는 것, multiple types 을 넘길 수 있음. zip(2개 타입) 넘기면 -> 2개 조합을 (combination) 다 테스트 함. 
    - @Suite 는 다른 @Suite 를 포함할 수 있음. 
    - @Tag 로 결과 구분 도와줌
    - @Suite('', .serialized) 로 한번에 패러럴 막을 수 있음, await confirmation() 으로 async 함수 테스트 가능 

  - [What’s new in App Intents](https://developer.apple.com/videos/play/wwdc2024/10134/)
    - Sportlight integration
      - CSSerchableItem - indexedEntity 추가. 스팟라이트에 검색 결과가 노출되고, siri가 이해하고 찾을 수 있게 도와줌 
      - TrailEntity ... 
    - Entities and files
       - Transferable 을 통해서 다른 앱에 데이터 전달이 가능해짐. (예시는 운동앱에서 운동 통계/요약 등등을 png / txt 등으로 전달해서 메모장에 쓰는 형태)
       - WWDC22 에서 Transferable 을 찾아볼 수 있음. 
       - AppIntent 구현으로 다른 앱에서 보낸 데이터를 어떤 타입을 받을지 정해서 받는 동작을 구현할 수 있음. 
    - Universal links
       - URLRepresentableEntity/Enum/Intent 3가지가 추가. 
  
  - #3일차
  - [Build a great Lock Screen camera capture experience](https://developer.apple.com/videos/play/wwdc2024/10204/)
    - 기기 잠금 상태에서 촬영을 할 수 있는 (기존 기본 카메라처럼) capture extension 이 추가됨.
    - 잠금 상태에서 촬영은 보안이 잘 이뤄진 상태에서 진행된다 (사진 영역 분리, 네트웍 안됨, shared preferences 접근 안됨 등)
    - (뭘 할 수 있을지 아이디어가 떠오르진 않네...;)

  - [Build multilingual-ready apps](https://developer.apple.com/videos/play/wwdc2024/10185/)
    - text.localizedStandardRange(of: search) 이런식으로 언어별로 다른걸 처리
    - typesettingLanguage
    - formatted

```
let nameComponents = PersonNameComponents
  (givenName: "瑗珺", familyName: "汪", nickname: "珺珺")

// Short Name (respects settings like “Prefer Nicknames”)
let shortName =   nameComponents.formatted(.name(style: .short)) // 珺珺

// Abbreviated Name (can be used for monograms)
let monogram =   nameComponents.formatted(.name(style: .abbreviated)) // 汪
```

  - [Discover Swift enhancements in the Vision framework](https://developer.apple.com/videos/play/wwdc2024/10163/)  
    - 기존 visionkit 그냥 소개. (api 문서에는 ios18에서 새로 만들어졌다고 하는데 겉은 비슷, 내부적으로 개선이 된 것으로 보임)

  - [Meet the Translation API](https://developer.apple.com/videos/play/wwdc2024/10117/)
    - [Translation.framework 추가](https://developer.apple.com/documentation/Translation) - 17.4에 추가됐고, 기능 추가 됨. 
    - 17.4에 swiftui 에 .translationPresentation(isPresented: $show, text: inputText) 이런게 추가됐었음. 
    - TranslationSession 은 on-device model 임. 
    - [번역할 때 configuration 세팅으로 번역하기](https://developer.apple.com/documentation/swiftui/view/translationtask(_:action:))
    - [view appears 할 때 번역하기](https://developer.apple.com/documentation/swiftui/view/translationtask(source:target:action:)) 
    - 위 2가지로 매우 빠르게 번역 처리를 할 수 있을 듯
    - simulator 말고 기기를 써서 개발해라. 이게 best practice
  
  - [Demystify SwiftUI containers](https://developer.apple.com/videos/play/wwdc2024/10146/)
    - Custom layout 관련, ForEach(subviewOf: ), ForEach(sectionOf ), Group(subviewOf: ) <- 새로 추가 됨. 
    - Environment values (flow down), preference values (flow up) (여긴 기존)
    - Ccontainer values (stay contained) <- 새로 추가 됨.

 
  - [What’s new in SF Symbols 6](https://developer.apple.com/videos/play/wwdc2024/10188/)
    - animation presets 추가, wiggle, rotate, ... 
    - color variables 
    - 새로운 feature는 sf symbols 6 앱에서 확인가능. + 새로운 symbols 추가 
 
 
  - [What’s new in location authorization](https://developer.apple.com/videos/play/wwdc2024/10212/)
    - CLServiceSession ! 임시로 권한을 획득하기 위해서...? 

  - [Support semantic search with Core Spotlight](https://developer.apple.com/videos/play/wwdc2024/10131/)
    - 자연어로 검색했을 때 의미에 따른 (비슷한 의미까지) 검색이 가능하게 만들려면 어떻게 할 것인가..를 설명해줌. 
    - Searchable content donation - (텍스트, 미디어에 의미 검색이 잘 동작함.)
      - CoreSpotlightDelegate extension 을 추가해서 만들 수 있음. 

  - [Design App Intents for system experiences](https://developer.apple.com/videos/play/wwdc2024/10176/)
    - Anything your app does should be an App Intent
    - Get / Edit / Create / Delete / Open . 이렇게가 주요 기능 속성 
      - 하나의 기능을 여러 intent 로 만들지 말 것, 동작을 intent로 만들지 말 것 (swipe down something, cancel something...)
    - App Intents 구조 만들기 : Parameter Types / Options/Required parameters / Toggles / Open Intents  



  - #4일차
  - [Get started with Dynamic Type](https://developer.apple.com/videos/play/wwdc2024/10074/)
    - Accessibility audit tools 이 있음. 폰트 커졌을 때 잘리는거나, 음성 안내를 위한 text label 이 빠졌을 때 알려줌. 
    - dynamic layout 도 고려할 필요 있음. (크기 커졌을 때 공간이 부족하면 다른 레이아웃을 쓴다거나)
    

---

 
- Flutter [로그 기록하기 정리 + Firebase Crashlytics/Analytics](https://qiita.com/DiegoHonda/items/253e275c395bb068912e)
- [What's new? Swift 5.10](https://www.hackingwithswift.com/articles/267/whats-new-in-swift-5-10)
- [What's new? Swift 6.0](https://www.hackingwithswift.com/articles/269/whats-new-in-swift-6)

##### 2024. 5
- [UX - 로그인/회원가입 flow](https://blog.prototypr.io/5-best-practices-for-the-sign-up-flow-with-examples-f55832edc8a3)
- [SwiftUI - Search / searchSuggestions  / SearchScope](https://green1229.tistory.com/473)
- [SwiftUI - transformEnvironment](https://green1229.tistory.com/471)
- [SwiftUI - Data-flow](https://www.hohyeonmoon.com/blog/swiftui-data-flow)
  - ios17 기반으로 앱을 만들 수 있게 되어 @Observable 에 대해 다시 찾아봤음.
- [Flutter - MobX Cheat Sheet](https://mobx.netlify.app/guides/cheat-sheet/)

##### 2024. 4
- [Flutter로 만든 앱인지 확인하기 - only android](https://qiita.com/tks_00/items/266ddfcd5dcb0d010812)

##### 2024. 3
- [자동화된 안드로이드 앱 스모크 테스트](https://firebase.blog/posts/2024/02/automated-smoke-testing-app-distribution)
  - flutter앱을 만들면 이걸 돌려볼 수 있을거 같다. 
- [DuckDB](https://duckdb.org/)
  - 머신러닝 데이터 처리를 위해서 주로 사용되는 json 기반의 db 인거 같은데 복잡하지 않은 db로 쓸 모 있을 듯 싶다.
  - [swift로 만들어진것도 있음](https://github.com/duckdb/duckdb-swift)
  - [참고1](https://www.ciokorea.com/news/291571), [참고2](https://teamblog.joonggonara.co.kr/%EB%B6%84%EC%84%9D-%EC%B9%9C%ED%99%94%EC%A0%81%EC%9D%B8-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%A0%88%EC%9D%B4%ED%81%AC%EB%A1%9C-%EC%A7%84%ED%99%94%ED%95%98%EA%B8%B0-a5e538782d8a)
- [iOS - MainActor](https://fatbobman.com/en/posts/swiftui-views-and-mainactor/)
- [Flutter - AppIcon iOS/안드로이드 동시 대응하기](https://qiita.com/Hackenbacker/items/eeb644abfe2c41bf2121)
- [Flutter - 화면 캡쳐 막기](https://qiita.com/Harx02663971/items/959e8c176625e8e27edb)
- Flutter 스터디 순서 (이렇게 진행 중)
  - (1) [공식 자료 - Flutter First](https://codelabs.developers.google.com/codelabs/flutter-codelab-first?hl=ko#0)
  - (2) [Dart 언어 스터디 기초 - 무료](https://www.inflearn.com/course/dart-%EC%96%B8%EC%96%B4-%EC%9E%85%EB%AC%B8)
  - (3) [SwiftUI 개발자를 위한 Flutter](https://docs.flutter.dev/get-started/flutter-for/swiftui-devs)
    - 아직 잘 모르겠지만 뷰가 어떤식으로 그려지는지 빠르게 스케치
  - (4) [노마드코더 Dart 스터디 - 무료](https://nomadcoders.co/dart-for-beginners/lobby)
  - (5) [노마드코더 Flutter 스터디 - 무료](https://nomadcoders.co/flutter-for-beginners/lobby)

  - 여기까지 하고 나서 바로 앱 개발하면서 배울 생각.

- [Swift 5.10 정리](https://green1229.tistory.com/458)
- [Flutter; iPhone 실 기기에서 돌려보기](https://qiita.com/kanatatsu64/items/bd33c85fbf890743cfc5)
- [UniversalLinks 설정 및 오류 대응](https://qiita.com/KaitoKudou/items/5cc3849b46e73f3a33f8)
- [ITMS-91053: Missing API declaration](https://developer.apple.com/videos/play/wwdc2023/10060)
  - [1](https://medium.com/@kyuchul2/app-store-%EC%9D%B4%EC%8A%88-itms-91053-missing-api-declaration-391c748c6072), [2](https://dev.classmethod.jp/articles/received-email-warning-privacy-manifest/)
  - 3월 13일부터 개발자에게 안내, 5월 1일부터는 대응하지 않으면 심사 통과 안됨. 이라고 함. 
  - 다음 패치 부터는 대응 준비해야함.

- [SwiftUI View 숨기는 방법들](https://qiita.com/uhooi/items/2f980e7a10167fae2aa6)
  - if 로 분기하면 아예 사라지고, hidden 하면 공간은 차지하고 보이기만 안보임. opacity 0.0 과 동일. 
  - opacity 값에 따라 탭 판정이 다른게 재미있음. (opacity 가 점점 낮아짐에 따라 버튼 영역이 작아지는게 신기)
- [Xcode 15 통합 로깅 시스템(Unified Logging System)과 Macro](https://minsone.github.io/swift-unified-logging-system-and-macro)
- [Meet the Screen Time API (WWDC21)](https://green1229.tistory.com/456), [2](https://green1229.tistory.com/457)

##### 2024. 2
- [SwiftUI - ScrollView 컨텐츠가 작을 때는 스크롤을 제한하기, iOS 16.4> ](https://qiita.com/SNQ-2001/items/ccb80e0b9433a5907cbd)

##### 2024. 1
- [Cinematic Framework를 활용해서 Depth 처리하기](https://qiita.com/fuziki/items/24c8b08d7ffc63d76d2a)
- [iOS 16의 새로운 SwiftUI 기능 정리](https://qiita.com/mashunzhe/items/0ed36d8a6de7c56b1d34)
  - iOS 17이 나왔지만 까먹어서 다시 정리할 겸 올림. 
- [withAnimation(_:completionCriteria:_:completion:)](https://developer.apple.com/documentation/swiftui/withanimation(_:completioncriteria:_:completion:)), [2](https://qiita.com/SNQ-2001/items/1caf406b3eff5039eeca)
  - 드디어 swiftui 에서도 애니메이션 끝나는 타이밍을 알 수 있게 되었다.
- [SwiftUI로 동적 뷰 레이아웃 구성하기](https://green1229.tistory.com/440)
  - alignmentGuide 를 이용한 동적 레이아웃 구성, lazy vgrid 나 uikit 의 scrollview 구성과 비교하면 모든 뷰가 한번에 로드되어 갯수가 많을 때 문제 있을 수 있음. 
- [A simple fastlane setup for solo indie developers](https://www.jessesquires.com/blog/2024/01/22/fastlane-for-indies/)
- [Interactive Widgets With SwiftUI](https://www.kodeco.com/43771410-interactive-widgets-with-swiftui)
- [SwiftUI - .redacted()](https://www.avanderlee.com/swiftui/redacted-view-modifier/), [2](https://green1229.tistory.com/279)
- [Stoke image border](https://stackoverflow.com/questions/74181654/stroke-image-border-in-swiftui)
  - vision library 를 활용해 외곽선 (contour)를 따와서 stoke 를 처리하는 방식이 꽤 재밌음.
- [SensoryFeedback](https://developer.apple.com/documentation/swiftui/sensoryfeedback), [2](https://velog.io/@miiiro/SwiftUI-sensoryFeedback)
- [SwiftUI에서 Shake 동작 인지처리하기](https://www.hackingwithswift.com/quick-start/swiftui/how-to-detect-shake-gestures)