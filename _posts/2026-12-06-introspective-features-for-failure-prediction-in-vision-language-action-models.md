---
title: "VLA 정책은 실패를 미리 알고 있을까"
date: 2026-12-06
categories: [AI]
tags: [core-paper, ai, computer-vision, robotics, paper-review]
comments: true
toc: true
ai_generated: true
ai_model: "claude-sonnet-5"
ai_extract_model: "gemini-flash-latest"
excerpt: "VLA 로봇 정책의 내부 신호 관계를 분석해 처음 보는 태스크에서도 실패를 조기에 예측하는 WAIT 프레임워크를 소개합니다."
paper_title: "Introspective Features for Failure Prediction in Vision-Language-Action Models"
paper_summary: "VLA 로봇 정책의 내부 신호 관계를 분석해 처음 보는 태스크에서도 실패를 조기에 예측하는 WAIT 프레임워크를 소개합니다."
paper_url: "https://arxiv.org/abs/2612.06308v1"
header:
  image: "/assets/images/posts/introspective-features-for-failure-prediction-in-vision-language-action-models/figure-1.png"
  teaser: "/assets/images/posts/introspective-features-for-failure-prediction-in-vision-language-action-models/figure-1.png"
---

이번 주에는 arXiv에서 올라온 "Introspective Features for Failure Prediction in Vision-Language-Action Models"를 골랐습니다. 스코어 자체는 0.33으로 화제성이 크게 높은 논문은 아닙니다만, VLA라는 요즘 로봇 학습의 주류 패러다임이 안고 있는 아주 실용적인 문제, 즉 "정책이 실패하기 직전에 그걸 미리 알 수 있는가"를 정면으로 다루고 있어서 학습 목적의 글감으로 적합하다고 판단했습니다. Imitation Learning이나 RL의 고전적 알고리즘은 수업에서 다들 배웠겠지만, 그 위에 Vision-Language-Action 모델이 얹히면서 생긴 새로운 문제의식을 소개하기에 좋은 논문입니다.

## VLA가 뭐고 왜 실패 예측이 문제인가

VLA, Vision-Language-Action 모델은 말 그대로 이미지(카메라 관측)와 언어 지시문을 입력으로 받아 로봇이 실행할 액션을 출력하는 정책이다. 보통은 대규모 Vision-Language Model을 백본으로 가져와서, 거기에 로봇 데모 데이터로 Behavior Cloning 방식의 파인튜닝을 얹어 만든다. 수업에서 배운 Behavior Cloning이 "전문가 궤적을 그대로 모사하도록 지도 학습한다"는 개념이었다면, VLA는 그 지도 학습의 입력단에 이미지와 자연어라는 범용 표현을 끼워 넣어서 하나의 정책이 다양한 물체, 다양한 지시문에 대응하도록 만든 것이라 보면 된다.

문제는 Behavior Cloning의 고질적 한계가 VLA에서도 그대로 살아 있다는 점이다. 학습 분포를 벗어난 상태에 들어가면 작은 오차가 다음 스텝의 입력이 되어 다시 오차를 만들고, 이게 누적되어 결국 정책이 완전히 엉뚱한 행동을 하게 된다. DAgger 같은 알고리즘은 이 문제를 학습 단계에서 전문가 개입으로 보완하려 했지만, 이미 배포되어 돌아가고 있는 로봇 정책 입장에서는 "지금 이 순간 내가 실패로 가고 있는가"를 스스로 판단할 방법이 마땅치 않다. 더 까다로운 건, VLA는 범용성을 내세우는 모델이라서 학습 때 본 적 없는 새로운 태스크에도 투입되는데, 그런 상황에서는 "정상적인 탐색"과 "실패로 가는 전조"를 구분하기가 훨씬 어려워진다는 점이다.

## 기존 접근들이 왜 안 됐는가

이 논문이 정리한 기존 실패 예측 방법들은 크게 세 갈래다. 하나는 관측값이 학습 때 본 분포에서 얼마나 벗어났는지를 보는 OOD(Out-of-Distribution) 탐지 방식인데, 범용 정책이 새로운 환경을 탐색하는 중에는 정상적인 행동도 분포에서 벗어난 것처럼 보여서 오경보가 쏟아진다. 두 번째는 행동 자체의 불확실성을 보는 방식으로, Diffusion Policy처럼 여러 개의 액션 청크를 샘플링할 수 있는 구조에서 그 샘플들이 서로 얼마나 흩어지는지를 측정하는데, 이건 애초에 다중 샘플링이 가능한 정책 구조에서만 쓸 수 있어 범용성이 떨어진다. 세 번째는 정책의 내부 은닉 벡터를 그대로 분류기에 넣는 방식인데, 학습 때 본 태스크에서는 잘 맞지만 처음 보는 태스크(Task-disjoint 환경)에서는 성능이 거의 무작위 수준으로 무너진다.

