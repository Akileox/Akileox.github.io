---
title: "자율주행 월드모델의 폐루프 실험"
date: 2026-12-22
categories: [AI]
tags: [weekly-trend, ai, computer-vision, robotics, paper-review]
comments: true
toc: true
ai_generated: true
ai_model: "claude-sonnet-5"
ai_extract_model: "gemini-flash-latest"
excerpt: "배경 차량의 행동과 렌더링을 분리하지 않고 묶어버린 폐루프 월드모델 논문을 읽었다."
paper_title: "Making the World React Realistically: A Closed-Loop Interactive World Model for Autonomous Driving"
paper_summary: "배경 차량의 행동과 렌더링을 분리하지 않고 묶어버린 폐루프 월드모델 논문을 읽었다."
paper_url: "https://www.semanticscholar.org/paper/a660bbac77dcab84de6237dff11cacada0c4d561"
header:
  image: "/assets/images/posts/making-the-world-react-realistically-a-closed-loop-interactive-world-model-for-a/figure-1.png"
  teaser: "/assets/images/posts/making-the-world-react-realistically-a-closed-loop-interactive-world-model-for-a/figure-1.png"
---

이번 주 논문은 Semantic Scholar 추천 경로에서 스코어 0.85로 올라온 "Making the World React Realistically: A Closed-Loop Interactive World Model for Autonomous Driving"입니다. 자율주행 시뮬레이션에서 가장 많이 듣는 불만, 즉 "배경 차량들이 너무 뻔하게 움직인다"는 문제를 정면으로 다루면서, 행동 모델링과 영상 렌더링을 따로 풀지 않고 하나의 폐루프로 묶었다는 설계가 눈에 띄어 이번 주 리뷰로 골랐습니다.

자율주행 스택을 한 번도 보지 못한 시나리오에서 검증하려면 월드 모델이 필요하다. 로그에 없는 상황을 만들어내고, 그 안에서 배경 차량(Background Vehicle, BV)들이 그럴듯하게 반응해야 시뮬레이션이 의미가 있다. 그런데 이 논문이 지적하는 지점은 단순하다. 지금까지의 BV 정책은 state 정보만 보고 학습됐지, 실제로 렌더링된 이미지를 보고 판단하는 ego 차량과 맞물려 돌아가는 조건에서는 전혀 검증되지 않았다는 것이다.

## 문제는 분리에서 시작된다

왜 이게 문제인지 따져보면, 자율주행 월드 모델이 다루는 요소는 크게 세 가지다. BV가 어떻게 움직이는가, 그 장면이 얼마나 그럴듯하게 렌더링되는가, 그리고 신호등(방향지시등, 제동등) 같은 의도 신호가 제대로 전달되는가. 기존 연구들은 이 세 가지를 따로 풀었다.

BV 정책은 로그 데이터를 모방학습(Imitation Learning)으로 베껴서 만든다. 문제는 이 정책이 ego의 실제 반응을 보지 않고 학습됐다는 점이다. 실제 도로에서는 ego가 끼어들면 뒤차가 브레이크를 밟고, 마주 오는 차가 양보하면 서로 속도를 조절한다. 하지만 state 기반으로만 학습된 BV는 ego가 렌더링된 이미지를 보고 반응한다는 사실 자체를 모른 채 움직인다. 그 결과 실제 로그에서 관찰되는 TTC(충돌까지 남은 시간), 가속도, 상대속도의 분포와 시뮬레이션 상의 분포가 어긋난다.

렌더링 쪽도 비슷한 함정이 있다. 3D Gaussian Splatting으로 차량을 재구성해두면 원래 카메라가 보던 각도는 깨끗하게 나온다. 그런데 ego가 끼어들거나 추월하면서 전에 안 보이던 측면, 예를 들어 추월한 차의 앞모습을 후방 카메라로 보게 되는 상황이 생긴다. 이 부분은 원래 관측 데이터가 없으니 기존 파이프라인들은 아예 생성 모델이 만든 자산 전체로 교체해버린다. 그러면 원래 잘 맞던 영역까지 망가진다.

