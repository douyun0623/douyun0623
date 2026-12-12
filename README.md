# 김도윤 · 게임 클라이언트 개발

C++과 Unreal Engine 5로 게임을 만듭니다. 졸업 프로젝트에서는 마을을 절차적으로 생성하고, 실행 기록을 분석해 마을 선택에 드는 시간을 줄였습니다.

[게임 포트폴리오](https://short-payment-985.notion.site/Game-Client-Portfolio-3d33c5f529e2813d8670ee62e1d03227) · [Project Eden 플레이 영상](https://youtu.be/kj5rkKPZhLM)

## Project Eden

**3인 팀 졸업 프로젝트 · 협동 액션 · Unreal Engine 5, C++**

서로 다른 마을이 하나의 PCG 그래프를 공유합니다. 마을마다 도로와 구역 데이터가 섞이지 않도록 입력과 시드를 분리했습니다. 클라이언트가 월드 생성을 마치고 서버에 준비 신호를 보내는 과정도 맡았습니다.

| 구현 | 확인한 결과 |
| --- | --- |
| [마을별 입력 분리](https://github.com/boowerk/Capstone_Project/commit/06017d0994643f751da491a15dc2927e9c5cb8cd) | 자동화 테스트에서 같은 시드로 후보 순서를 바꿔도 같은 마을이 선택됐습니다. |
| [월드 준비 신호 처리](https://github.com/boowerk/Capstone_Project/commit/707adee7b2dfd1729c27c7b633d5443af1fa6e5f) | 원격 클라이언트 3대가 각각 마을 7개를 생성한 뒤 같은 월드 버전의 준비 신호를 보냈습니다. |
| [마을 선택 최적화](https://short-payment-985.notion.site/Project-Eden-3d33c5f529e281b3bbfcf58e8196f617#41b3c5f529e281a9afc6d9cd04a62a37) | 후보 12개의 배치 영역을 재사용해 프리셋 조회를 132회에서 12회로 줄였습니다. |

마을 선택과 스트리밍 요청에 걸린 시간의 중앙값은 **15.58 ms에서 4.42 ms**로 줄었습니다. 같은 맵과 시드로 개선 전후 각 3회 측정했습니다. 이 최적화는 Codex를 활용한 개인 후속 작업입니다.

[개발 사례와 측정 기록](https://short-payment-985.notion.site/Project-Eden-3d33c5f529e281b3bbfcf58e8196f617) · [팀 저장소](https://github.com/boowerk/Capstone_Project)

## 다른 프로젝트

| 프로젝트 | 담당한 작업 | 코드 |
| --- | --- | --- |
| [GPU Particle & HDR Bloom](https://github.com/douyun0623/2025-shader-programming) | OpenGL과 GLSL로 파티클 2,500개를 그리고 밝은 영역에 블룸을 적용했습니다. | [블룸 합성](https://github.com/douyun0623/2025-shader-programming/blob/94b4b3b8e81d23aa61aec242c3f21612fcd4ed87/SimpleGame/Shaders/Texture.fs#L326-L387) |
| [Dash Hero](https://github.com/douyun0623/2026-spgp-dash-hero) | Kotlin 기반 Android 러너에서 대시 복귀와 스크롤을 분리해 화면이 밀리는 문제를 해결했습니다. | [스크롤 처리](https://github.com/douyun0623/2026-spgp-dash-hero/blob/4963804ec9a2e0e290c6eb5d7762d0c917acee4f/app/src/main/java/com/example/dashhero/game/scene/MainScene.kt#L347-L410) |
| [VALORANT-COPY](https://github.com/limdev59/VALORANT-COPY) · 2인 팀 | 서버가 할당한 ID로 내 캐릭터를 구분해 원격 플레이어의 상태만 갱신했습니다. | [플레이어 식별](https://github.com/limdev59/VALORANT-COPY/commit/78ba50aeff692f3df4493c266eed4a8f1c7797ab) |
| [Soul Knight 모작](https://github.com/douyun0623/2024-2dgp-project) | Python과 Pico2D로 구역별 전투 진행과 보스 맵 전환을 구현했습니다. | [구역 전환](https://github.com/douyun0623/2024-2dgp-project/blob/0f30c2a8e3af14e0a499791e6dab91497970187d/player.py#L69-L108) |