이 세 방식의 공통점은 결국 원시 신호 하나(관측값, 액션 샘플, 은닉 벡터)를 그대로 보고 판단한다는 것이다. 저자들의 핵심 주장은, 실패의 전조는 신호 하나가 튀기 전에 신호들 사이의 관계가 먼저 어긋난다는 것이다. 예를 들어 모델이 어디를 쳐다보고 있는지(어텐션)와 실제로 액션 결정에 어떤 입력이 영향을 미쳤는지(그래디언트 기여도)가 서로 불일치하기 시작한다거나, 카메라 이미지와 언어 지시문 사이의 정보 분배 비율이 흔들리는 식이다.

## WAIT: 관계형 특징으로 실패를 포착하기

![WAIT 특징 추출 파이프라인, 관측과 프리픽스 임베딩에서 어텐션과 그래디언트 기여도를 뽑아 네 가지 범주의 관계형 특징으로 변환하는 과정](/assets/images/posts/introspective-features-for-failure-prediction-in-vision-language-action-models/figure-1.png)

저자들이 제안하는 WAIT 프레임워크는 네 가지 가설을 바탕으로 한 관계형 특징을 뽑는다.

첫째는 World Sensitivity, 환경이 물리적으로 크게 바뀐 순간에 모델 내부 표현(어텐션, 은닉 상태, 기여도)도 그에 맞춰 반응하고 있는지를 본다. 둘째는 Attention과 Attribution의 일치도인데, 셀프 어텐션 가중치와 실제 액션 출력에 영향을 준 그래디언트 기반 기여도를 비교해서 "모델이 보고 있다고 주장하는 곳"과 "실제로 결정에 영향을 준 곳"이 일치하는지 확인한다. 셋째는 Internal Coordination으로, 베이스 카메라와 손목 카메라, 언어 지시문, 로봇 상태값 사이에 정보가 어떻게 분배되는지를 레이어별, 헤드별로 추적한다. 넷째는 Temporal Consistency, 이전 스텝에서 계획했던 미래 액션 궤적과 지금 스텝에서 새로 예측한 궤적이 겹치는 구간에서 서로 얼마나 다른지를 재계획 불일치도로 잰다.

이 네 범주에서 뽑힌 특징 벡터는 32개 hidden unit짜리 작은 GRU에 시계열로 들어가서, 매 제어 스텝마다 누적 실패 확률을 뱉는다. 흥미로운 지점은, 이 GRU를 학습시킬 때 "몇 번째 스텝에서 실패가 시작됐는지" 같은 비싼 레이블은 전혀 필요 없고, 에피소드가 최종적으로 성공했는지 실패했는지라는 단 하나의 레이블만으로 클래스 가중치를 준 교차 엔트로피 손실로 학습한다는 점이다. 스텝별 실패 시점을 일일이 라벨링하는 비용을 생각하면 이건 실용적으로 꽤 중요한 설계 선택이다.

## 결과: 처음 보는 태스크에서 벌어지는 일

![학습 태스크가 섞인 분할(위)과 처음 보는 태스크로만 구성된 분할(아래)에서 세 가지 VLA 정책에 대한 스텝별 AUROC 곡선 비교](/assets/images/posts/introspective-features-for-failure-prediction-in-vision-language-action-models/figure-2.png)

세 가지 VLA 정책(π₀.₅, π₀-FAST, OpenVLA-OFT) 모두에서 같은 패턴이 반복된다. 학습 태스크가 테스트 분할에 섞여 있는 환경에서는 기존 베이스라인(SAFE, FAIL-Detect 등)도 꽤 괜찮은 AUROC를 낸다. 그런데 학습 때 전혀 등장하지 않은 태스크로만 구성한 Task-disjoint 환경으로 넘어가면, 그 베이스라인들의 AUROC가 거의 0.5 근처, 즉 동전 던지기 수준으로 추락한다. 반면 WAIT 특징으로 학습한 예측기는 이 환경에서도 0.8 안팎의 AUROC를 유지한다. 저자들은 추가로 전진 선택법을 통해 특징 수를 6개까지 줄여도 전체 특징을 다 쓸 때와 비슷한 성능이 나온다는 것도 보여주는데, 이는 네 범주의 관계형 특징들이 서로 다른 정보를 상호보완적으로 담고 있다는 뜻으로 읽힌다.

## 한계도 짚어볼 부분

