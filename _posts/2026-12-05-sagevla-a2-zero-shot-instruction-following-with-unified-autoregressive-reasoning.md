---
title: "이 논문이 이번 주에 왜 골라졌는가"
date: 2026-12-05
categories: [AI]
tags: [weekly-trend, ai, computer-vision, robotics, paper-review]
comments: true
toc: true
ai_generated: true
ai_model: "claude-sonnet-5"
ai_extract_model: "gemini-flash-latest"
excerpt: "How training data are organized shapes what a model learns. We introduce SageVLA-A2, an embodied foundation model centered on unified any-to-any autor"
paper_title: "SageVLA-A2: Zero-Shot Instruction Following with Unified Autoregressive Reasoning"
paper_summary: "How training data are organized shapes what a model learns. We introduce SageVLA-A2, an embodied foundation model centered on unified any-to-any autor"
paper_url: "https://huggingface.co/papers/2612.06090"
header:
  image: "/assets/images/posts/sagevla-a2-zero-shot-instruction-following-with-unified-autoregressive-reasoning/figure-1.png"
  teaser: "/assets/images/posts/sagevla-a2-zero-shot-instruction-following-with-unified-autoregressive-reasoning/figure-1.png"
---

## 이 논문이 이번 주에 왜 골라졌는가

안녕하세요. 이번 주는 로봇 학습 쪽에서 계속 눈여겨보던 질문, "VLA가 왜 새로운 명령어 앞에서 번번이 무너지는가"에 정면으로 답하려는 논문을 골랐습니다. 점수는 0.62로 아주 높은 축은 아니지만, taskcraft가 지금 씨름하고 있는 embodiment-agnostic task representation 문제와 겹치는 지점이 많아서 이번 주 노트로 선택했습니다. VLM 하나에 시각 이력, 텍스트 추론, 행동, 미래 예측까지 전부 밀어 넣겠다는 발상 자체가 과감하기도 하고, 그 과감함이 실제로 제로샷 지시어 수행이라는 구체적 성과로 이어졌는지 뜯어볼 가치가 있었습니다.

## 문제 제기: VLA는 왜 새 명령어 앞에서 약한가

기존 VLA나 World-Action Model들은 대규모로 사전학습을 해놓고도, 정작 배포할 로봇과 작업에 맞춰 다시 대량의 지도 미세조정(SFT)을 거쳐야 쓸 만해진다. 이게 왜 문제냐면, 결국 이 모델들이 로봇 학습을 "최근 몇 장의 관측과 명령어로 바로 다음 몇 스텝의 액션만 맞히면 된다"는 단기 모방 문제로 축소해버리기 때문이다. 작업이 지금 어디까지 진행됐는지, 과거에 어떤 장면을 거쳐왔는지, 이 행동을 하면 물리적으로 어떤 결과가 따라오는지 같은 시간적 문맥 정보는 전부 버려진다. 거기다 시각 예측, 언어 추론, 저수준 제어를 각각 다른 모델이나 다른 트랜스포머 전문가로 쪼개 놓으니, 서로 지식을 공유할 통로도 없다. 결과적으로 한 번도 본 적 없는 지시어나 여러 서브태스크를 조합해야 하는 작업 앞에서 쉽게 무너진다.

## 왜 단순히 합치기만 해서는 안 됐는가

이걸 풀기 위한 직관적인 해법은 "그럼 다 같이 학습시키자"다. 그런데 시각, 언어, 행동을 그냥 한 시퀀스에 욱여넣으면 두 가지 문제가 바로 터진다. 하나는 모달리티마다 생성 순서와 의존관계가 다르다는 점이다. 목표 지향적으로 계획할 때는 "먼저 그림을 그려보고 그다음 행동을 정하는" 쪽이 자연스럽고, 물리 법칙을 배우는 데는 "먼저 행동을 정하고 그 결과를 예측하는" 쪽이 자연스럽다. 이 둘을 한 방향으로만 고정하면 둘 중 하나의 능력은 포기해야 한다. 다른 하나는 이기종 데이터 문제다. 시뮬레이션, 실제 로봇, UMI 데이터마다 End-Effector 제어 축과 회전 표현이 다 다르게 정의되어 있어서, 그냥 섞어 학습시키면 모델이 좌표계 차이를 행동 패턴의 일부로 오인해버린다.

