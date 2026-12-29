### 게임 클라이언트 프로그래머

게임 클라이언트를 19년째 만들고 있고, 그중 약 9년 10개월은 언리얼 엔진(UE3, UE5)을 썼습니다. 주로 게임플레이와 콘텐츠를 맡았습니다.

최근에는 UE5 멀티플레이 TPS에서 원거리 전투를 전담했습니다. GAS와 데디케이티드 서버 환경에서 무기 튜닝, 히트스캔, 조준 보조를 만들었습니다.

지금은 개인 프로젝트로 말로 지시하는 AI 동료를 만들고 있습니다. 목소리로 명령하면 동료가 대답하고, 이동과 수류탄 투척, 거점 방어를 차례로 실행합니다.

#### 대표 프로젝트

| 프로젝트 | 내용 |
|---|---|
| [**LyraAgentWingman**](https://github.com/zslayer-dev/LyraAgentWingman) (개발 중) | UE 5.8 Lyra에 AI 동료를 추가하는 플러그인입니다. "적한테 수류탄 던지고 3번 거점으로 가서 지켜"라고 말하면 LLM이 계획을 세우고, C++에서 검사한 뒤 차례로 실행합니다. 이동, 수류탄, 지키기, 따라다니기와 음성 입력, 음성 대답이 됩니다. Lyra 원본은 고치지 않았습니다. [시연 영상(2분)](https://youtu.be/NyduxRcMyCU) |
| [**LyraTuner**](https://github.com/zslayer-dev/LyraTuner) | UE 5.8 Lyra의 무기 수치를 조정하는 도구입니다. 기획자가 원하는 느낌을 말하면 시뮬레이터로 맞는 수치를 찾고, 승인한 값을 데디케이티드 서버에서 직접 쏴 보며 확인합니다. Claude와 MCP로 연결했습니다. [시연 영상(5분)](https://youtu.be/ZQ11kVMfMOg) |
| [**UE Crash Triage Agent**](https://github.com/zslayer-dev/ue-crash-triage-agent) | 언리얼 엔진 크래시 로그를 조사해 근거가 담긴 진단 리포트를 만드는 도구입니다. 사람이 승인하면 GitHub 이슈로 등록합니다. |
| [**SemanticBrowser**](https://github.com/zslayer-dev/SemanticBrowser) | UE5 프로젝트의 에셋을 한국어 문장으로 찾는 검색 도구입니다. SigLIP 2로 만든 시험용 버전입니다. |

#### 기술

C++, Unreal Engine 5 / 3, Gameplay Ability System, Dedicated Server, 에디터 툴, 자동화 테스트, MCP와 LLM 연동, Perforce

그 밖의 저장소는 대부분 AI 에이전트 서비스 개발자 과정에서 만든 학습용 과제입니다.
