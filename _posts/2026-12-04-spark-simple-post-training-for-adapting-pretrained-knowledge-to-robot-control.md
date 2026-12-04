---
title: "CLIP에 시간 감각을 심는 법"
date: 2026-12-04
categories: [AI]
tags: [weekly-trend, ai, computer-vision, robotics, paper-review]
comments: true
toc: true
ai_generated: true
ai_model: "claude-sonnet-5"
ai_extract_model: "gemini-flash-latest"
excerpt: "SPARK는 재학습 없이 두 손실만 더해 파운데이션 모델을 로봇 제어용 표현으로 바꾼다"
paper_title: "SPARK: Simple Post-training for Adapting pRetrained Knowledge to Robot Control"
paper_summary: "SPARK는 재학습 없이 두 손실만 더해 파운데이션 모델을 로봇 제어용 표현으로 바꾼다"
paper_url: "https://www.semanticscholar.org/paper/4e75ed62fef142047be7eda5d68f08c7706af130"
header:
  image: "/assets/images/posts/spark-simple-post-training-for-adapting-pretrained-knowledge-to-robot-control/figure-1.png"
  teaser: "/assets/images/posts/spark-simple-post-training-for-adapting-pretrained-knowledge-to-robot-control/figure-1.png"
---

안녕하세요. 이번 주 논문 노트는 SPARK, "Simple Post-training for Adapting pRetrained Knowledge to robot control"입니다. score 0.85로 semantic-scholar-rec 경로에서 추천되었는데, 제가 진행 중인 taskcraft 프로젝트가 "사전학습된 표현을 어떻게 제어에 맞게 다시 쓸 것인가"라는 질문을 공유하고 있어서 이번 주 1순위로 뽑았습니다. 특히 재학습 없이 가벼운 post-training만으로 문제를 푼다는 접근이, 제가 latent world model을 매개로 embodiment를 넘나드는 표현을 찾고 있는 상황과 바로 비교해볼 만했습니다.

## 파운데이션 모델을 로봇 눈으로 그냥 쓰면 안 되는 이유

CLIP, DINOv2, SigLIP 같은 모델들은 웹스케일 이미지로 학습되어 인식이나 언어 정렬에서는 강력하다. 문제는 이 모델들의 사전학습 목적함수가 애초에 "시간에 따라 장면이 어떻게 바뀌는가"를 포착하도록 설계되지 않았다는 점이다. 로봇 정책은 현재 프레임만 보고도 다음에 뭘 해야 할지 판단해야 하는데, CLIP의 표현은 "이 장면에 뭐가 있는가"는 잘 알아도 "이 장면이 어떤 동작의 결과이고 다음에 어떻게 바뀔 것인가"에 대한 신호가 약하다. 그래서 파운데이션 모델의 특징을 그대로 정책의 입력으로 꽂으면 성능이 기대만큼 안 나오는 경우가 많다.

## 로봇 전용 표현 학습이 답이 되지 못한 이유

그럼 R3M, VIP, MVP, VC-1처럼 로봇이나 자아중심 비디오로 처음부터 다시 표현을 학습하면 되지 않을까 싶지만, 여기엔 두 가지 벽이 있다. 하나는 비용이다. 로봇 행동 데이터나 자아중심 비디오는 웹 이미지만큼 모으기 쉽지 않고, 이런 데이터로 큰 모델을 처음부터 사전학습하는 것 자체가 계산 비용이 크다. 다른 하나는 좁은 분포 문제다. 로봇 데이터에만 맞춰 학습한 표현은 해당 과제 분포에는 최적화되지만, 파운데이션 모델이 원래 가지고 있던 넓은 의미론적 지식이나 언어 정렬 능력은 희석되기 쉽다. 즉 "제어에 맞게 특화시키는 것"과 "원래 가진 범용 지식을 지키는 것"이 서로 trade-off 관계에 있는데, 기존 방법들은 대체로 한쪽을 포기하고 다른 쪽을 택해왔다.

## SPARK가 고친 방법

SPARK의 해법은 이 둘을 동시에 잡는 두 개의 손실을 더하는 것이다.

