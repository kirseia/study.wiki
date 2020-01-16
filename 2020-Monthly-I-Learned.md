
##### 2020. 1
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