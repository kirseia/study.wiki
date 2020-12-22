##### 2020.12
- [AVAudioEngine 을 활용한 녹음기 개발](https://arvindhsukumar.medium.com/using-avaudioengine-to-record-compress-and-stream-audio-on-ios-48dfee09fde4)
    - 핵심은 mixer.volume = 0으로 입력단에서의 소음 제거(녹음기 소리만 뽑기), 
    - engine.connect(mixerNode, to: engine.mainMixerNode, format: mixerFormat) 으로 mainMixerNode 로 연결하는 것 (engine.outputNode 가 아니라)
    - outputNode로 연결하면 마이크 입력값이 스피커로 출력되어 다시 마이크로 입력되는 현상이 발생할 수 있음
- 로컬 푸시 등록 및 처리 [1](https://medium.com/@dkw5877/local-notifications-in-ios-156a03b81ceb), [2](https://www.hackingwithswift.com/read/21/2/scheduling-notifications-unusernotificationcenter-and-unnotificationrequest)
    - 로컬 푸시에 이미지를 추가할때는 move 되기 때문에 사용할 이미지를 복사해서 url을 넘겨줘야 함
    - (but, main bundle 이미지는 복사됨)
- [UserNotifications](https://developer.apple.com/documentation/usernotifications/setting_up_a_remote_notification_server/generating_a_remote_notification)

- [Share Extension 관련 정리](https://medium.com/macoclock/ios-share-extension-swift-5-1-1606263746b), [[2]](https://diamantidis.github.io/2020/01/11/share-extension-custom-ui)
```
- 사진 에서 공유 시 phasset 이 아니라 image url이 들어옴
- image orientation 이 살아있는 상태 -> 사용 방식에 따라 UIImage.Orientation.up 으로 보정 필요.
- Extension 과 Host app 사이에 데이터 주고 받기가 안되기 때문에 image url 을 파일로 저장해도 Host app 에서 로드가 안됨, App groups를 활용해야 함
- Host app 이 multi targets 이고, Share Extension 은 하나일때는 Host app에서 빌드할때 embed 이후에 re-signing 과정이 필요함
```
    - Ref. https://stackoverflow.com/questions/25398636/ios-extensions-with-multiple-targets
    - Ref. https://gist.github.com/damian-rzeszot/0b23ad87e5ab5d52aa15c095cbf43c59

##### 2020.11
- 시스템에 있는 폰트 불러오기
```
UIFont.systemFont(...) 으로는 기본 폰트만 로드 가능
for familyName in UIFont.familyNames {
  for fontName in UIFont.fontNames(forFamilyName: fontFamilyName) {
     // 이렇게 하면 로드가 안됨. 시스템 폰트만 로드됨
     let font_x = UIFont.font(with: fontName, fontSize: 10) 

     // 이렇게 해야 됨, 이유는 모름.;
     let description = UIFontDescriptor(name: fontName, size: 10)
     let font_o = UIFont(descriptor: description, size: 10)
  }
}
```
- 각 플랫폼 공유 기능 정리
```
- 인스타  - > 필수 - 최소 3초, 최대 10분, 최소 640x640 
    - "instagram://library?LocalIdentifier=\(assetIdentifier)&InstagramCaption=\(tagString)")
    - 위 스킴으로 피드/스토리 업로드 페이지로 바로 이동 가능 - 비공개 스팀
    - https://developers.facebook.com/docs/instagram/sharing-to-feed
 
- 인스타 스토리 - 필수 - 최대 20초, 옵션 - 1080p , 50메가 미만 
    - "instagram-stories://share?source_application=\(bundleIdentifier)"
    - scheme + pastebox 활용해서 공유 가능 
    - https://developers.facebook.com/docs/instagram/sharing-to-stories/

- 유튜브 - api 로 업로드 해야 함, 최대 128기가
    - youtube://upload scheme (비공개 스팀) 으로 생성 페이지로 바로 접근 가능
    - https://developers.google.com/youtube/v3/docs/videos/insert

- 틱톡 - sdk 필요,
    - 2초 ~ 60초 사이, 워터마크 있으면 삭제 될 수 있음. 500메가 제한, 1080p 여야 함. 
    - https://boosted.lightricks.com/tiktok-video-length-video-formatting-guide/

- 페북 - sdk 필요 (들어있음, 사용 가능)
    - 동영상, 50메가 미만
    - https://developers.facebook.com/docs/sharing/sharing-to-stories/ios-developers/

- 라인	 sdk 필요 
    - 300메가, 1.5분이 제한 

- wechat sdk 필요
    - 100메가 제한
    - https://developers.facebook.com/docs/whatsapp/api/media/

- qq 메신져  sdk 필요
- 와츠앱 
    - https://faq.whatsapp.com/iphone/how-to-link-to-whatsapp-from-a-different-app/?lang=kr
```

- [인스타그램에 PHAsset.localIdentifier(path로도 되는거 같음?) 업로드 하기](https://stackoverflow.com/questions/51828751/how-to-open-image-in-instagrams-sharing-flow)
- [UIFont가 어떤 언어를 지원하는지 체크하기](https://stackoverflow.com/questions/53359789/get-meta-info-from-uifont-or-cgfont-ios-swift)
- App Share Extension [1](https://diamantidis.github.io/2020/01/11/share-extension-custom-ui), [2](https://www.appcoda.com/ios8-share-extension-swift/), [3](https://www.jellyfishtechnologies.com/blog/share-extension-ios-swift/), [4](https://www.atomicbird.com/blog/sharing-with-app-extensions/)
- [App Share Extension Multi target 지원 스크립트](https://gist.github.com/damian-rzeszot/0b23ad87e5ab5d52aa15c095cbf43c59)
- [App Group 을 이용해 Share extension 과 데이터 교환](https://www.atomicbird.com/blog/sharing-with-app-extensions/), [파일저장](https://stackoverflow.com/questions/54859942/save-image-to-documents-folder-using-share-extension)
- [xcconfig 트리 구조 사용 예제](https://github.com/xcconfigs/xcconfigs/blob/master/Base/Configurations/Debug.xcconfig)

- [swift 에서 a == false 가 !a 보다 빌드 속도가 느리다?](https://forums.swift.org/t/boolean-comparison-causes-extremely-slow-compilation/41609/38)
    - 대충 코멘트들 보니 == 연산자 오버라이드가 많은 타입에서(약 70개) 이용되고 있어서 타입체킹하는데 오래 걸리는것 같음
    - Bool(false) 처럼 false 의 타입을 명확히 명시해주면 해결되는 것 같음
    - 코드 가독성을 위해서는 특별히 == false 를 포기할 필요는 없을것 같지만, 함수 컴파일 타임 검사해서 오래걸리면 타입 명시를 해주는게 좋을 듯
- [Regex 에 Not 조건 + 포함 조건 넣기](https://regexr.com/5ffae)

##### 2020.10
- [iOS 13 이후로 XCode12 에서 svg 벡터 이미지 지원](https://www.avanderlee.com/xcode/svg-image-assets/)
- [고정폭숫자 사용하기](https://stackoverflow.com/questions/33800488/ios-prevent-timer-uilabel-shaking-when-numbers-change/33800583#33800583)
- [SwiftUI 치트시트](https://qiita.com/takoikatakotako/items/0838d1bb7a15ad1edb87)
- [iOS 14 대응 목록](https://qiita.com/OkamotoHaru/items/5b2d2dd8d71f6edef777)
- [SKOverlay - 앱 설치 추천](https://www.hackingwithswift.com/quick-start/swiftui/how-to-recommend-another-app-using-appstoreoverlay)
- [iOS 14 새 기능들](https://medium.com/swlh/10-code-snippets-from-wwdc20-5dba158e2903)
- [SwiftUI+AVPlayer](https://benoitpasquier.com/playing-video-avplayer-swiftui/)
- [SwiftUI 텍스트 필드 responder 동작시 키보드 위치에 맞게 위치 이동처리](https://qiita.com/chocoyama/items/647cf56c21c3af790c6a)
- [Apple true type font manual](https://developer.apple.com/fonts/TrueType-Reference-Manual/RM06/Chap6AATIntro.html)
- [vertical glyph : true 했을 때 label 사이즈 계산](https://stackoverflow.com/questions/3374591/ctframesettersuggestframesizewithconstraints-sometimes-returns-incorrect-size?noredirect=1&lq=1)
- [if let b = a as? Int 보다 if case let b as Int = a 가 빠르다고 함](https://qiita.com/ObuchiYuki/items/80b349231c8f8414144f)
```swift
let a: Any = 120
if let b = a as? Int {
    // 0.011 s 
}
보다 
let a: Any = 120
if case let b as Int = a {
    // 0.001 s
}
```
- [텍스트 세로 쓰기 참고 할 것 추가 라이브러리](https://github.com/usagimaru/Tanzaku/blob/master/Tanzaku/Tanzaku.swift)
- [세로 쓰기 관련 w3.org 문서 1](https://www.w3.org/TR/2008/WD-jlreq-20081015/)
- [세로 쓰기 관련 w3.org 문서 2](https://w3c.github.io/i18n-drafts/articles/vertical-text/index.en)
- [앱스토어 등록시 필요한 자료](https://www.notion.so/35733ff0663a4251a55088878eef97b0)
- [언어 필터링용 RegEx](https://ko.javascript.info/regexp-unicode)
- [이모지 필터링 RegEx](https://www.regextester.com/106421)

##### 2020. 9
- [symbolicate 안되어있는 크래시 로그 변환하기](https://www.avanderlee.com/xcode/symbolicate-crashlogs-xcode-9-bitcode/)
- [날짜, 리스트, 숫자 다국어 처리](https://medium.com/flawless-app-stories/display-data-in-the-right-way-in-swift-list-date-number-and-measurement-formatters-a7ce22fedb4d)
- [비디오 다운로드 디스크 캐시](https://medium.com/flawless-app-stories/video-download-disk-cache-in-ios-swift-49c87910faa2)
- [ios14 에서 기본 브라우저를 바꿨을때 canOpenUrl 동작 오류](https://papago.naver.net/website?locale=ko&source=auto&target=ko&url=https%3A%2F%2Fqiita.com%2Ftoto_kit%2Fitems%2F757dfe0a9fddb28eeff5)
- [램 디스크를 활용한 빌드 속도 개선](https://coderwall.com/p/1p4mha/reduce-xcode-build-times)
    - 는 내가 사용하는 프로젝트에서는 효과 없었음, 다만 ssd 수명 향상에는 도움이 될 것 같음, 디스크 용량 줄이는거랑
- 텍스트 세로 쓰기 뷰 샘플 - [1](https://qiita.com/fuziki/items/b31055a69330a3ce55a5), [2](https://appcoding.net/swift-vertical-writing/), [3](https://hrt1ro.hatenablog.com/entry/2019/03/07/144351)
- [중국에서 사이트 접속되는지 테스트하기](https://www.comparitech.com/privacy-security-tools/blockedinchina/)
- [언어 필터링 Regular expression](https://medium.com/@h2s1880/how-to-use-regular-expressions-to-distinguish-national-languages-in-swift-c19d6d8d0a97)

##### 2020. 8
- [Debug 빌드 속도 향상 팁 - sha256 -> sha1, code signing speed up](https://eisel.me/jekyll/update/2020/08/07/signing.html)
- [sourcetree git invalid name or password 대응](https://helloinyong.tistory.com/230)
    - ssh 방식이면 이런일이 없겠지만 커맨드라인에서 업데이트해도 sourcetree 에서 문제 생길때 system git 을 쓰면 됨. 
- [Custom scheme 테스트하기 (시뮬레이터)](https://sarunw.com/posts/quick-way-to-open-custom-url-scheme-in-ios-simulator/)
- [빌드속도 개선하기](https://zeddios.tistory.com/1090)
- [URLComponent](https://zeddios.tistory.com/1103)
- [이미지 리사이즈/생성할 로직 개선으로 메모리 절약하기](https://medium.com/flawless-app-stories/techniques-to-reduce-memory-footprint-and-oom-terminations-in-ios-a0f6bef38217)

##### 2020. 7
- [WWDC 2020 세션들](https://developer.apple.com/videos/)
- [iOS 14 디자인 바뀐점](https://blog.prototypr.io/dear-product-designers-this-is-new-in-ios-14-e70035083cc)
- [iOS 14 - App Clip 살펴보기](https://wwdcbysundell.com/2020/a-first-look-at-app-clips-in-ios-14/)
    - App clip - 전체를 다운로드하지 않고 작은 기능 조각을 제공하는 것, 제약이 많음
- [iOS 14 - Widget 만들기](https://wwdcbysundell.com/2020/getting-started-with-widgetkit/)
- [os.log 사용해보기](https://wwdcbysundell.com/2020/meet-the-new-logger-api/)
- [앱 상태기억하기 - NSUserActivity](https://zeddios.tistory.com/1049)
- [Launch Screen by info.plist](https://wwdcbysundell.com/2020/launch-screen-info-plist/)
- [CIFilter with LUT](https://eunjin3786.tistory.com/192)
- [App Extension 과 자료 공유 - UserDefaults 사용](https://eunjin3786.tistory.com/213)
- WidgetKit - https://zeddios.tistory.com/1077 / https://eunjin3786.tistory.com/210
- [Launch Screen](https://www.avanderlee.com/xcode/launch-screen/)
    - launchscreen:// 을 이용한 딥링크로 개별 런치스크린을 제공할 수도 있음
    - 글 중에 [RocketSim](https://www.avanderlee.com/workflow/rocketsim-simulator-recording/) 앱을 통해 시뮬레이터에서 레코딩/스킴테스트/딥링크 테스트를 가능하게 해줌

##### 2020. 6
- [Xcode build system](https://medium.com/flawless-app-stories/xcode-build-system-know-it-better-96936e7f52a)
- [Meta tutorial](https://zeddios.tistory.com/1044)
- [Property Wrapper를 활용한 기본값을 가진 Decoder 구현](https://www.swiftbysundell.com/tips/default-decoding-values/)
- [Share Extension](https://zeddios.tistory.com/1041)

##### 2020. 5
- [Swift Package Manager](http://minsone.github.io/ios/mac/swift-package-manager-proxy-modular)
- [XCTest 소요시간 단축하기 - 라이브러리 테스트하기](https://soojin.ro/blog/application-library-test)
- [Version string 비교하기](https://sarunw.com/posts/how-to-compare-two-app-version-strings-in-swift/)

##### 2020. 4
- [스플래시 이미지 업데이트 안될때 강제로 삭제하고 테스트 하는 방법](https://papago.naver.net/website?locale=ko&source=ja&target=ko&url=https%3A%2F%2Fqiita.com%2Fyanamura%2Fitems%2F5d33450a48caf4b43aeb)
- iOS memory warning 관련 
    - 메모리 부족시 3가지 방법으로 알 수 있음
```
AppDelegate.applicationDidReceiveMemoryWarning(_:) <- 이게 가장 먼저 호출됨
UIApplicationDidReceiveMemoryWarningNotification
UIViewController.didReceiveMemoryWarning() <- 마지막 호출 됨
```

- [iOS CVPixelBuffer resize using Accelerate](https://github.com/hollance/CoreMLHelpers/blob/master/CoreMLHelpers/CVPixelBuffer%2BHelpers.swift)
- iOS 디바이스 사용 메모리/전체 메모리 확인 함수
```swift
    static var totalMemorySpace: UInt64 {
        ProcessInfo.processInfo.physicalMemory / UInt64(1024 * 1024)
    }

    static var usedMemorySpace: UInt64 {
        // The `TASK_VM_INFO_COUNT` and `TASK_VM_INFO_REV1_COUNT` macros are too
        // complex for the Swift C importer, so we have to define them ourselves.
        let TASK_VM_INFO_COUNT = mach_msg_type_number_t(MemoryLayout<task_vm_info_data_t>.size / MemoryLayout<integer_t>.size)
        guard let memoryLayout = MemoryLayout.offset(of: \task_vm_info_data_t.min_address) else {
            return 0
        }
        
        let TASK_VM_INFO_REV1_COUNT = mach_msg_type_number_t(memoryLayout / MemoryLayout<integer_t>.size)
        var info = task_vm_info_data_t()
        var count = TASK_VM_INFO_COUNT
        let kr = withUnsafeMutablePointer(to: &info) { infoPtr in
            infoPtr.withMemoryRebound(to: integer_t.self, capacity: Int(count)) { intPtr in
                task_info(mach_task_self_, task_flavor_t(TASK_VM_INFO), intPtr, &count)
            }
        }
        
        guard kr == KERN_SUCCESS, count >= TASK_VM_INFO_REV1_COUNT else {
            return 0
        }
        
        return info.phys_footprint / UInt64(1024 * 1024)
    }
```
- [Swift 5.2 변경사항](https://qiita.com/koher/items/50baade1eda4940c279c)
- [LinkPresentation.framework](https://qiita.com/shiz/items/93a33446f289a8a9b65d)

##### 2020. 3
- [유용한 iOS 개발 도움 프로그램들](https://www.hackingwithswift.com/articles/214/essential-apps-for-ios-developers)
- [XCLogParser](https://github.com/spotify/XCLogParser)
- [vDSP max 구하기](https://stackoverflow.com/questions/42128950/efficient-algorithm-for-maximum-value-and-its-index-in-swift-array)
- [빌드 속도 분석/개선 팁](https://medium.com/flawless-app-stories/analyzing-and-improving-build-times-in-ios-5e2b77ef408e)
- [class 에 추가하는 protocol 은 class 대신 AnyObject 를 구현하자](https://sarunw.com/tips/class-only-protocols-class-or-anyobject/)

##### 2020. 2
- [xib/storyboard 뷰가 업데이트가 안될때](https://github.com/kirseia/study/wiki/XIB-Storyboard-%EB%B7%B0-%ED%99%94%EB%A9%B4%EC%9D%B4-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8%EA%B0%80-%EC%95%88%EB%90%A0%EB%95%8C-(%22An-internal-error-occurred.-Editing-functionality-may-be-limited.%22))
- [컴파일 속도를 느리게하는 코드들 1](https://gist.github.com/tylermilner/84d4f88b03c21ce6ec488e72505bec53)
- [컴파일 속도를 느리게하는 코드들 2](https://www.swiftbysundell.com/articles/improving-swift-compile-times/)
- [컴파일 속도 최적화 팁 - 한글](https://devmjun.github.io/archive/Swift_Compiler)
- [Array init 속도 비교](https://stackoverflow.com/questions/45045811/swift-array-accessors-5-times-slower-than-native-arrays-which-are-the-recommen)
```swift
// average: 0.315 seconds (macOS Sierra 10.12.5)
func testInitializedArrayPerformance() {
    self.measure {
        var array = [Float](repeating: 1, count: 2048 * 2048)
        for i in 0..<array.count {
            array[(i+1)%array.count] = Float(i)
        }
    }
}

// average: 0.043 seconds (macOS Sierra 10.12.5)
func testUninitializedArrayPerformance() {
    self.measure {
        var array : [Float] = []
        array.reserveCapacity(2048 * 2048) <- 젤 빠름
        array.append(0)
        for i in 0..<(2048 * 2048) {
            array.append(Float(i))
        }
        array[0] = Float(2048 * 2048-1)
    }
}

// average: 0.077 seconds (macOS Sierra 10.12.5)
func testNativeArrayPerformance() {
    self.measure {
        let count = 2048 * 2048
        let array = UnsafeMutablePointer<Float>.allocate(capacity: count)
        for i in 0..<count {
            array[(i+1)%count] = Float(i)
        }
        array.deallocate(capacity: count)
    }
}
```
- [switch case 한방에 다 입력하기](https://stackoverflow.com/questions/22096852/how-to-autocomplete-enum-switch-using-xcode/22382457)
- Memory Warning 일으키기
    - 시뮬레이터에서 옵션으로 실행 (Simulate Memory Warning menu item.)
    - [Private api 를 사용](https://stackoverflow.com/questions/2784892/simulate-memory-warnings-from-the-code-possible)
```swift
[[UIApplication sharedApplication] performSelector:@selector(_performMemoryWarning)];
```
- [iOS 성능 향상 팁 - 주로 UI관련](https://www.fadel.io/blog/posts/ios-performance-tips-you-probably-didnt-know/)
- [시뮬레이터에서 Push 테스트](https://sarunw.com/tips/testing-remote-push-notification-in-ios-simulator/)
- [Git-flow가 아닌 Git-deploy 전략](https://medium.com/daangn/deploy-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%A0%84%EB%9E%B5-%ED%99%9C%EC%9A%A9-%EB%B0%A9%EB%B2%95-545f278ca878)
- [view content-hugging vs content-compression](https://medium.com/flawless-app-stories/content-hugging-vs-content-compression-resistance-57d4b5d2d015)
![](https://miro.medium.com/max/744/1*QuvAsZVU9N4qJwlGTl0chA.png)

- destructuring tuple - https://medium.com/flawless-app-stories/tuples-in-swift-f55d64c55cf4
```swift
    func testTuple() {
        let (a, b) = makeTuple()
        print(a)
        print(b)
    }
    
    func makeTuple() -> (Int, Int) {
        return (1, 1)
    }
```

- [유용한 swift extension 모음](https://medium.com/flawless-app-stories/5-swift-extensions-to-make-your-life-easier-1accb384cbac)

##### 2020. 1
- [didReceiveMemoryWarning 시에 죽는 것 해결하기](https://devnote2.tistory.com/entry/%EB%A9%94%EB%AA%A8%EB%A6%AC%EA%B2%BD%EA%B3%A0-%EB%B0%9C%EC%83%9D%EC%8B%9C-didReceiveMemoryWarning-Modal-%EC%B0%BD%EC%9D%98-Parent-%EB%B7%B0-%EB%8B%A4%EC%9A%B4-%ED%98%84%EC%83%81-%EB%B0%A9%EC%A7%80)
- [Combine 관련 정리](https://www.sangkon.com/ios-newbie-03/)
- [API Key 안전하게 유지하기 - Git secret 활용](https://qiita.com/uhooi/items/c3fd487f2ba6cd1990af)
- [좋은 코드 작성하기](https://qiita.com/alt_yamamoto/items/25eda376e6b947208996)
- [Crash Logs 분석, 크래시 로그 분석](https://medium.com/flawless-app-stories/understanding-crashes-and-crash-logs-fff9781a5df4)
- [All about memory leaks in iOS](https://medium.com/flawless-app-stories/all-about-memory-leaks-in-ios-cdd450d0cc34)

- 앱스토어 업로드 후 Too many symbol files 메시지 처리 - [참조](https://zetal.tistory.com/entry/Too-many-symbol-files-%EB%A9%94%EC%84%B8%EC%A7%80-%EB%8C%80%EC%B2%98%EB%B2%95)
    - 결과적으로는 pod 라이브러리의 dsym 이 문제인듯
```
post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      config.build_settings['ENABLE_BITCODE'] = 'NO' 
      config.build_settings['DEBUG_INFORMATION_FORMAT'] = 'dwarf'
      config.build_settings['VALID_ARCHS'] = 'arm64'
    end
  end
end

+ carthage 쪽은 빌드 할 때 '--no-use-binaries' 옵션을 준다

In Xcode, look in Build Settings for “Strip Debug Symbols During Copy” (COPY_PHASE_STRIP). When enabled, debug symbols are omitted from your .app and placed into a .dSYM file. Otherwise your .app contains these symbols. (By default, debug symbols are stripped from release builds for reasons of obfuscation. You probably shouldn’t change this setting for the release configuration.)
```
- AVAudioMixParameters 에서 audioPitchAlgorithm 을 영상 배속이 빠를 경우 timeDomain / spectral 이 계산량이 varispeed 보다 높거나 낮음에도 불구하고 비정상 동작을 함, varispeed의 경우 계산량은 중간이지만 pitch correction 이 빠져서인지, 이유는 모르겠지만 정상동작 함. (composition 구성시에 재생은 잘되나, export 가 안되는 현상이 있었음)
- 기기에서 H.265 지원하는지 확인하기
```swift
let isHEVC = AVOutputSettingsAssistant.availableOutputSettingsPresets().contains(.hevc3840x2160)
```
- [Print Unescaped String](https://sarunw.com/tips/print-unescaped-string/)
- [비개발 - 스타트업에서 임원으로 보수를 받을 때 - 주총을 거치지 않으면 반환해야 할지도](https://platum.kr/archives/134549)
- [Xcode Build Process](https://zeddios.tistory.com/919)
- URLSession 으로 파일 받은 후 파일 삭제되는 현상
```
    /* Sent when a download task that has completed a download.  The delegate should
     * copy or move the file at the given location to a new location as it will be
     * removed when the delegate message returns. URLSession:task:didCompleteWithError:
     * will still be called. */

    URLSession 으로 파일을 받고 결과 delegate 내에서 파일을 복사하거나 이동시켜야지, 해당 delegate가 종료되면 파일이 사라져버린다. 
    main.queue 에서 해당 작업을 하려고 했더니 가끔 다운받은 파일이 사라지는 현상이 있어서 수정했었다.;;;
```