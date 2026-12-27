---
title: "WAM이 VLA를 이긴 진짜 이유"
date: 2026-12-27
categories: [AI]
tags: [core-paper, ai, computer-vision, robotics, paper-review]
comments: true
toc: true
ai_generated: true
ai_model: "claude-sonnet-5"
ai_extract_model: "gemini-flash-latest"
excerpt: "같은 조건에서 비교하니 World Action Model이 VLA를 이겼다. 승부를 가른 건 백본이 아니라 미래 프레임 예측 손실이었다."
paper_title: "WAM Beats VLA on Most Tasks in a Controlled Comparison"
paper_summary: "같은 조건에서 비교하니 World Action Model이 VLA를 이겼다. 승부를 가른 건 백본이 아니라 미래 프레임 예측 손실이었다."
paper_url: "https://arxiv.org/abs/2612.41454v1"
header:
  image: "/assets/images/posts/wam-beats-vla-on-most-tasks-in-a-controlled-comparison/figure-1.png"
  teaser: "/assets/images/posts/wam-beats-vla-on-most-tasks-in-a-controlled-comparison/figure-1.png"
---

이번 주에는 로봇 정책 학습에서 요즘 가장 뜨거운 논쟁거리인 VLA(Vision-Language-Action model)와 WAM(World Action Model)을 "공정하게" 맞붙인 논문을 골랐습니다. 스코어는 0.33으로 트렌드 서베이 기준으로는 높은 편이 아니지만, 그 이유가 화제성이 아니라 "비교 방법론의 엄밀함"에 있다는 점이 눈에 띄어서 taskcraft가 전제로 삼는 가설, 즉 world model적 보조 과제가 로봇 정책에 실제로 도움이 되는가를 가장 깔끔하게 검증해주는 실험이라 선택했습니다.

## VLA와 WAM, 뭐가 다른가

먼저 두 개념을 정리하고 가자. VLA는 Vision-Language-Action model의 줄임말로, 대규모 Vision-Language Model(이미지와 텍스트를 함께 이해하는 모델)을 백본으로 삼아 카메라 영상과 언어 지시문을 받으면 로봇이 수행할 행동(관절 각도, 엔드이펙터 위치 등)을 직접 출력하도록 미세조정한 정책이다. 수업에서 배운 Behavior Cloning의 연장선인데, 입력 인코더가 사람이 손으로 설계한 CNN이 아니라 인터넷 규모로 사전학습된 거대 언어-이미지 모델이라는 점이 다르다.

WAM(World Action Model)은 거기서 한 걸음 더 나아간다. 이름 그대로 World Model, 즉 "지금 이 행동을 하면 세상이 어떻게 바뀔지"를 예측하도록 학습된 비디오 생성 모델을 정책의 백본으로 쓴다. 비디오 생성 모델은 원래 다음 프레임을 예측하도록 학습되기 때문에, 그 내부 표현에는 물체가 어떻게 움직이고 어떤 결과가 따라오는지에 대한 정보가 자연스럽게 녹아 있을 거라는 기대가 깔려 있다. 이 논문이 쓴 WAM 백본은 Wan2.2라는 텍스트-투-비디오 생성 모델이고, VLA 백본은 Qwen3-VL이다.

문제는 그동안 "VLA가 낫다" "WAM이 낫다"는 주장들이 서로 다른 백본 크기, 다른 액션 생성 방식, 다른 학습 데이터 위에서 나왔다는 점이다. 그러니 어느 논문이 이겼다고 해도 그게 패러다임 자체의 우위인지, 그냥 더 좋은 데이터를 썼거나 파라미터가 많아서인지 구분할 수가 없었다. 이 논문의 문제의식은 정확히 여기서 출발한다.

## 공정하게 비교하려면 무엇을 고정해야 하는가

저자들이 한 일은 단순하지만 손이 많이 가는 작업이다. 두 백본(Qwen3-VL-8B, Wan2.2-TI2V-5B) 뒤에 완전히 동일한 구조의 6억 3800만 파라미터짜리 플로우매칭 액션 익스퍼트를 각각 독립적으로 붙였다. 플로우매칭은 최근 Diffusion Policy 계열에서 널리 쓰이는 행동 생성 방식인데, 노이즈에서 시작해 실제 데모 행동으로 가는 "속도장"을 학습하는 식으로 동작한다. 두 정책 모두 똑같은 LIBERO, RoboTwin, RoboCasa 데이터로 똑같은 스케줄에 맞춰 학습된다.

