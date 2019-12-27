##### 꾸준할 수 있을것인가...
- Today I Learned (TIL)은 무리일것 같아서 월별로 -_-);

##### 2019.12
- [한글 유니코드 조합/분리](https://blog.zective.com/2016/01/21/unicode-%EA%B8%B0%EC%A4%80-%ED%95%9C%EA%B8%80-%ED%98%95%ED%83%9C%EC%86%8C-%EB%B6%84%EB%A6%AC%ED%95%98%EA%B8%B0-%EC%A1%B0%ED%95%A9%ED%95%98%EA%B8%B0/)
- [iOS 디스크 용량 부족 테스트하기](https://www.avanderlee.com/debugging/no-space-left-on-device/)
- [Context Menu Tutorial](https://www.raywenderlich.com/6328155-context-menus-tutorial-for-ios-getting-started)
- [비개발 - 2020년 팬톤 컬러](https://medium.com/sketch-app-sources/what-is-the-pantone-color-of-the-year-and-why-is-it-important-1e6f498aedc4)
- [기본으로... SOLID 원칙](https://medium.com/flawless-app-stories/s-o-l-i-d-principle-with-swift-b42f597ba7e2)
- [iOS 무선 디버깅](https://wingsnote.com/93)
- [앱 진단](https://www.avanderlee.com/workflow/fixing-crashes-bugs/)
- [InApp Rating & Review](https://medium.com/flawless-app-stories/adding-appstores-rate-and-review-feature-to-your-ios-application-5d3cecbce311)
- [UITest 할 때 시간 단축하는 법](https://medium.com/flawless-app-stories/speeding-up-automated-tests-in-ios-fdf20080710e)
- AVFoundation 의 재밌는 것... -_-)
```
AVMutableCompositionTrack.insertTimeRange 는 emptyTimeRange를 밀어내고 'insert' 된다.
emtpyTimeRange가 0~50초가 있을 때
insertTimeRange 를 10~20초 구간에 하면... 전체 timeRange는 0~10(empty), 10~20(insert된..), 20~60(empty)가 되버림
시작 시간 순서대로 insert 하지 않으면 emtpyTimeRange가 밀려나는 것을 확인할 수 있습니다...
```
- ViewController 가 최초로 보여질 때 처리
- collectionView.reloadItems 애니메이션 없이 하기
```swift
UIView.performWithoutAnimation {
    self.collectionView.reloadItemsAtIndexPaths(indexPaths)
}
```
- collectionView.scrollToItem 애니메이션 길이 조정
```swift
UIView.animate(withDuration: 5, animations: { [weak self] in
    self?.collectionView.scrollToItem(at: IndexPath(item: 10, section: 10), at: .middle, animated: false) // false 가 핵심
})
```

##### 2019.11
- [아이폰에서 개발 데이터 추출하기](https://github.com/kirseia/study/wiki/%EC%95%84%EC%9D%B4%ED%8F%B0%EC%97%90%EC%84%9C-%EA%B0%9C%EB%B0%9C-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%B6%94%EC%B6%9C%ED%95%98%EA%B8%B0)
- [SwiftUI를 이용한 UIKit View Preview만들기](https://eunjin3786.tistory.com/102)
- [Swift 에서 MARK의 의미](https://github.com/kirseia/study/wiki/Swift-%EC%97%90%EC%84%9C-MARK%EC%9D%98-%EC%9D%98%EB%AF%B8)
- [숫자 애니메이션 (공항 항공편 보드같은...?) 처리](https://eunjin3786.tistory.com/101)
- [다크모드를 위한 컬러 콘트라스트](https://github.com/kirseia/study/wiki/%EB%8B%A4%ED%81%AC%EB%AA%A8%EB%93%9C%EB%A5%BC-%EC%9C%84%ED%95%9C-%EC%BB%AC%EB%9F%AC-%EC%BD%98%ED%8A%B8%EB%9D%BC%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%9D%B4%EB%93%9C)
- [Unused image resource 찾기](https://github.com/onevcat/FengNiao)
- [Unused Code 찾는 다른 방법](https://github.com/peripheryapp/periphery)


##### 2019.10
- [SwiftUI AVPlayer - Progress Binding](https://github.com/kirseia/study/wiki/SwiftUI-%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-AVPlayer---Progress-Binding-%EC%B2%98%EB%A6%AC)
- [swiftui traits](https://medium.com/flawless-app-stories/swiftui-accessibility-traits-5fee4b56c272)
- [performance 측정하기 MetricKit](https://nshipster.com/metrickit/)
    - cpu / gpu / framerate / location / celluar condition / memory / disk io ... 
- [코드 리뷰 팁](https://soojin.ro/review/reviewer) - [무엇을 볼 것인가](https://soojin.ro/review/looking-for)
- [신규입사자 조직안착 과정](http://woowabros.github.io/experience/2019/10/11/developer-onboarding.html)
- [OpenCV](https://faith-developer.tistory.com/184)
- [UX 연구, 이름/성 보다는 FullName 을 써라](https://blog.prototypr.io/full-name-vs-first-last-name-ux-best-practice-8c2db7178fd1)

##### 2019. 9 
- [CloudKit](https://www.raywenderlich.com/4878052-cloudkit-tutorial-getting-started)
- [SwiftUI in Playgrounds](https://www.hackingwithswift.com/articles/203/how-to-use-swiftui-in-swift-playgrounds)
- [Full Text Search 하기 - SQL을 써라, Core Data는 쓰지마](https://medium.com/flawless-app-stories/how-to-use-full-text-search-on-ios-7cc4553df0e0)
- DB Query Error 찾기 - https://www.eversql.com/sql-syntax-check-validator/ 를 활요하자
- AVAudioMix 에서 fade in out 할 때 0 -> volume n 으로 하고, n -> 0 으로 하면 pop noise 발생. 0.0001 -> n / n -> 0.0001 하면 괜찮음. - 는 안괜찮음. fade in 시작하기 전까지의 볼륨을 0 으로 세팅해야 함. 
- [Text가 어떤 언어인지 검사하기 - NLLanguageRecognizer](https://nshipster.co.kr/nllanguagerecognizer/)
- 이모지는 텍스트 컬러 alpha가 적용되지 않는다 (어쩌면 당연한것) 이모지에 alpha 를 넣으려면 label.alpha 에 적용하자
- [변수/메소드 작명법](https://qiita.com/Koki_jp/items/f3d3e824f98d182d4100)
- 삽질 기록 Timer.scheduledTimer(withTimeInterval: ... , repeats: ...) 이 동작안했던 이유 
    - main thread 에서 등록하지 않아서 repeat이 되지 않았었음
- UIView animation 처리하는 다른 방법 - UIViewPropertyAnimator
    - animation cancel 이 가능함, displayLink 와 타이밍을 맞출 수 있음 
    - https://www.thinkandbuild.it/quick-guide-animations-with-uiviewpropertyanimator/
    - https://www.appcoda.com/interactive-animation-uiviewpropertyanimator/
- [CollectionView DragDelegate/DropDelegate](https://github.com/kirseia/study/wiki/Collection-TableView-with-Drag-&-Drop) - [WWDC Drag&Drop Articles](https://developer.apple.com/videos/frameworks/ui-frameworks?q=drag)
- [Testability 높은 코드 작성하기](https://eunjin3786.tistory.com/90)
    - SRP를 높이는 방법이기도 합니다.
- [Sign in with Apple 정리 - qiita](https://qiita.com/akatsuki174/items/77734fb95b74cfa5cdad)
- [개발자 채용때 어떤 점을 볼 것인가 - qiita 아티클](https://qiita.com/lovee/items/d76c68341ec3e7beb611)
- Array 합치기 (https://stackoverflow.com/questions/25146382/how-do-i-concatenate-or-merge-arrays-in-swift)
```swift
let array1 = [1, 2, 3]
let array2 = [4, 5, 6]

let flattenArray = [array1, array2].flatMap({ (element: [Int]) -> [Int] in
    return element
})
```
- Custom Transition - ViewController
    - [Basic](https://medium.com/flawless-app-stories/cool-view-controller-transitions-easy-8390bd8e378)
    - [Advance](https://medium.com/flawless-app-stories/cool-custom-view-controller-transitions-advanced-df2d0ca08029)
- [Typographic](https://medium.com/flawless-app-stories/ui-vs-print-contradictions-in-typographical-practice-1396b857bcf7)
- [URL 인코딩 옵션](https://eddiekwon.github.io/swift/2018/09/01/Encoding101/)
- [SHA1 생성하기](https://github.com/kirseia/study/wiki/sha1-key-%EC%83%9D%EC%84%B1-%EB%B0%8F-hash-%EC%B2%98%EB%A6%AC)
- [VisionKit/Metal 이용한 사진 쌓기](https://www.raywenderlich.com/3733151-photo-stacking-in-ios-with-vision-and-metal#c-rate)
- [VisionKit 이용한 고양이 /문자 인식](https://www.appcoda.com/animal-recognition-vision-framework/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+appcoda+%28AppCoda%3A+Your+iOS+Programming+Community%29)
- [ARKit 을 이용한 FaceTracking](https://www.appcoda.com/arkit-face-tracking/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+appcoda+%28AppCoda%3A+Your+iOS+Programming+Community%29)
- [Xcode 컴파일 속도 향상 팁](https://medium.com/flawless-app-stories/improve-your-xcode-swift-compile-time-d9c1d3786473)
    - var 보단 let 사용, final class 사용할 수 있으면 사용, let a = "a" 보다는 let a: String = "a" 사용 등.
- iOS 스플래시 이미지
    - os 단에서 캐시됨, uiview 의 bg color 등은 캐시 안되는데 이미지 등은 캐시됨, 삭제 후 재부팅 하고 재설치해야 캐시된 걸 삭제 가능
- [MVVM with Combine](https://www.raywenderlich.com/4161005-mvvm-with-combine-tutorial-for-ios)

##### 2019. 8
- [Xcode build 속도 빠르게](https://medium.com/flawless-app-stories/optimize-swift-build-and-compile-times-in-xcode-8a212e2e7d86)
- [URLCache 이용한 image url cache](https://gist.github.com/amosavian/a05044e57c290b5e064f4f7acfc3b506)
- [사용하지 않는 이미지 리소스 찾기](https://github.com/tinymind/LSUnusedResources)
- iOS 앱 빌드했을 때 프레임워크, 리소스, 코드가 차지하는 용량 알기 - 나이스한 방법은 없다아... 
- [PDF 문서 만들기 with PDFKit - Swift](https://www.raywenderlich.com/4023941-creating-a-pdf-in-swift-with-pdfkit)
- [Property wrappers / function builder](https://medium.com/flawless-app-stories/how-can-property-wrappers-and-function-builders-be-leveraged-d43160de338f)
- [Design patterns in swift](https://github.com/ochococo/Design-Patterns-In-Swift)
- [InAppViewDebugger](https://github.com/indragiek/InAppViewDebugger)
- 파일에 한글 검색하기 '[가-힣]+' 정규식으로 검색 
- [AVFoundation - Export 결과에 초록색줄](https://stackoverflow.com/questions/22883525/avassetexportsession-giving-me-a-green-border-on-right-and-bottom-of-output-vide)
    - width / height가 16으로 나눠지지 않는 숫자면 그럴 수 있다고 함

- [Drag & Drop](https://www.raywenderlich.com/3121851-drag-and-drop-tutorial-for-ios)
- [Carthage 프레임워크 만들기](https://medium.com/@filippotosetto/how-to-create-a-carthage-framework-8d9d65f98ac2)
- [Moya 사용하기](https://www.raywenderlich.com/5121-moya-tutorial-for-ios-getting-started)
    - Provider / Target / Endpoint로 구분, 각각의 역할을 잘 이해, 구현하면 됨
- [Push 등록하기](https://github.com/kirseia/study/wiki/Push-Device-%EB%93%B1%EB%A1%9D%ED%95%98%EA%B8%B0)
- StackView에 뷰 추가하기 
    - addSubView가 아니라 addArrangedSubview를 사용해야 함, 삭제도 removeFromView말고 removeArragedSubview를 사용하기
- [AVAssetWriterInput 사용할때 isReadyForMoreMediaData 사용](https://stackoverflow.com/questions/5877149/avassetwriterinput-and-readyformoremediadata)
    - isReadyForMoreMediaData 가 KVO라서 위 링크처럼 사용하면 좀 더 효율적 (wait 코드 같은거 없이 처리 가능함)

##### 2019. 7
- [사용하지 않은 코드 찾기 & 중복 코드 찾기 정리](https://github.com/kirseia/study/wiki/Xcode-(swift)-Unused-Code-%EC%B0%BE%EA%B8%B0-%EB%B0%8F-CPD-(%EC%A4%91%EB%B3%B5%EC%BD%94%EB%93%9C-%EC%B0%BE%EA%B8%B0))
- [사용하지 않은 코드 찾기](https://stackoverflow.com/questions/35233564/how-to-find-unused-code-in-xcode-7)
    - [Unused](https://github.com/PaulTaykalo/swift-scripts)
- 소스 중복코드 찾아내기 - 플러그인(?)
    - [CPD?PMD?](https://pmd.github.io/latest/pmd_userdocs_cpd.html)
    - [jscpd](https://github.com/kucherenko/jscpd)
- [Apple ID + Firebase 사용 - 일본어](https://qiita.com/fromkk/items/573ed96bc6a367bbf167)
- [Swift 5.1 Collection Diffing - 일본어](https://qiita.com/shiz/items/0e363219a0151d790d03)
- [Swift 5.1 변화](https://www.raywenderlich.com/4187396-what-s-new-in-swift-5-1)
- [다크모드를 위한 텍스트 컬러 계산하기 (배경색에 다른 텍스트 컬러 계산)](https://stackoverflow.com/questions/1855884/determine-font-color-based-on-background-color)
- [Date 연산 읽기 쉽게 표현하기 - Calendar 사용하기](https://www.tutorialspoint.com/how-add-1-day-to-date-in-swift)
- [NSDateFormatter 프리뷰](https://nsdateformatter.com/)
- [Xcode Cache 제거하기](https://github.com/vashpan/xcode-dev-cleaner)
- [사용하지 않는 이미지 제거하기](https://www.avanderlee.com/optimization/unused-images-clean-up/)
- [Carthage on Xcode run script build phase](https://github.com/Carthage/Carthage/issues/2613)
- [iOS Texture (metal, opengl...) 기본 컬러 포맷 - BGRA가 기본. rgba 로 하면 reorder 때문에 약간의 속도저하가 있다](https://stackoverflow.com/questions/53378966/trade-offs-between-rgba-and-bgra-formats-for-metal-textures)
- [Network Framework - 영문](https://www.appcoda.com/network-framework/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+appcoda+%28AppCoda%3A+Your+iOS+Programming+Community%29)
- [UIKeyCommend - 단축키 (영문)](https://www.avanderlee.com/swift/uikeycommand-keyboard-shortcuts/)
- [각종 포매터 정리 (영문)](https://nshipster.com/formatter/)
- [앱 정기구독 결제 관련 정리](https://blog.apphud.com/subscriptions-notifications/) , [구현](https://blog.apphud.com/swift-ui-subscriptions/)
- [Encoding/Decoding in Swift (json codable)](https://www.raywenderlich.com/3418439-encoding-and-decoding-in-swift)
- [Xcode Project Renaming](http://jslim.net/blog/2015/01/08/how-to-rename-xcode-project-thoroughly/) , [참고 2)](https://egeek.me/2015/06/07/renaming-xcode-project/), [참고 3)](https://github.com/kyle-fox/rename-xcode-files)
- [LivePhoto Extract](https://stackoverflow.com/questions/32959973/extract-video-portion-from-live-photo) , [두번째](https://stackoverflow.com/questions/32959973/extract-video-portion-from-live-photo/32985345)
- [Xcode11 변경 사항, 일본어](https://qiita.com/shtnkgm/items/0ad6367406bae2a30754)
- [CAEmitter​Layer/색종이 뿌림 효과 레이어 만들기](https://nshipster.com/caemitterlayer/)
- [PropertyWrapper - Swift 5.1에 추가되는 기능](https://nshipster.com/propertywrapper/)
- [NSObject.prepareForInterfaceBuilder()](https://developer.apple.com/documentation/objectivec/nsobject/1402908-prepareforinterfacebuilder)
    - @IBDesignable 이 있을 때 object 생성 시점에 인터페이스 빌더가 호출함, 보여지기전 세팅 할 값들을 세팅 할 수 있음 ([예제](https://www.hackingwithswift.com/example-code/xcode/how-to-render-example-content-using-prepareforinterfacebuilder))
- [TextKit](https://github.com/kirseia/study/wiki/TextKit)
- [iPad Apps for Mac](https://github.com/kirseia/study/wiki/iPad-Apps-for-Mac)
- [iOS13 디자인 추가된 것](https://github.com/kirseia/study/wiki/iOS-13-%EB%94%94%EC%9E%90%EC%9D%B8-%EA%B0%80%EC%9D%B4%EB%93%9C)
- [Notification 사용](https://medium.com/flawless-app-stories/ios-remote-push-notifications-in-a-nutshell-d05f5ccac252)
- [애플 앱스토어 앱 등록 방법](https://ithub.tistory.com/95)
- [이미지에 Tint Color 바로 반영하기](https://qiita.com/ttiger55/items/50c0870195af14ede15a)
    - 한 줄 요약 - self.imageView.tintColorDidChange() 가 호출되어야 하는데 그냥 Storyboard에서 세팅하면 안되서 코드로 호출해주면 됨. 상속 받아서 awakeFromNib을 override 한 뒤에 세팅해주면 됨
- [다크모드에서의 Color 사용](https://github.com/kirseia/study/wiki/Dark-mode-%EC%97%90%EC%84%9C%EC%9D%98-Color-%EC%82%AC%EC%9A%A9)
- [오토레이아웃에서 leadingAnchor과 leftAnchor, trailingAnchor과 rightAnchor의 차이](https://qiita.com/jbnkk40/items/db245374d1c2a3647467)
- [CollectionView Cell Reordering](https://www.ioscreator.com/tutorials/reorder-collection-view-cells-ios-tutorial)
    - 핵심은 override func collectionView(_ collectionView: UICollectionView, moveItemAt sourceIndexPath: IndexPath, to destinationIndexPath: IndexPath) 를 구현 하는 것
    - 또는 https://www.raywenderlich.com/9477-uicollectionview-tutorial-reusable-views-selection-and-reordering 참고, UICollectionViewDragDelegate 를 활용
    - [샘플](https://github.com/kirseia/study/tree/master/iOS/1_ReorderedCollectionView)

##### 2019. 6
- [ViewController 전환 애니메이션(트랜지션, Transition)](https://www.raywenderlich.com/322-custom-uiviewcontroller-transitions-getting-started)
- [선언형(Declarative) vs 명령형 프로그래밍(Imperative)](https://github.com/chocoma87/ToyProject/wiki/%EA%B0%9C%EB%B0%9C%EC%9D%BC%EC%A7%80-6-(Imperative-vs-Declarative-Programming))
- [[weak self] 는 언제 쓸까?](https://medium.com/flawless-app-stories/you-dont-always-need-weak-self-a778bec505ef)
- [UIRefreshControl + UITable](https://useyourloaf.com/blog/refresh-control-changes-in-ios-10/)
- [맥에서 음성 읽기 기능 활용하기](https://github.com/kirseia/study/wiki/%EB%A7%A5%EC%97%90%EC%84%9C-%ED%85%8D%EC%8A%A4%ED%8A%B8-%EC%9D%BD%EA%B8%B0(TTS)-%EA%B8%B0%EB%8A%A5-%ED%99%9C%EC%9A%A9%ED%95%98%EA%B8%B0)
- [CloudKit](https://github.com/kirseia/study/wiki/CloudKit)
- [iOS 13의 비전 라이브러리](https://qiita.com/shu223/items/c59e5854396d66ee00dd)
    - 이미지 유사도, 동물 디텍션, detection 추적 (depth camera 같은?), 세그멘테이션, 소리 분석, CIFilter 관련 변경 등등
- [iOS Library Cheet Sheet](https://qiita.com/kntkymt/items/ad0ec4da3f510b885bea)
- [Firebase Translate text with ML Kit on iOS](https://firebase.google.com/docs/ml-kit/ios/translate-text)
    - 언어 모델이 다운되어있으면 오프라인도 가능
    - Ref. https://qiita.com/iincho/items/383292240a04162b1e63
- [iOS 13 변화점](https://github.com/kirseia/study/wiki/iOS-13-%EB%B3%80%ED%99%94)
- [iOS 13부터 사용될 시스템 이미지 접근하기](https://github.com/kirseia/study/wiki/iOS13-%EC%9D%B4%ED%9B%84-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%A0%91%EA%B7%BC%ED%95%98%EA%B8%B0)
- [iOS 13의 Dark mode](https://github.com/kirseia/study/wiki/Dark-Mode)
- [SwiftUI](https://github.com/kirseia/study/wiki/SwiftUI) - [공부](https://github.com/kirseia/study/wiki/SwiftUI-Study)
- [Combine Framework](https://github.com/kirseia/study/wiki/Combine-Framework)

##### 2019. 5
- 5월은 프로젝트가 바쁘고 리프래시 휴가 관계상 거의 못 쓸거 같다 😭 
- [iOS layout update 가이드](https://itpeace.tistory.com/44)
- [버튼 디자인 가이드](https://blog.prototypr.io/8-rules-for-perfect-button-design-185d1202ee9c)

##### 2019. 4
- [에어비앤비의 근무수칙](https://brunch.co.kr/@svillustrated/54) 과 [포스트모템](https://brunch.co.kr/@svillustrated/13)
- [OverCurrentContext vs OverFullScreen modalPresentationStyle](https://happyteamlabs.com/blog/difference-of-overfullscreen-and-overcurrentcontext-modalpresentationstyle-in-ios/)
- [Slack Alternative](https://github.com/kirseia/study/wiki/Slack-Alternative---Mattermost,-...)
- [swift 코드 템플릿](https://www.iosapptemplates.com/mobiletemplates/free-swift-ios-app-templates-xcode) - 이런것도 잇네...
- [XCode project template 만들기](https://github.com/kirseia/study/wiki/Xcode-project-template-%EB%A7%8C%EB%93%A4%EA%B8%B0)
- [open vs public access control](https://github.com/kirseia/study/wiki/Open-vs-Public-access-control)

##### 2019. 3
- [KeyPath List Observing](https://github.com/kirseia/study/wiki/KeyPath-List-Observing)
- [Swift 5.0 출시 - 뭐가 바뀌었나](https://github.com/kirseia/study/wiki/Swift-5.0-Release)
- [개인개발 방법론 변경 - Adobe XD사용](https://github.com/kirseia/study/wiki/%EA%B0%9C%EC%9D%B8%EA%B0%9C%EB%B0%9C-%EB%B0%A9%EB%B2%95%EB%A1%A0(%3F)-%EB%B3%80%EA%B2%BD---Adobe-XD-%EC%82%AC%EC%9A%A9)
- [Xcode Tip 정리버전](https://github.com/kirseia/study/wiki/Xcode-Tips)
- [Xcode Tool Tips](https://github.com/kirseia/study/wiki/Xcode-Tool-Tips)
- [iOS 비디오 PIP 재생 구현](https://github.com/kirseia/study/wiki/iOS-%EB%B9%84%EB%94%94%EC%98%A4-PIP-%EC%9E%AC%EC%83%9D-%EA%B5%AC%ED%98%84)
- [Swift: IndexPath 로 2d array 접근하기](https://github.com/kirseia/study/wiki/Swift:-IndexPath-%EB%A1%9C-2d-array-%EC%A0%91%EA%B7%BC%ED%95%98%EA%B8%B0)
- [iOS 앱 호출 순서](https://medium.com/@lukasthinks/appdelegate-is-not-the-first-code-to-run-54c1535db443)
- [ReverseGeocode Hang 수정](https://github.com/kirseia/study/wiki/Reverse-Geocode-Block-%ED%95%B4%EA%B2%B0)

##### 2019. 2
- [CoreAnimation 작업 툴 조사](https://github.com/kirseia/study/wiki/Core-Animation-%ED%88%B4-%EC%A1%B0%EC%82%AC)
- [Array<CMTimeRange> 에서 특정 시간에 포함된 아이템 모두 찾기](https://github.com/kirseia/study/wiki/CMTime-Segment-Finder-(binary-search))
- [텍스트 그라데이션 넣기](https://github.com/kirseia/study/wiki/%ED%85%8D%EC%8A%A4%ED%8A%B8-%EA%B7%B8%EB%9D%BC%EB%8D%B0%EC%9D%B4%EC%85%98-%EB%84%A3%EA%B8%B0) 
- [Youtube 영상 다운로드](https://github.com/kirseia/study/wiki/Youtube-%EC%98%81%EC%83%81-%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-%ED%95%98%EA%B8%B0)
- [Moving Poster 리서치](https://github.com/kirseia/study/wiki/Moving-Poster-%EB%A6%AC%EC%84%9C%EC%B9%98)
- HEVC / HEIF 파일 처리
    - ios10 에서 hevc 의 경우 사진에서는 로드 되는데 내가 만든 앱에서 로드가 안됨 (icloud 다운로드 실패)
    - 다운로드 요청 할 때 PHVideoRequestOptions 에서 deliveryMode 를 highQualityFormat 으로 놓아서 그럼. automatic 으로 수정하면 됨. ios11 이상에서는 high / 그 아래는 automatic 으로 해도 되긴 함. 
- [무료로 사용가능한 음악들](http://freemusicarchive.org/)
    - 상업적 이용가능한 라이센스로 검색해서 사용하면 됨 
    - Ref. CC - https://creativecommons.org/licenses/by/3.0/deed.ko
- [AVFoundation 스터디 로드맵](https://github.com/kirseia/study/wiki/AVFoundation-%EC%8A%A4%ED%84%B0%EB%94%94-%EB%A1%9C%EB%93%9C%EB%A7%B5)
- [(offline) geocoder](https://github.com/kirseia/study/wiki/(Offline)-Geocoder)
- MVVM 새로운 방식 - protocol oriented programming 과 결합 
    - [ViewModelOwners](https://github.com/krzysztofzablocki/ViewModelOwners)
    - [참고](http://merowing.info/2016/08/better-mvvm-setup-with-pop-and-runtime/)
- [MVVM](https://github.com/kirseia/study/wiki/MVVM-with-RxSwift)
- [PHAsset / AVAsset / UIImage / CIImage / CGImage / NSData 에서 위치 정보 가져오기](https://github.com/kirseia/study/wiki/PHAsset---AVAsset---UIImage---CIImage---CGImage---NSData-%EC%97%90%EC%84%9C-%EC%9C%84%EC%B9%98-%EC%A0%95%EB%B3%B4-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0)
- [clustering 알고리즘](https://github.com/kirseia/study/wiki/Clustering-%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98)
- [swiftformat 사용해보기](https://github.com/nicklockwood/SwiftFormat)
  - 쓸만함. 헤더 지워주는거 쓸데없는것 정리해주는거 맘에 듬.
  - swiftlint 랑 충돌(?)나는 것들은 옵션 맞춰줄필요 있음.

##### 2019.1
- 로컬에 없는 iCloud Asset 처리
- Github에 블로그 올리기
    - [Jekyll 써보기](https://kirseia.github.io/%EA%B8%B0%ED%83%80/Jekyll-Upload/#)
- [Github 페이지에 광고 올리기 (구글 애드센스)](https://hskang9.github.io/survival/2017/11/17/the-post-3428/)
- iOS VC
``` 
PresentedViewController - 자신이 호출한 VC
PresentingViewController - 자신을 호출한 VC
```
- Swift - [Generic type vs Associated type](http://minsone.github.io/mac/ios/swift-generics-summary)

<br>

- 기타
    - [무료 디자인 템플릿](https://github.com/kirseia/study/wiki/%EB%AC%B4%EB%A3%8C-%EB%94%94%EC%9E%90%EC%9D%B8-%ED%85%9C%ED%94%8C%EB%A6%BF,-Free-UI-Kit)

##### Inbox

- clean swift - 정리하기 
- viewDidLoad 에서 VC present 처리하기 - 추가로 글 써야함
- zenhub 알아보기
- https://developer.apple.com/documentation/foundation/datecomponentsformatter/unitsstyle 
- [Template Image] ... 
- WKWebView - 정리필요. 보고 있는 페이지 타이틀 보여주기, navigation history 가져오기, 페이지 제한 처리 
- https://digitalleaves.com/blog/2017/07/drag-and-drop-on-ios/ <- 구현해보기 