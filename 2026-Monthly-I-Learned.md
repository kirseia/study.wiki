##### 2026. 7
- [사람을 어떻게 모을 것인가에 대한 이야기](https://kaguura.substack.com/p/90-days-20585-new-subscribers-heres)
- [송재경 인터뷰 AI와 게임](https://www.inven.co.kr/webzine/news/?news=318963)

##### 2026. 6
- [https://github.com/alibaba/open-code-review](https://github.com/alibaba/open-code-review)
  - Open Code Review는 AI 기반 코드 검토 CLI 도구
  - 아직써보지 않았음. llm 세팅해서 쓸 수 있음. 로컬 llm으로 테스트 해볼 예정. 

##### 2026. 5
- [아마존에서 약 1,000건의 인터뷰를 진행하면서 얻은 교훈](https://newsletter.pragmaticengineer.com/p/learnings-from-conducting-1000-interviews)
- [Use HDR for dynamic image experiences in your app](https://developer.apple.com/videos/play/wwdc2024/10177/)
- [앱에서 HDR 이미지 지원하기](https://developer.apple.com/kr/videos/play/wwdc2023/10181/)

- ai 모델 비교 사이트 (all)
  - https://livebench.ai/#/?Reasoning=a&Coding=a&Agentic+Coding=a&Data+Analysis=a&sort=Coding+Average&highunseenbias=true
  - https://llm-stats.com/benchmarks/swe-bench-pro
  - https://artificialanalysis.ai/leaderboards/models?size=small%2Cmedium


##### 2026. 4
- ai 모델 비교 사이트 (local) 
  - https://openrouter.ai/compare
  - https://artificialanalysis.ai/models/open-source/small

  

- Ollama 관련 삽질 정리
  - 맥북 프로 m5 64gb램 기준
  - qwen3.6:35b-a3b 가 제일 성능/속도 균형 좋고, 
 그중에서 nvfp4가 제일 좋았음 (mxfp8 이나 mlx-bf16이 더 느림, 퀄리티도 큰 차이 없었음. 오히려 mxfp8 보다 좋기도 했음)
 (q4_K_M 같은 조합도 nvfp4보다 느렸음) 
  - qwen3.6:27b 는 성능 좋지만 느려서 못쓰겠음 (35b-a3b의 1/3 정도 속도)

  - gemma4는 26b-nvfp4가 그나마 좋았음.
  - cloud 모델은 gemini-3-flash-preview:cloud / minimax-m2.7:cloud / qwen3.5:cloud / gemma4:31b-cloud 이렇게 무료 사용자도 쓸 수 있음.
   
  - 도구는 cline > opencode > roo > continue 순으로 좋았음. opencode는 좋지만, 코드 변경 사항 확인하면서 개발하기에는 cline이 제일 좋았음
  - 최종적으로 vs-code + cline 조합
    - plan 모드는 qwen3.6:35b-a3b-nvfp4
    - build 모드는 qwen3.6:35b-a3b-coding-nvfp4 
  

##### 2026. 3
- [Xcode 26.3 Agentic Coding 설정하기](https://jeffreybakker.medium.com/agentic-coding-in-xcode-26-3-e0230779abec)
  - Ollama 설정도 들어있음. 
- [DebugSwift](https://github.com/DebugSwift/DebugSwift)
  - SwitUI / 네트웍 등을 디버깅하기 위한 툴

- [이미지 2개 비교하는 SwiftUI 뷰](https://qiita.com/IchiTakia/items/c2595d266430d6d1e25f)
- [Claude가 할 수 있는 일](https://qiita.com/kyuko/items/77e9e022860b57e4bd4d)
- [Claude.md 의 이해](https://qiita.com/uno_ha07/items/5820d195510861b5be71)
- [Claude Skill 작성법](https://x.com/trq212/status/2033949937936085378?s=12&t=1bi3eg1xL3Pa2E0i0jg18g)
- [Claude Code Cheat Sheet](https://cc.storyfox.cz/)
- [Claude.md 작성 요령](https://qiita.com/kotaro_ai_lab/items/5aa42b9c8d80c43eee8b)