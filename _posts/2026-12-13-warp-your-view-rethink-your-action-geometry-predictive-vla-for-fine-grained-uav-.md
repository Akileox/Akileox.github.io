---
title: "서론"
date: 2026-12-13
categories: [AI]
tags: [core-paper, ai, computer-vision, robotics, paper-review]
comments: true
toc: true
ai_generated: true
ai_model: "claude-sonnet-5"
ai_extract_model: "gemini-flash-latest"
excerpt: "Language-guided UAV navigation requires connecting instructions to three-dimensional motion and its visual consequences. Vision-language-action models"
paper_title: "Warp Your View, Rethink Your Action: Geometry-Predictive VLA for Fine-Grained UAV Navigation"
paper_summary: "Language-guided UAV navigation requires connecting instructions to three-dimensional motion and its visual consequences. Vision-language-action models"
paper_url: "https://arxiv.org/abs/2612.17206v1"
header:
  image: "/assets/images/posts/warp-your-view-rethink-your-action-geometry-predictive-vla-for-fine-grained-uav-/figure-1.png"
  teaser: "/assets/images/posts/warp-your-view-rethink-your-action-geometry-predictive-vla-for-fine-grained-uav-/figure-1.png"
---

## 서론

이번 주 노트로 고른 논문은 "Warp Your View, Rethink Your Action"입니다. 스코어링은 0.50으로 특별히 화제성이 높은 논문은 아니지만, VLA(Vision-Language-Action) 계열 연구를 처음 접하는 분들이 "이 분야가 지금 무슨 문제로 씨름하고 있는가"를 한눈에 볼 수 있는 좋은 사례라서 골랐습니다. 로봇팔이나 자율주행이 아니라 드론(UAV) 제어라는 다소 생소한 응용이지만, 다루는 핵심 질문, 즉 "언어로 지시받은 로봇이 3차원 공간을 어떻게 이해하고 행동해야 하는가"는 VLA 전반에 공통되는 질문입니다. 이 글에서는 Imitation Learning의 가장 기본적인 방법인 Behavior Cloning부터 시작해서, 이 논문이 왜 그걸로는 부족하다고 판단했고 무엇을 더했는지 순서대로 풀어보겠습니다.

## Behavior Cloning부터 다시 짚기

수업에서 배운 Imitation Learning의 가장 단순한 형태는 Behavior Cloning(BC)이다. 전문가가 남긴 궤적 데이터, 즉 관측 $$s_t$$와 그때 전문가가 취한 행동 $$a_t^*$$ 쌍을 모아두고, 정책 네트워크가 $$s_t$$를 보고 $$a_t^*$$를 예측하도록 지도 학습으로 훈련시키는 방식이다. 수식으로 쓰면 그냥 회귀 손실이다.

$$\mathcal{L} = \rho(a_t, a_t^*)$$

여기서 $$\rho$$는 L1이든 L2든 거리 함수다. 이게 전부다. 복잡한 보상 설계도 필요 없고, 환경과 상호작용하며 탐험할 필요도 없다. 문제는 이 단순함 자체가 약점이라는 점이다. BC는 "관측에서 행동으로"의 매핑만 배우기 때문에, 그 관측이 3차원 공간에서 정확히 무엇을 의미하는지는 전혀 모른다. 카메라에 찍힌 2D 이미지 한 장을 보고 행동을 내놓을 뿐, 그 장면의 깊이나 구조를 명시적으로 추론하지 않는다.

최근 VLA 모델들은 여기에 언어 지시를 추가했다. 이미지뿐 아니라 "저 빨간 상자로 가라" 같은 자연어 명령까지 입력으로 받아서, 대규모 언어 모델이 가진 상식과 지시 이해 능력을 행동 생성에 끌어온 것이다. 그런데 이 논문이 지적하는 지점은, VLA가 언어는 잘 이해해도 공간은 여전히 암묵적으로만 다룬다는 것이다. 3D 구조를 명시적으로 복원하거나 예측하는 과정이 모델 어디에도 없다.

## 왜 안 됐는가: 드론이라는 어려운 무대

