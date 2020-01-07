
##### 2020. 1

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