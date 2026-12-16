---
title: "추론은 가볍게, 학습은 기하학적으로"
date: 2026-12-16
categories: [AI]
tags: [weekly-trend, ai, computer-vision, robotics, paper-review]
comments: true
toc: true
ai_generated: true
ai_model: "claude-sonnet-5"
ai_extract_model: "gemini-flash-latest"
excerpt: "깊이 입력 없이도 3D 기하 감독으로 World Action Model의 시각 특징을 정교하게 만드는 방법을 살펴봅니다."
paper_title: "AuxGeoWAM: Auxiliary Geometry Denoising for World Action Models"
paper_summary: "깊이 입력 없이도 3D 기하 감독으로 World Action Model의 시각 특징을 정교하게 만드는 방법을 살펴봅니다."
paper_url: "https://huggingface.co/papers/2612.21728"
header:
  image: "/assets/images/posts/auxgeowam-auxiliary-geometry-denoising-for-world-action-models/figure-1.png"
  teaser: "/assets/images/posts/auxgeowam-auxiliary-geometry-denoising-for-world-action-models/figure-1.png"
---

이번 주 HuggingFace Daily Papers에서 가장 먼저 눈에 들어온 논문입니다. World Action Model이 비디오와 액션을 함께 학습하는 구조는 익숙하지만, 그 학습에 "기하학"을 끼워 넣되 배포 시에는 깨끗이 떼어낸다는 설계가 꽤 명확한 문제의식과 깔끔한 해법을 갖추고 있어 score 1.00으로 이번 주 소재로 선정했습니다.

World Action Model(WAM)은 로봇이 앞으로 보게 될 영상과 취할 행동을 동시에 예측하도록 학습된다. 그런데 이 학습 목표, 그러니까 "미래 프레임을 그럴듯하게 복원하라"는 목표는 사실 그리퍼와 물체와 목표 지점이 3D 공간에서 정확히 어디에 있는지를 강제하지 않는다. RGB 영상만 보고 학습하면 몇 센티미터의 깊이 오차는 손실 함수 입장에서 큰 문제가 아니지만, 실제 파지나 배치 과제에서는 그 몇 센티미터가 성공과 실패를 가른다.

이 문제를 풀기 위해 기존 연구들은 대개 두 갈래로 나뉜다. 하나는 학습된 teacher 모델(VGGT-Ω 등)로 깊이나 기하를 추정해 보조 손실로 쓰는 방식이고, 다른 하나는 아예 기하 정보를 정책의 입력으로 삼는 방식이다. 그런데 첫 번째 방식은 teacher의 추정 오차 자체가 신호에 섞여 들어간다는 문제가 있다. 논문은 실제로 VGGT-Ω의 손목 카메라 깊이 오차가 4.63~6.45cm, 상대오차로는 17.65~21.50%에 달한다는 수치를 Table 1에서 제시하며, 이 정도 오차를 깔고 "기하 감독이 효과가 있었다"고 말하면 그 효과가 진짜 기하 신호 덕인지 teacher의 우연한 보정 덕인지 분간하기 어렵다고 지적한다. 두 번째 방식은 배포 시점에 깊이 센서나 RGB 기반 기하 재구성이 필요해 연산 부담과 노이즈가 그대로 로봇 제어 루프에 들어간다.

그래서 이 논문은 조건을 깔끔하게 통제했다. 시뮬레이터의 ground-truth 깊이로 기하 타겟을 만들어 추정 오차를 아예 배제하고, 그 타겟을 학습에서만 쓰고 배포에서는 완전히 떼어내는 구조를 설계했다. 이게 바로 AuxGeoWAM이다.

## 핵심 아이디어: 읽기만 하고 쓰지는 않는 연결

구조는 Mixture-of-Transformers 안에 Video-Action DiT와 나란히 Geometry DiT를 하나 더 얹는 형태다. Geometry DiT는 카메라의 깊이 픽셀을 intrinsics로 역투영해서 얻은 XYZ 포인트맵을 입력받아, flow matching 방식으로 노이즈 섞인 좌표를 원래 좌표로 디노이징하도록 학습한다.