이 문제가 드론 제어에서 특히 두드러지는 이유가 있다. 로봇팔은 베이스가 고정되어 있고 카메라 시점 변화가 비교적 완만하다. 하지만 UAV는 3차원 병진 이동과 Yaw 회전을 동시에 수행하기 때문에 시점이 매우 급격하게 바뀐다. 한 프레임에서 보이던 물체가 다음 순간 화면 밖으로 사라지거나, 반대로 안 보이던 영역이 갑자기 시야에 들어온다.

이런 상황에서 World Action Model처럼 "다음 프레임이 어떻게 보일지"를 직접 예측하려는 접근도 있었다. 그런데 차폐(가려짐) 영역이 급격히 바뀌는 드론 환경에서는 이 예측 자체가 너무 불안정하다. 반대로 3D 재구성에 특화된 기하학적 파운데이션 모델(Geometric Foundation Model, GFM)들은 깊이나 포인트 클라우드를 정확히 복원하는 데는 강하지만, 애초에 언어 지시를 받아본 적이 없어서 "우회해서 접근하라" 같은 명령과 기하 구조를 연결 짓는 사전 지식이 없다.

정리하면, VLA는 언어는 알지만 공간을 모르고, GFM은 공간은 알지만 언어를 모른다. 그리고 같은 장면이라도 명령에 따라(접근, 우회, 선회) 요구되는 궤적이 완전히 달라지므로, 이 둘을 합치되 제안된 행동이 만들어낼 미래 기하를 미리 상상하고 그 결과를 다시 행동에 반영하는 피드백 루프가 필요하다는 것이 이 논문의 출발점이다.

## 고친 방법: View Warping으로 미래를 미리 그려보기

이 논문이 제안하는 WARPGEO-VLA의 핵심 아이디어는 단순하다. 행동을 한 번에 결정하지 말고, 일단 제안한 다음 그 행동이 만들 결과를 기하학적으로 미리 그려보고, 그 그림을 보고 행동을 다시 고치자는 것이다. 전체 파이프라인은 다섯 단계로 이루어진다.

첫 번째 단계는 지시 조건부 모션 제안이다. Qwen3.5 기반의 MLLM이 현재 이미지 $$I_t$$, 언어 지시 $$\ell$$, 누적된 상태 정보를 입력받아 일단 1차 모션 제안 $$a_t^p$$를 내놓는다. 이때 액션 쿼리 토큰 $$H_t^{act}$$도 함께 뽑아내는데, 이 토큰 안에는 "지금 지시가 무엇을 요구하는지"에 대한 맥락 정보가 담겨 있다.

두 번째 단계는 현재 장면의 깊이 추정이다. Depth Anything 3라는 기하 백본을 써서 현재 단안 RGB 이미지에서 3D 포인트 클라우드 $$X_t(u)$$를 복원한다.

세 번째 단계가 이 논문의 이름이 된 View Warping이다. 1단계에서 나온 모션 제안을 카메라 좌표 변환 $$T_{t+H \leftarrow t}$$로 바꾸고, 2단계에서 얻은 깊이 정보와 결합해서 "이 모션을 실행하면 미래 시점에서는 장면이 이렇게 보일 것이다"를 미리 렌더링한다. 구체적으로는 현재 픽셀들을 바이리니어 스플래팅(bilinear forward-splatting)이라는 방식으로 미래 시점에 투영한다.

$$u'(u) = \pi(K(R_t X_t(u) + t_t))$$

여기서 $$u$$는 현재 픽셀, $$(R_t, t_t)$$는 제안된 모션이 만드는 회전과 이동, $$\pi$$는 3D 점을 다시 2D 픽셀로 투영하는 함수다. 이렇게 계산한 투영 위치를 바탕으로 미래 시점의 RGB 영상을 근사한다.

$$\tilde{I}_{t+H}(v) = \frac{\sum_u m_t(v, u) w(v, u'(u)) I_t(u)}{\max(\sum_u m_t(v, u) w(v, u'(u)), \varepsilon)}$$

당연히 완벽하게 채워지지는 않는다. 원래 안 보이던 영역, 즉 차폐되어 있던 부분은 투영할 소스 픽셀이 없으므로 구멍(hole)으로 남는다. 이 구멍의 위치를 마스크 $$M_{hole}$$로 따로 기록해 둔다.