신호등 문제는 더 단순하면서도 치명적이다. 재구성 기반 월드 모델은 신호등 외관을 정적인 색으로 구워버리거나(bake), 로그에 찍힌 상태만 그대로 재생한다. BV가 로그와 다른 행동, 가령 원래는 안 밟던 브레이크를 밟는 상황을 시뮬레이션이 만들어내도 제동등은 켜지지 않는다. ego 입장에서는 의도를 읽을 신호가 아예 없는 셈이다.

## 네 가지를 묶어서 고친 방법

저자들이 택한 전략은 이 세 가지를 따로 고치는 대신 하나의 폐루프로 엮는 것이다. 전체 파이프라인은 오프라인 준비와 온라인 상호작용으로 나뉜다.

![Closed-Loop Interactive World Model의 전체 구조, 오프라인 자산 보강·정책 학습과 온라인 폐루프 상호작용 흐름](/assets/images/posts/making-the-world-react-realistically-a-closed-loop-interactive-world-model-for-a/figure-1.png)

오프라인 단계에서는 먼저 각 차량의 3D Gaussian 자산에서 "어느 각도가 실제로 관측에 의해 지지되는지"를 계산한다. 상호작용으로 노출될 가능성이 있는 시점들(probe view)에서 결핍도를 구하고, 결핍이 큰 영역만 선택적으로 손본다. 완전히 안 보이던 구멍은 생성 모델이 만든 donor 자산에서 기여도가 높은 부분만 골라 채우고, 나머지는 색상 보정과 diffusion harmonizer 출력을 픽셀 단위로 섞는다. 핵심은 "전체 교체"가 아니라 "결핍 부분만 수선"하는 쪽으로 선택지를 좁힌 것이다.

BV의 행동 생성은 스타일 인코더로 운전 성향을 몇 개의 클러스터로 나누고, 장면 특징을 받아 Mixture of Experts 방식으로 경로를 만드는 모방학습 단계에서 시작한다. 이 단계까지는 여전히 state 기반이라 한계가 있다는 걸 저자들도 인정한다. 그래서 온라인 단계에서 ego가 실제 렌더링된 이미지(신호등 포함)를 보고 반응하면, 그 반응이 다시 BV 쪽으로 피드백된다. 이 전체를 Markov game으로 모델링하고, IL로 고정된 정책 위에 residual head를 하나 더 붙여, 실제 로그 대비 덜 재현된 상호작용 구간(급격한 TTC, 특정 가속도 패턴 등)을 더 자주 만들어내도록 보상을 설계한다. 이 보상을 그룹 상대적으로 비교해 최적화하는 방식이 MAGRPO다.

신호등은 상태머신이 계획된 경로와 의도로부터 점등 상태를 결정하고, 1-step diffusion 기반 편집기가 이를 영상에 입힌다. 까다로운 부분은 로그에 "원래는 안 밟았는데 밟았다면"에 해당하는 반사실적 상황의 정답 이미지가 없다는 점인데, 상태를 뒤집어 넣고 분류기가 뒤집힌 상태를 맞히도록 감독하는 방식으로 이 문제를 우회한다.

## 결과와 남는 질문

정량적으로는 실제 로그와 시뮬레이션 상의 상호작용 특징 분포(TTC, 가속도, 상대속도) 간의 JS divergence가 85% 줄었다고 보고한다. 정성적으로도 추월당한 차의 보이지 않던 앞모습을 렌더링하는 비교에서, 기존 방법들은 차체가 뭉개지거나 가장자리가 너덜너덜해지는 반면 제안 방법은 관측된 부분을 그대로 유지하면서 결핍 영역만 메운다.

![상호작용으로 새롭게 노출되는 시점에서의 렌더링 비교, 기존 방법의 뭉개짐과 제안 방법의 결핍 영역 선택적 보수](/assets/images/posts/making-the-world-react-realistically-a-closed-loop-interactive-world-model-for-a/figure-2.png)

