### 에디터
- Standard editor tab 전환하기 
    - Cmd + 1~9

- 코드에 Placeholder 입력하기 
    - func <#name#> () 이런식으로 입력하면 됨. 
    - <#플레이스홀더이름#> 
    - code snippet을 만들 때 활용 가능

- Xcode tab 전환하기
    - Cmd + Shift + { or }

- Assist Editor 탭 전환하기 
    - Ctrl + `

- UI Library / Code Snippet 띄우기
    - Cmd + Shift + L 은 그냥 띄우기 (한번 사용 후 사라짐)
    - Cmd + Option + Shift + L 을 누르면 계속 떠 있음

- Multi Line Editing
    - Shift + Ctrl 누른 상태에서 편집점을 클릭하면 동시에 편집 가능




### 스토리보드
- ViewController 를 NavigationViewController 아래에 넣기
    - Storyboard 에서 ViewController 선택 후 Editor -> Embed > Navigation Controller

- Storyboard 에 너무 많은 ViewController들이 있을 때 Storyboard 분리하기
    - Storyboard 에서 분리할 ViewController들 선택 후 Editor -> Refactor to storyboard 하면 storybaord reference 까지 만들어서 분리해줌

- Storyboard 프리뷰 동시에 여러개 보기
    - Assist Editor 에 Preview 모드로 해놓고 추가해서 게속 넣어놓을 수 있음

### 기타
- 빌드 시간 표기해주기
    > defaults write com.apple.dt.Xcode ShowBuildOperationDuration -bool YES 
    - 커맨드 라인에 타이핑하면 xcode 빌드 할 때 시간 표기 해줌 
    - 팀 사람들과 비교해서 얼마나 오래걸리는지를 체크해서 컴퓨터 바꿀 타이밍을 알 수 있게 해줌 



### Reference
- https://youtu.be/1uVnWbygg_c
- https://www.youtube.com/watch?v=38LNXk_oTak
- https://medium.com/@gabriel_lewis/tips-to-improve-your-xcode-workflow-9c2bdda1b26f