네 번째 단계에서, 워핑으로 만든 근사 미래 이미지와 구멍 마스크를 다시 같은 기하 백본에 넣어서 진짜 미래 깊이 $$\hat{D}_{t+H}$$를 예측한다. 이때 1단계에서 받아온 액션 토큰 $$H_t^{act}$$도 함께 입력해서, 미래 기하 예측 과정에서 얻어진 공간적 피처가 액션 토큰에 다시 녹아들게 한다. 이렇게 업데이트된 토큰 $$\bar{H}_t^{act}$$로부터 최종 정제된 행동 $$a_t$$를 뽑는다. 즉 처음 제안한 행동이 "이런 미래 장면을 만들 것이다"를 먼저 계산해보고, 그 결과를 보고 행동을 한 번 더 다듬는 구조다.

다섯 번째 단계는 안정적인 그래디언트 라우팅 및 공동 학습이다. 워핑 단계에서 쓰이는 깊이와 포즈 값에는 Stop-gradient를 걸어서, 재투영 과정에서 생기는 기하학적 오차가 거꾸로 전체 네트워크를 불안정하게 만드는 것을 막는다. 대신 미래 기하 예측에서 나온 손실은 액션 토큰을 거쳐 다시 MLLM 쪽으로 흘러가도록 설계해서, 언어 모델이 "내가 제안한 행동의 공간적 결과가 어땠는지"를 학습 신호로 받을 수 있게 했다.

![WARPGEO-VLA 파이프라인: VLA의 모션 제안, 현재 깊이 추정, View Warping, 미래 깊이 예측과 액션 정제의 네 단계 구조](/assets/images/posts/warp-your-view-rethink-your-action-geometry-predictive-vla-for-fine-grained-uav-/figure-2.png)

전체 손실 함수는 제안 행동에 대한 BC 손실, 정제 행동에 대한 BC 손실, 현재 깊이 손실, 미래 깊이 손실 네 개를 단순히 더한 형태다.

$$\mathcal{L} = \mathcal{L}_p + \mathcal{L}_f + \mathcal{L}_c + \mathcal{L}_d$$

결국 행동을 지도하는 신호 자체는 여전히 전문가 궤적을 따라가는 Behavior Cloning이다. 다만 그 BC 손실을 걸기 전에, 행동이 만들 기하학적 결과를 한 번 시뮬레이션해보고 그 결과를 액션 디코딩에 반영하는 내부 루프가 추가되었을 뿐이다.

## 왜 이 설계인가: VLA와 GFM이 서로의 빈틈을 메운다

![정책 패러다임 비교: VLA, World Action Model, GFM, 그리고 WARPGEO-VLA가 공간 인식과 언어 이해를 각각 어떻게 다루는지](/assets/images/posts/warp-your-view-rethink-your-action-geometry-predictive-vla-for-fine-grained-uav-/figure-1.png)

이 설계가 말이 되는 이유를 다시 정리하면 이렇다. 기존 VLA나 World Action Model은 시각 언어 표현에서 곧바로 행동이나 다음 잠재 상태를 뽑아내므로 3D 인식이 암묵적인 수준에 머문다. 반대로 GFM 기반 정책은 3D 구조는 정확히 다루지만 언어 지시와의 연결고리가 없다. WARPGEO-VLA는 VLA가 언어 지시의 의미를 해석해서 1차 행동을 제안하게 하고, 그 제안을 기하학적으로 미리 펼쳐본 다음, 거기서 얻은 공간 정보를 다시 행동 디코딩에 되먹이는 구조로 둘을 이어 붙였다. 중요한 포인트는 미래 장면을 픽셀 단위로 통째로 예측하지 않는다는 점이다. 워핑으로 1차 근사 이미지를 만들고, 거기서 생기는 구멍만 기하 모델이 채우도록 역할을 쪼갰기 때문에, 액션과 무관한 텍스처나 조명 디테일을 예측하는 데 모델 용량을 낭비하지 않는다.

## 한계와 남는 질문

다만 이 논문이 다루는 범위는 명확히 UAV라는 단일 embodiment 안에 한정되어 있다. 현재와 미래 두 시점 모두에서 동일한 DA3 백본을 공유하는 설계는 기하 예측의 일관성을 높이는 데는 좋지만, 만약 로봇의 형태나 카메라 배치가 완전히 다른 플랫폼으로 이 구조를 옮기려 한다면 워핑에 쓰이는 포즈 변환 모델 자체를 새로 설계해야 할 것이다. 또한 Stop-gradient로 안정성을 확보한 대신, 워핑 단계의 기하 오차가 학습 과정에서 얼마나 빨리 개선되는지, 그리고 그 개선이 최종 행동 품질에 정량적으로 얼마나 기여하는지는 본문에서 더 깊이 들여다볼 여지가 있다.

