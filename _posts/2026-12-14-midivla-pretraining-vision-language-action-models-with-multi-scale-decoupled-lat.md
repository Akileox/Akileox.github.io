---
title: "인터넷 영상도 로봇 데이터가 될 수 있다"
date: 2026-12-14
categories: [AI]
tags: [weekly-trend, ai, computer-vision, robotics, paper-review]
comments: true
toc: true
ai_generated: true
ai_model: "claude-sonnet-5"
ai_extract_model: "gemini-flash-latest"
excerpt: "외부 센서 없이 영상만으로 행동과 외형을 분리해 VLA를 사전학습하는 MiDiVLA를 읽었습니다."
paper_title: "MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos"
paper_summary: "외부 센서 없이 영상만으로 행동과 외형을 분리해 VLA를 사전학습하는 MiDiVLA를 읽었습니다."
paper_url: "https://huggingface.co/papers/2612.16918"
header:
  image: "/assets/images/posts/midivla-pretraining-vision-language-action-models-with-multi-scale-decoupled-lat/figure-1.png"
  teaser: "/assets/images/posts/midivla-pretraining-vision-language-action-models-with-multi-scale-decoupled-lat/figure-1.png"
---

## 들어가며

이번 주는 MiDiVLA라는 논문을 골랐습니다. HuggingFace Daily Papers에서 score 1.00으로 집계된, 이번 주 커뮤니티 관심도가 가장 높았던 논문 중 하나입니다. taskcraft 프로젝트에서 계속 고민하던 "embodiment에 덜 종속적인 표현을 어떻게 뽑을 것인가"라는 질문과 방법론적으로 거의 겹치는 지점이 있어서, 단순히 점수가 높아서가 아니라 내용적으로도 깊게 읽을 가치가 있다고 판단했습니다.

## 문제 제기: 로봇은 왜 늘 데이터가 부족한가

VLA(Vision-Language-Action) 모델을 학습시키려면 결국 로봇이 직접 움직이며 수집한 원격 조작(teleoperation) 데이터가 필요하다. 문제는 이 데이터가 너무 비싸다는 점이다. 사람이 직접 로봇 팔을 조작해 하나하나 시연을 만들어야 하고, 그마저도 특정 작업, 특정 환경에 갇혀 있어서 모델이 보지 못한 상황에 취약하다. 반면 유튜브 같은 인터넷 영상에는 사람이 물건을 집고, 옮기고, 조작하는 장면이 사실상 무한에 가깝게 쌓여 있다. 이 영상들을 로봇 학습에 쓸 수 있다면 데이터 병목은 상당 부분 풀린다.

문제는 이 영상에 행동 레이블이 없다는 것이다. 그래서 등장한 접근이 역동역학 모델(IDM)과 미래 프레임 예측 모델(FDM)을 이용해 연속된 두 프레임 사이에서 "무엇이 변했는가"를 잠재 벡터로 뽑아내고, 이를 잠재 행동(latent action)으로 쓰는 방식이다.

## 왜 안 됐는지: 외형 유출이라는 함정

이 접근이 그대로 잘 작동하면 좋았겠지만, 실제로는 '외형 유출(Appearance Leakage)'이라는 고질적인 문제가 있다. IDM과 FDM은 결국 픽셀 재구성 손실로 학습되는데, 이 손실 함수 입장에서는 카메라 시점이 바뀌거나 조명이 변하거나 배경 질감이 달라지는 것도 "다음 프레임을 설명하는 유효한 원인"이다. 즉 모델은 실제로 손이 물체를 어떻게 움직였는지(동역학)와, 단지 화면이 어떻게 보이는지(외형)를 구분하지 않고 둘 다 잠재 행동 토큰에 욱여넣는다. 그 결과 뽑힌 토큰은 다른 로봇, 다른 환경으로 옮기면 쓸모가 없어진다.

이를 막으려고 손 키포인트나 광학 흐름 같은 외부 추정기를 끌어다 쓰는 시도도 있었지만, 가림(occlusion)이 생기거나 도메인이 바뀌면 추정기 자체가 흔들리고, 애초에 사람이 정의한 모션 표현에 묶여버려서 실제 조작 동역학과 어긋나는 경우가 많았다. 외부 신호에 기대지 않고, 순수하게 동역학 모델링만으로 외형과 행동을 분리할 방법이 필요했다.

## 고친 방법: 어디에 병목을 둘 것인가

MiDiVLA 저자들은 먼저 다중 스케일 잔차 양자화(MSRQ) 구조에서 각 스케일에 노이즈를 주입하는 섭동 실험을 돌려봤다. 여기서 두 가지 관찰이 나온다. 첫째, 특정 중간 스케일이 미래 프레임 재구성에 민감하긴 하지만, 그렇다고 그 스케일이 행동 정보를 독점하는 건 아니다(민감도 비독점성). 둘째, 더 중요한 발견인데, 병목을 세밀한(하위) 스케일에 걸면 행동 정보가 그 이전 스케일로 우회해서 새어나간다. 잔차 양자화는 순차적으로 정보를 쌓는 구조라서, 뒤쪽에 제약을 걸어도 앞쪽 경로가 열려 있으면 거기로 도망간다는 뜻이다. 반대로 가장 거친 첫 번째 스케일(Scale 1)은 더 이상 앞서가는 경로가 없으므로, 여기에 제약을 걸어야만 행동 정보를 완전히 국소화할 수 있다.

![병목 위치에 따른 스케일별 행동 정보 할당 변화](/assets/images/posts/midivla-pretraining-vision-language-action-models-with-multi-scale-decoupled-lat/figure-1.png)