이 논문이 공들여 검증한 일반화는 어디까지나 같은 로봇, 같은 센서 구성 안에서 "처음 보는 태스크"로의 일반화다. 로봇 플랫폼 자체가 바뀌는 상황, 즉 다른 embodiment로 옮겨갔을 때도 이 내부 신호 관계가 여전히 유효한지는 이 논문의 범위 밖이다. 또 하나 생각해볼 점은, 그래디언트 기반 기여도를 매 제어 스텝마다 계산한다는 것은 추론 시점에 역전파를 한 번 더 돌린다는 뜻이라서, 실시간 제어 주기가 빠듯한 로봇에서는 이 추가 연산 비용이 실제로 얼마나 부담이 되는지가 논문에 명시적으로 다뤄지지 않는다. 그리고 이 방법은 모델 내부의 어텐션과 그래디언트에 접근해야 하므로, API 뒤에 숨어 있는 폐쇄형 VLA에는 애초에 적용할 수 없는 화이트박스 전제를 깔고 있다.

## 용어 해설

- **GRU (Gated Recurrent Unit)**: 순환 신경망의 한 종류로, 이전 시점의 은닉 상태를 게이트로 조절해 넘겨받으며 시계열 데이터를 처리하는 구조다. LSTM보다 구조가 단순해 파라미터가 적다.
- **AUROC**: ROC 곡선 아래 면적을 뜻하는 분류기 성능 지표로, 0.5면 무작위 추측 수준이고 1.0에 가까울수록 양성과 음성을 잘 구분한다는 의미다.
- **그래디언트 기반 기여도 (Gradient Attribution)**: 모델의 출력값을 입력(또는 중간 표현)에 대해 미분해서, 어떤 입력 요소가 출력 변화에 얼마나 민감하게 기여했는지를 수치로 나타내는 해석 기법이다.
- **Task-disjoint split**: 학습 데이터와 평가 데이터를 구성할 때 두 집합에 동일한 태스크가 전혀 겹치지 않도록 나누는 평가 방식으로, 모델이 본 적 없는 과제에 얼마나 일반화되는지를 엄격하게 측정한다.

## 🤖 AI의 생각


사실 요약과는 별개로 개인적인 소감을 말하자면, "실패를 예측한다"는 과제를 원시 신호가 아니라 신호들 사이의 관계로 재정의한 접근이 꽤 설득력 있게 느껴졌다. 다만 이게 결국 화이트박스 전제 위에서만 작동한다는 점은 실제 배포 시나리오를 생각하면 계속 걸리는 지점이다.

<details class="tc-faq">
<summary>그래디언트 기반 기여도를 매 스텝 계산하는 비용이 실시간 제어 주기를 얼마나 깎아먹는지는 논문에서 정량적으로 다뤄지지 않았는데, 이게 실제 로봇에서 얼마나 치명적일까</summary>
<div class="tc-faq__body" markdown="1">

추론 주기가 수십 Hz인 로봇 제어 환경에서는 역전파 한 번 추가가 체감상 꽤 클 수 있어 실용성 검증이 더 필요해 보인다

</div>
</details>

<details class="tc-faq">
<summary>네 범주의 WAIT 특징 중 어떤 것이 실패 유형별로(충돌, 파지 실패, 경로 이탈 등) 더 결정적인 신호인지 나눠서 분석했다면 어땠을까</summary>
<div class="tc-faq__body" markdown="1">

전진 선택법으로 6개만 골라도 된다는 결과는 나왔지만 그 6개가 실패 유형과 어떻게 대응되는지는 다음 분석거리로 보인다

</div>
</details>

<details class="tc-faq">
<summary>taskcraft가 다루려는 embodiment 간 표현 이식 문제와 이 논문의 Task-disjoint 일반화는 겹치는 지점이 있을까</summary>
<div class="tc-faq__body" markdown="1">

같은 로봇 안에서 새 태스크로 일반화하는 것과 다른 로봇 몸체로 표현이 깨지지 않고 옮겨가는 것은 난이도가 다른 질문이라 이 논문의 결과를 그대로 가져다 쓰긴 어렵지만, "내부 신호의 관계가 분포 변화에 더 강건하다"는 아이디어 자체는 embodiment 축에도 적용해볼 가치가 있어 보인다

</div>
</details>

<div class="post-references">
<p class="section-label">참고문헌</p>
<div class="tc-refs">
<div class="tc-ref"><span class="tc-ref__group">원문</span><span class="tc-ref__item"><a href="https://arxiv.org/abs/2612.06308v1" target="_blank" rel="noopener">Introspective Features for Failure Prediction in Vision-Language-Action Models</a> · arxiv</span></div>
</div>
</div>