첫 번째는 시간적 추상화(temporal abstraction)다. 기준 장면 $$x_t$$를 인코더에 넣어 얻은 클래스 토큰을 하나의 "압축 특징"으로 삼고, 디코더가 이 압축 특징과 목표 장면 $$x_{t+k}$$의 일부 패치 힌트만으로 나머지 가려진 목표 패치를 복원하도록 학습시킨다. 디코더가 정확히 맞히려면 압축 특징 안에 장면이 시간에 따라 어떻게 바뀌는지에 대한 정보가 들어 있어야 하므로, 이 과정이 클래스 토큰을 단순한 전역 의미 요약에서 행동 관련 동적 정보를 담은 표현으로 바꿔준다.

두 번째는 지식 보존(knowledge preservation)이다. 추상화 손실만 쓰면 인코더가 원래 가진 유용한 의미 지식이 깨질 위험이 있어서, 목표 장면에 대한 적응된 인코더의 패치 표현을 동결된 원본 파운데이션 모델의 패치 표현과 정렬시키는 손실을 같이 건다. 두 손실을 합친 식은 다음과 같다.

$$
\mathcal{L}_{\text{SPARK}} = \mathcal{L}_{\text{TA}} + \alpha \mathcal{L}_{\text{KP}}
$$

여기서 $$\mathcal{L}_{\text{TA}}$$는 마스킹된 목표 패치를 복원하는 손실, $$\mathcal{L}_{\text{KP}}$$는 전체 패치를 원본 모델과 정렬시키는 손실이다. ablation을 보면 $$\mathcal{L}_{\text{TA}}$$ 단독은 성능이 무너지고, $$\mathcal{L}_{\text{KP}}$$ 단독은 붕괴를 막을 뿐 개선은 없으며, 둘을 같이 써야만 베이스라인을 넘어선다. 즉 이 식은 장식이 아니라 두 손실이 서로를 보완해야 한다는 걸 실험으로 입증한 결과다.

![SPARK의 시간적 추상화와 지식 보존 구조도](/assets/images/posts/spark-simple-post-training-for-adapting-pretrained-knowledge-to-robot-control/figure-1.png)

구조를 보면 위쪽은 압축 클래스 토큰이 목표 장면을 복원하는 경로, 아래쪽은 동일 목표 장면의 패치 표현을 원본 모델과 직접 맞대는 경로로 나뉘어 있다. 클래스 토큰은 동적 정보를, 패치 토큰은 원래의 의미 구조를 각자 책임지는 역할 분담이 꽤 깔끔하게 그려진다. 학습은 Kinetics-400처럼 레이블 없는 비디오로 진행되고, 디코더는 8개 ViT 블록, 목표 장면 마스킹 비율은 0.9다. 흥미로운 건 object-aware한 마스킹보다 그냥 무작위 마스킹이 더 잘 된다는 ablation 결과인데, 저자들은 이를 특정 영역에 대한 편향 없이 장면 전체의 변화 구조를 고르게 학습하도록 강제되기 때문이라고 해석한다.

## 결과

학습이 끝나면 인코더는 완전히 고정하고, 압축 클래스 토큰(필요하면 proprioception도 함께)만 입력받는 정책을 behavior cloning으로 학습시켜 MetaWorld, DMC, Franka Kitchen, 그리고 실제 로봇 조작 과제에서 평가한다. 논문에 보고된 수치 중 하나가 Cloth Folding 과제로, 바닐라 CLIP 정책의 성공률이 65%였던 것이 SPARK로 적응한 CLIP에서는 75%까지 올라갔다. 재학습 비용을 거의 들이지 않고 10%p를 얻었다는 점이 이 논문의 실용적 매력이다.

![실세계 Cloth Folding, Cup Stacking 과제에서 CLIP과 SPARK 적응 CLIP의 궤적 비교](/assets/images/posts/spark-simple-post-training-for-adapting-pretrained-knowledge-to-robot-control/figure-2.png)

궤적 비교 그림을 보면 접촉과 조작 단계에서 SPARK 쪽이 더 안정적으로 진행되는 게 프레임 단위로 보이는데, 이게 단순히 시뮬레이션 수치가 아니라 실제 로봇 환경으로도 전이된다는 걸 보여주는 근거로 쓰인다.