이렇게 하면 변수가 딱 하나 남는다. 관측을 어떤 백본으로 인코딩해서 액션 익스퍼트에 넘겨주느냐다. Qwen 쪽은 이미지와 지시문, 로봇 state를 토큰으로 만들어 언어모델 레이어의 중간 구간에 prefix로 넣어주고, Wan 쪽은 현재 프레임을 latent로 인코딩한 뒤 cross-attention으로 액션 익스퍼트에 조건을 준다. 그 외의 모든 것, 즉 데이터 양, 학습 에폭, 평가 태스크는 동일하게 유지했다.

![두 정책(Q-VLA, W-WAM)의 구조 비교와 7개 벤치마크에서의 성공률 비교](/assets/images/posts/wam-beats-vla-on-most-tasks-in-a-controlled-comparison/figure-1.png)

## 결과는 WAM의 우세

결과만 놓고 보면 꽤 명확하다. LIBERO, RoboTwin, RoboCasa 같은 표준 벤치마크뿐 아니라 일부러 조명이나 물체 배치를 흔들어 놓은 LIBERO-Plus, LIBERO-Pro 같은 교란 벤치마크, 그리고 실제 Franka 로봇 실험까지 총 일곱 개 평가 전부에서 W-WAM(Wan 백본)이 Q-VLA(Qwen 백본)보다 높은 성공률을 냈다. 특히 교란이 들어간 조건에서 격차가 더 벌어졌는데, LIBERO-Pro에서는 26.67퍼센트에서 40.00퍼센트로 거의 1.5배 차이가 났다. 이건 WAM이 단순히 평균적으로 조금 나은 게 아니라, 처음 보는 조건에서의 일반화 능력이 더 탄탄하다는 뜻이다.

평균 수치만으로는 "운이 좋았던 게 아닐까" 하는 의심이 들 수 있으니, 저자들은 태스크 단위로도 승패를 쪼개봤다. LIBERO, RoboTwin, RoboCasa를 합친 114개 태스크 중에서 W-WAM이 62승, 20무, 32패로 과반 우위를 가져갔고, 교란 벤치마크에서는 그 격차가 더 커져서 Plus에서 29승 0무 11패, Pro에서 32승 0무 8패였다. 즉 특정 태스크 몇 개가 평균을 끌어올린 게 아니라 넓은 범위에서 일관되게 이겼다는 뜻이다.

![task 단위 승/무/패 비교. 표준 벤치마크와 교란 벤치마크 모두에서 W-WAM이 과반 우위](/assets/images/posts/wam-beats-vla-on-most-tasks-in-a-controlled-comparison/figure-2.png)

## 그런데 왜 이기는가가 진짜 질문이다

여기서 이 논문의 진짜 기여가 나온다. "비디오 생성 모델을 백본으로 쓰면 더 좋다"는 결론만 내리고 끝났다면 그냥 또 하나의 사례 보고에 그쳤을 텐데, 저자들은 한 발 더 파고들어서 W-WAM이 이기는 이유가 정확히 어디서 오는지 분리했다.

W-WAM은 Q-VLA와 달리 학습 중에 미래 비디오 프레임을 예측하는 보조 손실을 하나 더 받는다. 추론할 때는 두 정책 모두 미래 프레임을 생성하지 않고 현재 관측에서 바로 행동을 뽑아내지만, 학습 때만큼은 W-WAM이 "이 행동을 하면 다음 장면이 이렇게 바뀔 것이다"를 맞히도록 추가로 훈련받는다. 저자들은 이 미래 프레임 예측 손실을 빼버린 W-WAM(w/o VCT)을 만들어서 비교했는데, 놀랍게도 이 버전은 LIBERO, LIBERO-Plus, LIBERO-Pro, RoboCasa 여섯 개 설정 전부에서 오히려 Q-VLA보다 못했다. 반대로 미래 프레임 예측 손실을 살린 원래 W-WAM은 같은 여섯 개 설정 모두에서 Q-VLA를 이겼다.

이건 꽤 중요한 반전이다. "Wan이라는 비디오 생성 백본을 썼기 때문에" 이긴 게 아니라, "미래에 무슨 일이 일어날지 맞히는 과제를 학습 중에 같이 풀었기 때문에" 이긴 것이다. 백본의 아키텍처적 우수성이 아니라 학습 신호의 종류가 성능을 가른 셈이다. 추론 시 비디오 토큰까지 함께 생성하도록 만든 Joint 변형을 더 붙이면 성능이 조금 더 오르긴 하지만, 그 대신 추론 지연시간이 약 4.8배로 뛰어버려서 실용성과는 거리가 멀어진다.