## 고친 방법: 하나의 시퀀스, 두 방향의 동역학

SageVLA-A2는 Qwen3.5-4B 백본 위에서 최대 32프레임의 시각 이력, 현재 다중 시점 관측, 구조화된 텍스트 추론, 미래 시각 상태, 이산 행동 토큰을 전부 하나의 공유 어휘로 Next-Token Prediction 학습한다. 핵심은 액션을 뱉기 직전에 모델이 세 가지 텍스트를 명시적으로 생성하게 만든 것이다. 직전 단계가 어디까지 끝났는지 적는 메모리, 지금 장면이 어떤 상태인지 서술하는 장면 캡션, 지금 당장 해야 할 세부 목표. 이 세 조각($$M_t, C_t, S_t$$)이 뒤이어 나올 시각 예측과 행동 생성의 조건이 된다.

그리고 미래 관측과 행동의 생성 순서를 두 가지로 교차 학습한다. 시각적 서브골을 먼저 상상하고 거기 맞춰 행동을 고르는 IDM 방향과, 행동을 먼저 정하고 그 결과로 어떤 장면이 펼쳐질지 예측하는 FDM 방향이다. 전자는 목표 지향적 계획 능력을, 후자는 물리적 인과관계에 대한 감각을 길러주는 식으로 역할을 나눈 셈이다. 다만 실제 로봇에 올릴 때는 매 스텝 이미지 토큰까지 생성하면 느려지니, 배포 단계에서는 이 미래 이미지 생성을 생략하고 행동만 바로 뽑는 빠른 경로를 기본값으로 쓴다.

행동 쪽도 이중 구조다. 이산 FAST 토큰으로 VLM 내부에서 추론과 계획에 쓰고, 실제 모터에 보낼 연속 제어값은 825M 크기의 경량 Flow-Matching 디코더가 따로 만든다. 이 디코더는 VLM의 Full-Attention 레이어에서 나온 Key/Value를 그대로 읽어와 조건으로 삼기 때문에, 무겁고 느린 추론 과정 전체를 반복할 필요 없이 128.6ms 수준의 지연시간으로 32차원 연속 액션을 뽑아낼 수 있다. 서로 다른 로봇의 좌표계 문제는 상대 위치 이동량과 6D 회전 표현, 그리퍼 절대 개폐도로 정규화해서 흡수했다.

![SageVLA-A2 전체 아키텍처, 시각 이력과 텍스트 추론이 Flow-Matching 액션 디코더와 결합되는 구조](/assets/images/posts/sagevla-a2-zero-shot-instruction-following-with-unified-autoregressive-reasoning/figure-1.png)

## 결과: 추론이 빠지면 뭐가 무너지는가

흥미로운 건 저자들이 "텍스트 추론이 정말 필요한가"를 직접 대조 실험으로 보여준다는 점이다. 한 번도 보지 못한 부엌 환경에서 "깨끗한 식기를 보관할 문을 열어라" 같은 간접적인 지시어를 줬을 때, 텍스트 추론을 거친 모델은 지금 로봇 팔이 수납장 문 앞에 있다는 장면 캡션과 "수납장 문을 열기"라는 서브태스크를 스스로 생성한 뒤 그에 맞는 미래 프레임을 정확히 상상해낸다. 반면 텍스트 추론을 생략하고 곧장 미래 이미지를 예측하게 한 버전은 지시어의 의도를 접지하지 못해서 팔이 허공으로 빠지거나 엉뚱한 동작을 예측해버린다.

![텍스트 추론 유무에 따른 미래 예측 비교, 추론을 거치지 않으면 지시어 의도를 접지하지 못해 행동이 어긋나는 모습](/assets/images/posts/sagevla-a2-zero-shot-instruction-following-with-unified-autoregressive-reasoning/figure-2.png)