## 용어 해설

- **Behavior Cloning (BC)**: 전문가가 남긴 (관측, 행동) 쌍을 지도 학습으로 모방하는 가장 기본적인 Imitation Learning 기법. 환경과 상호작용하지 않고 정답 데이터만으로 정책을 학습한다.
- **깊이 추정(Depth Estimation)**: 하나 혹은 여러 장의 2D 이미지로부터 각 픽셀이 카메라로부터 얼마나 떨어져 있는지(깊이 값)를 예측하는 컴퓨터 비전 과제.
- **바이리니어 스플래팅(Bilinear Splatting)**: 소스 이미지의 픽셀 값을 목표 좌표로 옮길 때, 정확히 한 점이 아니라 주변 격자점들에 가중치를 나누어 분배함으로써 부드럽게 보간하는 렌더링 기법.
- **Stop-gradient**: 순전파에서는 값을 그대로 사용하되, 역전파 시에는 그 경로로 그래디언트가 흐르지 않도록 막는 연산. 특정 중간 결과가 학습을 불안정하게 만들 때 분리 목적으로 쓴다.

## 🤖 AI의 생각


개인적인 감상을 덧붙이자면, 이 논문에서 가장 인상 깊었던 선택은 World Model의 예측 대상을 RGB 픽셀 전체가 아니라 깊이(기하)로 좁혔다는 점이다. 사실 요약과는 별개로, 이건 "세계 모델이 꼭 화면 전체를 그릴 필요는 없고 과제에 필요한 최소한의 물리량만 예측해도 충분하다"는 꽤 실용적인 절충으로 보인다.

<details class="tc-faq">
<summary>워핑으로 생긴 구멍 영역의 비율이 커질수록(예: 급격한 Yaw 회전 시) 미래 깊이 예측과 최종 행동 품질이 실제로 얼마나 나빠지는지 본문에는 정량적 분석이 부족한데, 이 부분이 성능의 진짜 병목일 가능성은 없을까.</summary>
<div class="tc-faq__body" markdown="1">

논문이 제시한 구조상 구멍 마스크를 명시적으로 모델에 알려주긴 하지만 그게 곧 정확한 복원을 보장하진 않으므로, Yaw 각도별 ablation이 있었다면 설계의 한계를 더 명확히 볼 수 있었을 것 같다.

</div>
</details>

<details class="tc-faq">
<summary>Stop-gradient로 워핑 단계를 학습 그래프에서 분리한 선택이, 장기적으로 봤을 때 기하 백본 자체가 워핑 오차를 보정하는 방향으로 학습될 기회를 막는 것은 아닐까.</summary>
<div class="tc-faq__body" markdown="1">

안정성을 위한 트레이드오프로 보이는데, 학습 후반부에만 그래디언트를 서서히 열어주는 커리큘럼 방식이었다면 더 나은 균형점을 찾았을 수도 있다.

</div>
</details>

<details class="tc-faq">
<summary>taskcraft가 상정하는 latent world model이 행동 전이를 매개하는 구조와 이 논문의 View Warping, 미래 기하 예측 루프는 형태가 비슷한데, taskcraft에서도 이렇게 중간 표현을 "명시적인 물리량(깊이 같은)"으로 제한하는 것이 임베딩 간 이식성에 도움이 될까.</summary>
<div class="tc-faq__body" markdown="1">

이 논문처럼 중간 표현을 깊이나 포즈 같은 embodiment에 비교적 중립적인 물리량으로 제한하면, 다른 로봇 형태로 옮길 때 적어도 그 표현 자체는 재사용할 여지가 생길 것 같다.

</div>
</details>

<div class="post-references">
<p class="section-label">참고문헌</p>
<div class="tc-refs">
<div class="tc-ref"><span class="tc-ref__group">원문</span><span class="tc-ref__item"><a href="https://arxiv.org/abs/2612.17206v1" target="_blank" rel="noopener">Warp Your View, Rethink Your Action: Geometry-Predictive VLA for Fine-Grained UAV Navigation</a> · arxiv</span></div>
</div>
</div>