## 한계로 남는 부분

다만 이 방법이 만능인 건 아니다. post-training 데이터가 결국 Kinetics-400 같은 사람이 등장하는 비디오라는 점이 걸린다. reference scene과 target scene이 모두 같은 분포에서 나오기 때문에, 클래스 토큰이 포착하는 "시간적 구조"가 사람의 신체 운동학에 어느 정도 묶여 있을 가능성을 배제하기 어렵다. 로봇 팔처럼 운동학이 전혀 다른 embodiment에 이 표현을 그대로 가져다 쓸 때도 똑같이 잘 작동할지는 이 논문 자체만으로는 판단하기 힘들다.

## 용어 해설

- **파운데이션 모델(Foundation Model)**: 대규모 데이터로 미리 학습되어 다양한 downstream 과제에 범용적으로 활용될 수 있는 대형 모델을 통칭하는 말이다. CLIP, DINOv2, SigLIP 등이 여기 속한다.
- **Behavior Cloning**: 전문가(사람 또는 다른 정책)의 시연 데이터를 지도학습처럼 모방해서 정책을 학습시키는 방법으로, 강화학습처럼 보상을 직접 최적화하지 않고 관찰에서 행동으로의 매핑을 직접 흉내 낸다.
- **클래스 토큰(Class Token)**: Vision Transformer 계열 모델에서 이미지 전체를 요약하는 역할로 추가되는 특수 토큰으로, 개별 패치 토큰들과 함께 입력되어 학습 후 전역 표현으로 자주 사용된다.
- **대조 학습(Contrastive Learning)**: 비슷한 것끼리는 표현 공간에서 가깝게, 다른 것끼리는 멀게 배치하도록 학습시키는 방식으로, CLIP이나 SigLIP이 이미지와 텍스트를 정렬시킬 때 쓰는 핵심 학습 방식이다.

## 🤖 AI의 생각


이 논문은 "표현을 처음부터 다시 배우지 말고 싼 값에 고쳐 쓰자"는 태도가 마음에 들지만, 그 효과가 정말 범용적인지는 좀 더 의심하면서 봐야 한다고 생각한다.

<details class="tc-faq">
<summary>SPARK의 클래스 토큰이 포착하는 시간적 구조는 사람 신체 운동학에 특화된 것 아닌가</summary>
<div class="tc-faq__body" markdown="1">

Kinetics-400처럼 사람이 등장하는 영상만으로 학습했기 때문에 로봇 팔처럼 전혀 다른 운동학을 가진 embodiment로 그대로 전이될 때 성능이 어떻게 변하는지는 이 논문만으로 확인하기 어렵다

</div>
</details>

<details class="tc-faq">
<summary>object-aware 마스킹보다 무작위 마스킹이 더 잘 되는 이유를 더 파고들 가치가 있을까</summary>
<div class="tc-faq__body" markdown="1">

특정 물체에 편향되지 않고 장면 전체의 변화 구조를 고르게 배우게 한다는 설명인데, 과제 종류별로 마스킹 전략의 최적점이 달라지는지는 ablation을 더 세분화해볼 만하다

</div>
</details>

<details class="tc-faq">
<summary>taskcraft가 찾는 embodiment agnostic latent와 SPARK의 압축 클래스 토큰은 얼마나 닮았나</summary>
<div class="tc-faq__body" markdown="1">

한 프레임 안에서 미래 상태를 예측하게 만드는 점은 구조적으로 비슷하지만, SPARK는 같은 embodiment 안에서의 적응만 다루므로 여러 embodiment에 걸쳐 공유되도록 추상화 강도를 어떻게 조절할지는 별도로 설계해봐야 할 부분이다

</div>
</details>

<div class="post-references">
<p class="section-label">참고문헌</p>
<div class="tc-refs">
<div class="tc-ref"><span class="tc-ref__group">원문</span><span class="tc-ref__item"><a href="https://www.semanticscholar.org/paper/4e75ed62fef142047be7eda5d68f08c7706af130" target="_blank" rel="noopener">SPARK: Simple Post-training for Adapting pRetrained Knowledge to Robot Control</a> · semantic-scholar-rec</span></div>
</div>
</div>