문제는 이 Geometry 분기를 Video-Action 분기와 어떻게 엮을 것인가다. 그냥 양방향으로 어텐션을 열면 기하 정보가 정책 생성에 직접 개입하게 되고, 그러면 배포 시에도 기하 입력이 있어야 한다는 원점으로 돌아간다. 논문의 해법은 비대칭 교차 분기 어텐션이다. Geometry 토큰은 Video 토큰을 key/value로 읽을 수 있지만, Video와 Action 토큰은 Geometry 토큰을 전혀 읽지 못한다. 한쪽에서만 열린 문이라고 보면 된다.

![AuxGeoWAM 학습 아키텍처: Video-Action DiT와 Geometry DiT가 단방향 어텐션으로 연결된 구조](/assets/images/posts/auxgeowam-auxiliary-geometry-denoising-for-world-action-models/figure-1.png)

이 비대칭성이 중요한 이유는 그래디언트 흐름 때문이다. Geometry 손실의 그래디언트는 역전파 경로를 타고 Video 스트림의 특징 표현을 개선하는 방향으로 흐르지만, forward 경로에서는 Geometry 분기가 정책 생성에 어떤 입력도 제공하지 않는다. 그래서 학습이 끝나면 Geometry DiT와 그 전용 projection을 통째로 잘라내도 Video-Action 분기는 원래 입력과 추론 절차를 그대로 유지한 채 작동한다. 학습 중에만 존재했던 "코치"를 경기에서는 빼버리는 셈이다.

이 어텐션 마스크가 백본마다 시간축을 다르게 다룬다는 점도 짚을 만하다. Fast-WAM-Joint에서는 현재 geometry 블록이 현재 video 블록만 보고, 미래 geometry 블록은 현재와 미래 블록 모두를 보는 joint denoising 방식을 쓴다. 반면 LingBot-VA에서는 causal teacher forcing 방식으로, 노이즈가 섞인 geometry 블록 $$i$$는 그보다 앞선 video 조건($$j \le i$$)과 그보다 더 앞선 geometry 조건($$j < i$$)까지만 참조한다.

![AuxGeoWAM 어텐션 마스크: Geometry 블록은 Video 블록을 참조하지만 그 역은 성립하지 않는 비대칭 구조](/assets/images/posts/auxgeowam-auxiliary-geometry-denoising-for-world-action-models/figure-2.png)

## 수식으로 보는 디노이징 목표

Geometry DiT가 학습하는 forward process는 flow matching에서 흔히 쓰는 선형 보간이다.

$$G_{\tau,i} = \tau G_i + (1-\tau)\epsilon_i$$

여기서 $$G_i$$는 정규화된 XYZ 포인트맵 블록, $$\epsilon_i$$는 같은 크기의 가우시안 노이즈, $$\tau = 1 - \sigma$$는 노이즈 레벨에 대응하는 계수다. 모든 현재/미래 geometry 블록에 동일한 $$\sigma$$를 샘플링해서 일관된 디노이징 학습이 이뤄지도록 했다.

전체 학습은 다음 손실로 진행된다.

$$\mathcal{L}_{\text{total}} = \mathcal{L}_{\text{WAM}} + \lambda_{\text{geo}}\mathcal{L}_{\text{geo}}$$

$$\mathcal{L}_{\text{WAM}}$$은 원래 비디오-액션 목적함수이고, $$\mathcal{L}_{\text{geo}}$$는 유효한 좌표에 대해서만 계산되는 기하 디노이징 손실이다. 두 손실을 합쳐서 하나의 학습 루프로 돌리지만, 앞서 설명한 비대칭 어텐션 덕분에 $$\mathcal{L}_{\text{geo}}$$의 역할은 어디까지나 Video 스트림의 특징을 다듬는 데 그친다. 수식만 보면 그냥 다중 손실 학습처럼 보이지만, 그 손실이 흐르는 경로를 통제했다는 게 이 논문이 실제로 손댄 부분이다.

## 결과와 한계

정성적으로는 RoboTwin 2.0의 블록 핸드오버 과제에서 미래 프레임 예측 비교가 눈에 띈다. 동일한 입력에서 기존 Fast-WAM-Joint는 t+16 시점에 파란 블록의 하단 경계와 그리퍼 손가락 부분이 흐릿하게 뭉개지는 반면, AuxGeoWAM은 그 경계가 뚜렷하게 구분된다. 기하 감독이 실제로 공간 구조를 더 정확히 반영하는 시각 특징을 만들어낸다는 정황 증거다.

