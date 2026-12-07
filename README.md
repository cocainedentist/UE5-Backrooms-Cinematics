# UE5 Backrooms Cinematics
 
언리얼 엔진 5.7로 만든 백룸(The Backrooms) 단편 시네마틱입니다.
방호복을 입은 주인공이 백룸의 여러 레벨을 지나며 정체불명의 존재에게 쫓기는 내용을 Sequencer로 연출했습니다.
 
[![Backrooms Cinematic](https://img.youtube.com/vi/lqxa1Y-w0C4/maxresdefault.jpg)](https://youtu.be/lqxa1Y-w0C4)
 
▶ 이미지를 누르면 YouTube에서 영상을 볼 수 있습니다.
 
## 개요
 
| 항목 | 내용 |
| --- | --- |
| 엔진 | Unreal Engine 5.7 |
| 제작 기간 | 2026.01.27 ~ 2026.01.29 |
| 인원 | 2인 |
| 주요 기능 | Level Sequencer, Movie Render Queue, Camera Shake, Post Process |
 
## 구성
 
전체 영상은 마스터 시퀀스(`Master_Sequence`) 하나에 샷 단위 시퀀스를 이어 붙여 만들었습니다.
샷마다 필요한 레벨만 따로 만들어 두고(`SceneMaps`) 시퀀스에서 불러오는 방식이라, 두 사람이 서로 다른 샷을 동시에 작업해도 충돌이 적었습니다.
 
| 레벨 | 분위기 |
| --- | --- |
| Level 0 | 노란 벽지와 형광등이 끝없이 이어지는 사무실 |
| Level 1 | 콘크리트 기둥이 늘어선 창고 |
| Level 2 | 배관이 가득한 좁은 통로 |
| Level 3 | 물이 고인 어두운 시설 |
| Level 4 | 빈 사무실 공간 |
 
## 담당 파트 (이동현)
 
- **샷 연출**: Scene 001 ~ 003, 009 ~ 011, 020 ~ 023(엔딩)
  - 카메라 무빙, 컷 구성, 샷별 Camera Shake 설정
- **캐릭터 애니메이션**: 주인공(Hazmat) 애니메이션 작업
- **포스트 프로세스**: 레벨별 색감과 노출 조정
- **Level 3 물 표현**
- **팀 레포 관리**: 레벨 파일을 샷별로 나눠 Git 충돌 줄이기
 
## 폴더 구조
 
```
Content
├── Master_Sequence        # 전체 영상 마스터 시퀀스
├── MoviePreset            # Movie Render Queue 설정
├── Scenes_Cocaine         # 샷 시퀀스 (이동현)
├── Scenes_Dolphin         # 샷 시퀀스 (팀원)
├── SceneMaps              # 샷별 레벨
├── Backroom               # 캐릭터, 머티리얼, 메시, 카메라 셰이크
└── Backrooms_Music_Vol_1  # 배경음
```
 
## 실행 방법
 
1. 언리얼 엔진 5.7 설치
2. 레포 클론 후 `BackroomsCinematic.uproject` 실행
3. `Content/Master_Sequence`를 열고 재생
4. 렌더링은 Movie Render Queue에서 `MoviePreset`을 불러와 사용
 
## 사용한 에셋
 
- 배경음: Backrooms Music Vol.1 (출처 기입)
- 소품: Fab — 1970's Vintage Television, Old House Number, Debris, Simple Modern Table
- 그 외 레벨 메시와 캐릭터: 출처 기입
 
## Contributors
 
- [cocainedentist](https://github.com/cocainedentist) (이동현)
- [wrapp1n](https://github.com/wrapp1n)
 