이 통찰을 바탕으로 두 가지 장치를 추가한다. 하나는 퇴화 제약 브랜치다. Scale 1 벡터에 노이즈를 섞은 다음, FDM 디코더가 미래 프레임이 아니라 아예 변화가 없는 초기 상태($$S_x$$)로 되돌아가도록 강제한다. 이렇게 하면 "상태가 바뀌었다"는 핵심 정보가 Scale 1에 몰리고, 나머지 미세 스케일은 질감이나 배경 같은 잔차 디테일만 담당하게 된다. 다른 하나는 시간적 합성 브랜치다. 연속된 두 구간에서 뽑은 Scale 1 벡터를 단순히 더해서 두 단계 뒤의 미래를 예측하도록 학습시킨다. 이게 되려면 Scale 1 토큰이 프레임 하나에 묶인 노이즈가 아니라, 재사용 가능하고 선형적으로 합성 가능한 동역학 표현이어야 한다.

![퇴화 제약과 시간적 합성 브랜치를 포함한 다중 스케일 동역학 모델 아키텍처](/assets/images/posts/midivla-pretraining-vision-language-action-models-with-multi-scale-decoupled-lat/figure-2.png)

최종적으로는 이렇게 걸러낸 Scale 1 토큰(총 9개)만을 비디오의 행동 의사 레이블로 삼아 VLA를 사전학습하고, 소량의 실제 로봇 궤적으로 저수준 실행 헤드를 미세조정한다.

## 결과와 한계

섭동 실험 결과는 저자들의 가설을 꽤 명확하게 뒷받침한다. 퇴화 제약을 Scale 2나 3에 걸면 그보다 앞선 스케일을 훼손해도 여전히 미래 예측이 크게 흔들리는 반면, Scale 1에 걸면 딱 그 지점만 건드렸을 때 예측이 초기 상태로 붕괴하고 다른 스케일은 영향을 거의 받지 않는다. 즉 행동 정보가 정말로 한 곳에 모였다는 걸 SSIM 수치로 보여준다.

다만 아쉬운 지점도 있다. 이 논문은 사람 영상에서 뽑은 표현을 아예 다른 형태의 에이전트(가령 네 발 로봇이나 휴머노이드가 아닌 전혀 다른 embodiment)로 이식하는 실험까지는 다루지 않는다. 같은 로봇 팔 계열 안에서 영상 사전학습 후 미세조정하는 구조에 머무르기 때문에, "embodiment를 완전히 건너뛸 수 있는가"라는 더 어려운 질문은 열려 있는 채로 남는다. 또한 Scale 1에 몰아넣은 9개 토큰이 충분히 표현력 있는 병목인지, 작업이 복잡해질수록 이 숫자가 모자라지는 않을지도 논문만으로는 확신하기 어렵다.

## 용어 해설

- **SSIM (Structural Similarity Index)**: 두 이미지가 구조적으로 얼마나 비슷한지를 측정하는 지표로, 단순 픽셀 차이가 아니라 밝기, 대비, 구조 패턴을 함께 비교한다.
- **VQ-VAE 코드북**: 연속적인 특징 벡터를 유한한 개수의 대표 벡터(코드) 집합으로 대응시켜 이산 토큰처럼 다루게 하는 방식으로, 코드북은 그 대표 벡터들의 모음을 뜻한다.
- **Stop-gradient (sg)**: 역전파 과정에서 특정 텐서로는 그래디언트가 흘러가지 않도록 끊어주는 연산자로, 두 모듈을 번갈아 안정적으로 학습시킬 때 자주 쓰인다.

## 🤖 AI의 생각


개인적인 의견을 덧붙이면, 이 논문이 흥미로운 이유는 결과 수치보다 "병목을 어디에 둘 것인가"라는 질문 자체를 섭동 실험으로 먼저 검증하고 설계로 넘어간 순서에 있다고 본다.

더 생각해볼 것

<details class="tc-faq">
<summary>Scale 1에 9개 토큰이라는 설계가 작업 복잡도가 크게 늘어나도 그대로 유지될 수 있을까</summary>
<div class="tc-faq__body" markdown="1">

논문은 단일 작업 범위 내 실험이 중심이라 토큰 수를 늘렸을 때 외형 유출이 다시 새어 들어오는지는 별도로 확인해볼 가치가 있다

</div>
</details>

<details class="tc-faq">
<summary>taskcraft가 찾는 embodiment 간 이식 가능성을 이 논문의 Scale 1 토큰으로 직접 검증한다면 어떤 실험이 가장 설득력 있을까</summary>
<div class="tc-faq__body" markdown="1">

사람 영상에서 뽑은 Scale 1 토큰을 전혀 다른 팔 형태나 그리퍼 구조를 가진 로봇의 실행 헤드에 붙여 보고 미세조정 데이터 양 대비 성능 곡선을 비교하는 실험이 핵심일 것 같다

</div>
</details>

<details class="tc-faq">
<summary>퇴화 제약이 강제하는 no-transition 상태가 실제로는 완전한 정지가 아니라 미세한 흔들림이 있는 영상에서도 잘 작동할까</summary>
<div class="tc-faq__body" markdown="1">

논문의 섭동 실험은 비교적 깨끗한 조작 영상 기준이라, 카메라 흔들림이 섞인 야생(in-the-wild) 영상에서도 같은 분리가 유지되는지는 추가 검증이 필요해 보인다

</div>
</details>

<div class="post-references">
<p class="section-label">참고문헌</p>
<div class="tc-refs">
<div class="tc-ref"><span class="tc-ref__group">원문</span><span class="tc-ref__item"><a href="https://huggingface.co/papers/2612.16918" target="_blank" rel="noopener">MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos</a> · hf-daily</span></div>
</div>
</div>
