### 무빙포스터란?
- http://www.themovingposter.com/
- https://www.behance.net/gallery/55751259/Moving-Posters-Project
- https://www.are.na/block/1389594
- https://sites.dundee.ac.uk/graphicdesign/2018/05/28/moving-poster-iona-french/

이런것들

### 만들려면?
1) 동영상 뒤에 깔기 (특정영역에 scale crop 해서 넣거나, 배경에 깔거나... 등)
    - 특정 영역 (비율? 및 scale 타입 지정)에 깔도록 (배경색 또는 배경 동영상은 따로 처리)
2) 상단에 애니메이션
    - animation 으로 받아서 처리하거나 (속도 문제가 있을것같기도 함)
    - [lottie](https://airbnb.design/lottie/) 또는 [Keyframes](https://github.com/facebookincubator/Keyframes) 같은 라이브러리를 써서 adobe after effects 를 활용해서 만들어야 함
    - **lottie/keyframes 는 vector 라서 text 를 변경할 수 없음 (text도 vector로 만들어지니까.. 컬러나 애니메이션 타이밍은 수정 가**능)
3) 동적 텍스트는 어떻게?
- 따로 애니메이션을 개발해야 할 듯. 
- 또는 lottie Typing Animation Demo 처럼 텍스트에 해당하는 폰트를 모두 미리 만든다. (통으로 애니메이션 처리하는건 어렵겠지만...)
 (A.json, B.json ... )
