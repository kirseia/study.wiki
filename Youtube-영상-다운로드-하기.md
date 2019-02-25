### youtube 영상을 받아서 테스트 하려고 할 때 어떻게 할까.

- youtube-dl 을 사용하자

```
brew install youtube-dl 
```
- https://github.com/rg3/youtube-dl
- 다운로드 해줌. 만능. 짱.
- 다양한 옵션
    - output 이름 변경 
    - video만 / audio만 가능
    - quality 조절 가능
- 후처리도 가능 (ffmpeg 설치 해야 함)
    - youtube-dl -f bestaudio -x --postprocessor-args ""-ss 00:00:00.00 -t 00:01:00.00" https://www.youtube.com/watch?v=iUl5AVy4pHw  이런식으로 가능 
```
brew install ffmpeg
```
    
    