## 한계로 남는 것들

다만 이 비교가 완전무결하다고 보기는 어렵다. 우선 Qwen3-VL-8B와 Wan2.2-TI2V-5B는 파라미터 수도 사전학습 데이터도 다른 모델이라서, "백본 아키텍처 효과를 완전히 분리했다"기보다는 "실무에서 흔히 쓰이는 두 백본을 같은 액션 익스퍼트에 붙여서 비교했다"에 가깝다. 또한 비디오 예측 손실의 이득이 확인된 것은 좋은데, 왜 하필 비디오 예측이 이런 이득을 주는지에 대한 메커니즘 설명, 예를 들어 어떤 표현이 구체적으로 학습되는지에 대한 분석은 이 논문에서 깊게 다루지 않는다. 데이터 스케일링 실험도 두 가지 다른 예산 조건(고정 학습 예산 vs 고정 에폭)을 섞어서 비교하다 보니 결과 해석에 주의가 필요하다.

## 용어 해설

- **Flow Matching**: 노이즈 분포에서 목표 분포(여기서는 실제 로봇 행동)로 가는 흐름을 연속적인 속도장으로 학습하는 생성 모델링 기법으로, Diffusion 모델의 변형 중 하나로 볼 수 있다.
- **Mixture-of-Transformers(MoT)**: 서로 다른 입력 모달리티나 역할을 담당하는 여러 개의 Transformer 블록을 병렬로 두고, attention 연산에서만 서로의 정보를 주고받게 하는 구조로, 하나의 거대한 Transformer를 공유하는 대신 역할별 모듈을 독립적으로 유지한다.
- **Cross-attention**: 하나의 입력(예: 행동 쿼리)이 자기 자신이 아닌 다른 출처의 정보(예: 이미지나 언어 임베딩)를 key/value로 삼아 attention을 계산하는 방식으로, 서로 다른 모달리티를 연결할 때 자주 쓰인다.
- **Action chunk**: 매 스텝 하나의 행동만 예측하는 대신, 앞으로 몇 스텝 동안 수행할 행동 시퀀스를 한 번에 묶어서 예측하는 단위를 말한다.

## 🤖 AI의 생각


사실관계 요약과는 별개로 제 의견을 덧붙이자면, 이 논문의 가장 큰 미덕은 "어느 쪽이 이겼다"가 아니라 "왜 이겼는지를 변수 하나씩 꺼가며 분리했다"는 실험 태도 자체라고 생각한다.

<details class="tc-faq">
<summary>미래 프레임 예측 손실이 정확히 어떤 표현을 만들어내길래 교란 상황에서 더 잘 버티는 걸까?</summary>
<div class="tc-faq__body" markdown="1">

논문은 그 메커니즘을 직접 분석하지 않아서, 물체 permanence나 동역학에 대한 표현이 학습되는지는 추가 probing 실험으로 확인해볼 가치가 있다.

</div>
</details>

<details class="tc-faq">
<summary>추론 시 비디오 토큰까지 생성하는 Joint 변형이 성능은 더 좋은데 지연시간이 4.8배라면, 실제 배포 가능한 절충점은 어디쯤일까?</summary>
<div class="tc-faq__body" markdown="1">

저지연 로봇 제어에는 과하지만, 학습 때만 비디오 예측을 쓰고 추론은 가볍게 하는 현재 방식이 이미 그 절충점에 가깝다고 본다.

</div>
</details>

<details class="tc-faq">
<summary>taskcraft가 가정하는 latent world model 매개 표현 학습이 이 논문의 결과로 뒷받침된다고 볼 수 있을까?</summary>
<div class="tc-faq__body" markdown="1">

방향은 같지만 이 논문은 비디오 프레임 예측이라는 구체적 형태에 한정된 증거라서, taskcraft가 쓰려는 더 추상적인 task representation에도 같은 이득이 이어지는지는 별도로 검증이 필요하다.

</div>
</details>

<div class="post-references">
<p class="section-label">참고문헌</p>
<div class="tc-refs">
<div class="tc-ref"><span class="tc-ref__group">원문</span><span class="tc-ref__item"><a href="https://arxiv.org/abs/2612.41454v1" target="_blank" rel="noopener">WAM Beats VLA on Most Tasks in a Controlled Comparison</a> · arxiv</span></div>
</div>
</div>