한계도 분명히 있다. 오프라인 모방학습이 1차 근사치 역할을 하고 온라인 residual RL이 사후 보정을 하는 구조라, 애초에 BC 단계에서 걸러지지 않은 편향은 보상 설계가 겨냥한 특징(TTC, 가속도, 상대속도) 바깥에서는 여전히 남을 가능성이 있다. 신호등 반사실 학습도 분류기 하나에 의존하는데, 이 분류기가 커버하지 못하는 애매한 중간 상태(점등 직전/직후)에서는 얼마나 안정적일지 논문만으로는 확인하기 어렵다.

## 용어 해설

- **3D Gaussian Splatting**: 장면을 수많은 작은 3D 가우시안 분포(위치, 모양, 색, 투명도를 가진)의 집합으로 표현하고, 이를 카메라 시점으로 투영해 실시간에 가까운 속도로 사실적인 이미지를 렌더링하는 기법.
- **Mixture of Experts (MoE)**: 하나의 큰 모델 대신 여러 개의 작은 전문가 네트워크를 두고, 입력에 따라 어떤 전문가(들)를 쓸지 라우팅해 결과를 내는 구조.
- **LoRA (Low-Rank Adaptation)**: 대형 신경망 전체를 다시 학습하는 대신, 저차원 행렬 몇 개만 추가로 학습해 적은 비용으로 모델을 특정 작업에 맞게 미세조정하는 방법.
- **TTC (Time To Collision)**: 현재 속도와 상대 위치를 바탕으로 두 객체가 충돌하기까지 남은 시간을 추정한 값으로, 교통 상황의 위험도를 나타낼 때 널리 쓰인다.

## 🤖 AI의 생각


사실 요약과 별개로 제 감상을 덧붙이면, "행동과 렌더링을 분리하지 말라"는 문제의식 자체는 단순하지만 이걸 실제로 폐루프 학습 파이프라인으로 구현해낸 공학적 밀도가 인상적이었다.

<details class="tc-faq">
<summary>결핍도 기반 자산 보강이 probe view를 어떻게 선정하느냐에 따라 전혀 다른 결과를 낼 수 있을 것 같은데, 상호작용 궤적을 더 다양하게 샘플링하면 보강 품질이 어디까지 좋아질까</summary>
<div class="tc-faq__body" markdown="1">

논문은 360도 균등 뷰와 실제 상호작용으로 노출된 뷰를 섞어 쓰는데, 이 둘의 비율이나 BV 정책이 바뀌어 새로운 노출 패턴이 생겼을 때 자산이 다시 결핍되는 악순환 가능성은 더 파봐야 할 지점이다.

</div>
</details>

<details class="tc-faq">
<summary>이 논문의 "분포 수준 보상으로 과소 대표 구간을 교정"하는 아이디어가 에이전트 태스크 생성에도 적용될 수 있을까</summary>
<div class="tc-faq__body" markdown="1">

특정 난이도나 패턴의 태스크가 과소 생성되는 문제가 있다면, 로그(혹은 목표) 분포와 현재 생성 분포의 괴리를 보상으로 바꾸는 이 논문의 틀을 태스크 커리큘럼 설계에 빌려올 만하다.

</div>
</details>

<details class="tc-faq">
<summary>신호등 반사실 학습처럼 "정답 데이터가 없는 조건"을 분류기 감독으로 우회하는 전략은 다른 도메인에서도 일반화될까</summary>
<div class="tc-faq__body" markdown="1">

상태를 뒤집고 분류기가 그 뒤집힌 상태를 읽어내도록 강제하는 방식은 카운터팩추얼 데이터가 부족한 여러 생성 문제에 두루 적용 가능해 보이지만, 분류기 자체의 신뢰도가 전체 품질의 병목이 될 수 있다는 점은 주의가 필요하다.

</div>
</details>

<div class="post-references">
<p class="section-label">참고문헌</p>
<div class="tc-refs">
<div class="tc-ref"><span class="tc-ref__group">원문</span><span class="tc-ref__item"><a href="https://www.semanticscholar.org/paper/a660bbac77dcab84de6237dff11cacada0c4d561" target="_blank" rel="noopener">Making the World React Realistically: A Closed-Loop Interactive World Model for Autonomous Driving</a> · semantic-scholar-rec</span></div>
</div>
</div>
