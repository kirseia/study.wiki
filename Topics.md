- iOS
    - [MVVM+RxSwift](https://github.com/kirseia/study/wiki/MVVM-with-RxSwift)
    - [RxSwift](https://github.com/kirseia/study/wiki/RxSwift)
    - [SwiftUI](https://github.com/kirseia/study/wiki/SwiftUI)
        - [Study](https://github.com/kirseia/study/wiki/SwiftUI-Study)
    - [Combine](https://github.com/kirseia/study/wiki/Combine-Framework-Topics)
    - [Carthage](https://github.com/kirseia/study/wiki/Carthage)
    - [AVFoundation](https://github.com/kirseia/study/wiki/AVFoundation-%EC%8A%A4%ED%84%B0%EB%94%94-%EB%A1%9C%EB%93%9C%EB%A7%B5)

- Xcode
    - [컴파일/빌드 속도 향상 Tips](https://github.com/kirseia/study/wiki/Xcode-compile-performance-increase-TIPS)
    - [사용 팁](https://medium.com/flawless-app-stories/7-useful-tips-and-tricks-for-xcode-52182ac1dfa1)

- Xcode Server
    - [submodule 사용 중일때 업데이트 하기](https://stackoverflow.com/questions/5828324/update-git-submodule-to-latest-commit-on-origin)
    - [bot 백업/복구 방법](http://monibu1548.github.io/2019/01/09/xcode-server-backup/)
    - Bot Integrate Number를 빌드 넘버로 사용하기
```
#!/bin/sh

cd $XCS_PRIMARY_REPO_DIR

if [ "the$XCS_INTEGRATION_NUMBER" == "the" ]; then
  echo "Not an integration build…"
else
  echo "Setting integration build number: $XCS_INTEGRATION_NUMBER"
  xcrun agvtool new-version -all "$XCS_INTEGRATION_NUMBER"
fi
```
- OSX
    - [OSX 추천 툴 정리](https://github.com/kirseia/study/wiki/OSX-%EC%B6%94%EC%B2%9C-%ED%88%B4-&-%EA%B0%9C%EB%B0%9C-%EC%B6%94%EC%B2%9C-%ED%88%B4-%EC%A0%95%EB%A6%AC)