이 결과는 텍스트 추론이 그냥 설명 가능성을 위한 부가 기능이 아니라, 모호한 지시어를 구체적인 행동 계획으로 변환하는 필수 유도 기제라는 걸 보여준다. 다만 이게 완전한 해결책이라고 보기는 어렵다. 이 테스트는 어디까지나 "지시어가 모호하되 동작 자체는 익숙한 범주"에 속하는 경우를 다룬 것이고, 논문이 보고하는 성능 향상의 상당 부분이 18,000시간 규모의 데이터와 9개 소스를 통합한 규모의 힘에서 오는지, 구조적 설계의 힘에서 오는지는 완전히 분리해 보여주지 않는다. 또 배포 시 미래 이미지 생성을 생략하는 빠른 추론 모드를 기본으로 쓴다는 건, 학습 때 공들여 만든 FDM/IDM의 시각적 상상 능력을 추론 시점에는 결국 쓰지 않는다는 뜻이기도 해서, 실시간성과 추론 품질 사이의 타협이 여전히 남아 있다.

## 용어 해설

- **Vision-Language-Action (VLA)**: 이미지나 영상 같은 시각 입력과 언어 지시를 함께 받아 로봇의 행동을 직접 출력하도록 학습된 모델을 통칭하는 용어다.
- **자기회귀(Autoregressive) 모델링**: 이전에 생성된 토큰들을 조건으로 다음 토큰을 순차적으로 예측하는 방식으로, GPT 계열 언어모델의 기본 생성 방식이다.
- **Flow Matching**: 노이즈 분포에서 목표 데이터 분포로 가는 연속적인 변환 경로를 직접 학습해 샘플을 생성하는 생성모델 기법으로, Diffusion 모델의 대안으로 최근 많이 쓰인다.
- **Inverse/Forward Dynamics Model (IDM/FDM)**: 로봇 공학에서 FDM은 현재 상태와 행동이 주어졌을 때 다음 상태를 예측하는 모델, IDM은 현재 상태와 목표 상태가 주어졌을 때 그 사이를 잇는 행동을 역으로 추론하는 모델을 가리킨다.

## 🤖 AI의 생각


개인적으로는 이 논문이 "텍스트 추론을 끼워 넣으면 성능이 좋아진다"는 흔한 주장을 그림 하나로 꽤 설득력 있게 보여준 점이 인상 깊었습니다. 다만 그 설득력이 규모의 효과와 분리되지 않은 채로 제시된 건 아쉬운 지점이라는 생각도 듭니다.

<details class="tc-faq">
<summary>IDM과 FDM을 교차 학습시키는 비율이나 순서를 조정하면 계획 능력과 물리 인과 추론 능력 사이의 trade-off가 어떻게 달라질까?</summary>
<div class="tc-faq__body" markdown="1">

논문은 두 방향을 섞어 쓴다는 것만 보여줄 뿐 비율에 대한 ablation이 충분치 않아, 어느 한쪽에 치우쳤을 때 제로샷 성능이 어떻게 깨지는지는 더 파봐야 알 수 있을 것 같다.

</div>
</details>

<details class="tc-faq">
<summary>배포 시 미래 이미지 생성을 생략하는 빠른 추론 모드가 실제로 제로샷 일반화 성능을 얼마나 깎아먹는지 정량적으로 측정했을까?</summary>
<div class="tc-faq__body" markdown="1">

레이턴시 수치는 보고되지만 느린 모드 대비 성공률 차이는 명시적으로 비교되지 않아, 실시간성과 추론 품질 사이의 실제 손실 폭이 궁금하다.

</div>
</details>

<details class="tc-faq">
<summary>taskcraft가 목표로 하는 embodiment-agnostic 표현과 비교했을 때, 이 논문의 6D 회전 통일은 어느 수준까지 "에이전트 독립적"이라고 부를 수 있을까?</summary>
<div class="tc-faq__body" markdown="1">

좌표계와 회전 표현의 포맷만 통일했을 뿐 자유도나 관절 구조가 다른 로봇 간 행동 공간 자체를 통합한 건 아니라서, taskcraft가 지향하는 표현 수준에는 아직 못 미치는 절충안으로 보인다.

</div>
</details>

<div class="post-references">
<p class="section-label">참고문헌</p>
<div class="tc-refs">
<div class="tc-ref"><span class="tc-ref__group">원문</span><span class="tc-ref__item"><a href="https://huggingface.co/papers/2612.06090" target="_blank" rel="noopener">SageVLA-A2: Zero-Shot Instruction Following with Unified Autoregressive Reasoning</a> · hf-daily</span></div>
</div>
</div>