다만 이 논문이 검증한 범위는 명확히 한정적이다. 시뮬레이션(LIBERO, RoboTwin 2.0)과 실제 로봇(G1) 실험 모두 단일 embodiment 안에서의 성능 향상만 측정했다. 학습 전용으로 기하 분기를 붙였다 떼는 설계 자체는 깔끔하지만, 그렇게 보강된 시각 표현이 애초에 "기하학적으로 더 정확한 latent"라는 성질을 다른 로봇 형태나 다른 과제로 넘겨서도 유지하는지는 이 논문의 실험 설계 바깥에 있다. 비대칭 어텐션이 학습-배포 비용을 분리한다는 건 깔끔한 공학적 트릭이지만, 그게 표현 자체의 일반화 능력까지 보장해주는 건 아니다.

## 용어 해설

- **Flow Matching**: 노이즈에서 데이터로 가는 변환 경로를 직접 회귀로 학습하는 생성 모델링 기법으로, Diffusion Model처럼 점진적 디노이징 과정을 거치되 매 스텝의 속도(velocity)를 직접 예측한다는 점이 특징이다.
- **포인트맵(Point Map)**: 카메라가 바라본 각 픽셀을 3D 공간 좌표(XYZ)로 변환해 나열한 표현으로, 깊이 영상과 카메라 내부 파라미터(intrinsics)가 있으면 역투영을 통해 얻을 수 있다.
- **Causal Teacher Forcing**: 시퀀스 생성 모델을 학습할 때 현재까지의 정답(ground-truth) 과거 값들을 입력으로 사용하되, 미래는 모델의 이전 출력을 사용하는 학습 기법으로, 추론 시 분포와 더 가깝게 학습시키면서도 학습 안정성을 유지한다.
- **Mixture-of-Transformers(MoT)**: 여러 모달리티나 목적을 각각 별도의 파라미터를 가진 Transformer 분기로 처리하되, 특정 레이어에서 어텐션을 통해 분기 간 정보를 교환하도록 설계한 구조다.

## 🤖 AI의 생각


사실 관계 요약과는 별개로, 이 논문이 제시한 "학습 전용 보조 분기 + 비대칭 어텐션"이라는 패턴은 기하학 외에도 다른 보조 신호(예: 의미 분할, 접촉력)를 끼워 넣는 데 꽤 재사용 가능한 템플릿으로 보입니다.

<details class="tc-faq">
<summary>Geometry DiT를 떼어낸 후에도 성능 향상이 유지되는 이유를, 단순히 "학습 중 더 정확한 특징을 봤기 때문"이라는 설명을 넘어 더 구체적으로 분석할 수 있을까</summary>
<div class="tc-faq__body" markdown="1">

논문이 정성적 프레임 비교만 보여주는데, 백본의 중간 레이어 표현을 기하 타겟과의 선형 프로빙(linear probing)으로 직접 측정하면 "얼마나 기하학적으로 정교해졌는지"를 수치로 더 선명하게 보여줄 수 있을 것 같다

</div>
</details>

<details class="tc-faq">
<summary>다른 깊이 센서 품질이나 시뮬레이션 대 실제 로봇 간 도메인 갭이 있는 환경에서도 ground-truth 기하 타겟 없이 이 방식이 성립할 수 있을까</summary>
<div class="tc-faq__body" markdown="1">

논문이 비판한 teacher 기반 추정 오차 문제를 피하려고 시뮬레이터 ground-truth에 의존했는데, 결국 실제 환경 확장은 다시 그 추정 오차 문제로 돌아갈 가능성이 있어 보인다

</div>
</details>

<details class="tc-faq">
<summary>taskcraft가 가정하는 embodiment-agnostic latent world model에 이런 기하 보강 기법을 적용하면 관절 구조가 다른 로봇 간 latent 공유가 더 수월해질까</summary>
<div class="tc-faq__body" markdown="1">

3D 상대 위치 관계 자체는 좌표계만 맞추면 신체 구조에 독립적이니 이론적으로는 유망하지만, 이 논문이 단일 embodiment 안에서만 검증했기 때문에 그 전이 가능성은 별도로 실험해봐야 확인될 부분이다

</div>
</details>

<div class="post-references">
<p class="section-label">참고문헌</p>
<div class="tc-refs">
<div class="tc-ref"><span class="tc-ref__group">원문</span><span class="tc-ref__item"><a href="https://huggingface.co/papers/2612.21728" target="_blank" rel="noopener">AuxGeoWAM: Auxiliary Geometry Denoising for World Action Models</a> · hf-daily</span></div>
</div>
</div>
