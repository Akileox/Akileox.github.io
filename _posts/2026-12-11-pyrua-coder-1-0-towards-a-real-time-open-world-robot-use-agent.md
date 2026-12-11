---
title: "로봇 에이전트, 생각을 줄이고 코드로 말하다"
date: 2026-12-11
categories: [AI]
tags: [weekly-trend, ai, computer-vision, robotics, paper-review]
comments: true
toc: true
ai_generated: true
ai_model: "claude-sonnet-5"
ai_extract_model: "gemini-flash-latest"
excerpt: "긴 CoT 대신 코드 주석으로 추론을 압축해 실시간 제로샷 로봇 제어를 구현한 PyRUA-Coder 1.0을 읽었습니다."
paper_title: "PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent"
paper_summary: "긴 CoT 대신 코드 주석으로 추론을 압축해 실시간 제로샷 로봇 제어를 구현한 PyRUA-Coder 1.0을 읽었습니다."
paper_url: "https://huggingface.co/papers/2612.17172"
header:
  image: "/assets/images/posts/pyrua-coder-1-0-towards-a-real-time-open-world-robot-use-agent/figure-1.png"
  teaser: "/assets/images/posts/pyrua-coder-1-0-towards-a-real-time-open-world-robot-use-agent/figure-1.png"
---

이번 주 HuggingFace Daily Papers에서 스코어 1.00으로 가장 먼저 눈에 들어온 논문입니다. 로봇 에이전트가 실제 하드웨어 위에서 초 단위 지연시간으로 동작하면서도 새로운 환경에 제로샷으로 일반화한다는 주장은 최근 VLA, World Model 계열 논문들이 다들 비슷하게 하던 말이라 식상할 수도 있었는데, 이 논문은 그 문제를 푸는 방식이 달랐습니다. 긴 추론을 없애고 "코드 주석"으로 바꿔버린다는 아이디어가 taskcraft에서 고민하던 embodiment 간 표현 문제와도 겹쳐 보여서 골랐습니다.

## 문제 제기: 생각이 너무 길어서 로봇이 못 움직인다

로봇 에이전트에게 "컵을 집어서 선반에 올려라" 같은 명령을 주면, 최근의 추론형 에이전트들(PEAR가 대표적이다)은 매 턴마다 자연어로 된 긴 Chain-of-Thought를 뽑아낸 다음에야 엔드이펙터(EEF) 좌표 하나를 내놓는다. 문제는 이 CoT가 수천 토큰에 달한다는 점이다. 턴당 10에서 20초가 걸리고, 작업이 조금만 길어져도 에피소드 전체의 토큰 한도를 넘겨서 중간에 실패해버린다. 추론은 똑똑해졌는데 그 대가로 로봇이 실시간으로 반응하지 못하는 역설이 생긴 셈이다.

## 왜 안 됐는지: CoT와 코드가 같은 말을 두 번 한다

기존에도 "Code as Action"처럼 행동을 코드로 표현하는 시도는 있었다. 하지만 거기서도 여전히 코드를 쓰기 전에 긴 CoT로 상황을 설명하는 단계를 떼어내지 못했다. 저자들이 짚은 핵심은, 코드 자체가 이미 공간 좌표 계산, 시간적 순서, 분기와 반복 같은 제어 로직을 담고 있다는 점이다. 즉 코드를 쓸 거면 그 앞에 자연어로 똑같은 내용을 또 설명하는 CoT는 상당 부분 중복이다. 여기에 더해 VLA나 World Action Model 계열은 대규모 원격 조작 데이터셋에 기대는 구조라, 로봇 플랫폼이나 물체가 바뀌면 제로샷 전이가 급격히 무너지는 약점도 있었다.

## 고친 방법: CoT를 지우고 코드 줄에 주석만 남긴다

이 논문의 핵심 제안은 **잔여 문맥 추론(Residual Contextual Reasoning, RCR)**이다. 독립적인 CoT 블록을 아예 없애고, 실행할 코드에 명시적으로 드러나지 않는 맥락만 코드 라인 단위 주석으로 짧게 남긴다. 그 결과 턴당 생성 토큰이 200개 미만으로 압축된다. 여기에 12개의 직관적인 저수준/인식 API와 로봇별 하드웨어 파라미터를 분리한 **Embodiment Card**를 더해, 하나의 프롬프트 구조로 여러 시뮬레이터와 실제 로봇을 동시에 다룰 수 있게 했다.

학습은 2단계로 진행된다. Stage 1에서는 교사 모델의 성공 궤적 2,048개에서 RCR 주석이 달린 파이썬 코드를 27B 학생 모델(Qwen 3.8 기반)에 SFT로 증류한다. 이때 시각 인코더는 합성 렌더링에 과적합되지 않도록 동결해둔다. Stage 2에서는 LIBERO와 RoboDojo 환경에서 GRPO와 Score Centering을 결합해 희소 이진 성공 보상만으로 강화학습을 돌리는데, 흥미로운 점은 작업 종료 시점을 알려주는 오라클 없이 에이전트가 스스로 `finish`를 판단하도록 훈련했다는 점이다. 마지막으로 서빙 단계에서는 코드 특화 다중 토큰 예측(MTP) 드래프트 헤드와 무손실 블록 검증, FP8 양자화를 결합해 단일 RTX 4090 한 장에서 인식 모델까지 같이 돌리면서도 턴당 지연시간을 끌어내렸다.

![PyRUA-Coder 1.0의 토큰 절감, 지연시간 단축, 제로샷 벤치마크 성능, 실제 로봇 작업 성공 사례를 보여주는 요약 그림](/assets/images/posts/pyrua-coder-1-0-towards-a-real-time-open-world-robot-use-agent/figure-1.png)

## 결과: 토큰 18배 줄이고 1초 안에 움직인다

수치로 보면 PEAR 대비 생성 토큰이 18.1배에서 44.9배까지 줄었고, RTX 4090 기준 턴당 지연시간이 약 0.91초로 떨어졌다(PEAR는 12.9초, GPT-6 Astra API는 22.3초). 단순히 빨라지기만 한 게 아니라 학습에 쓰이지 않은 미지의 벤치마크에서도 성능이 유지됐다는 점이 인상적이다. RoboLab-120에서 61.2%, RoboTwin 2.0에서 57.1%의 제로샷 성공률을 기록했고, 실제 듀얼암 Franka 로봇 위에서 스케치, 장난감 분류, 타월 접기 등 7가지 작업군을 제로샷으로 수행했다. 시뮬레이션에서만 학습했는데 실제 로봇에 바로 올라간다는 게 이 논문이 가장 강조하고 싶었던 지점으로 보인다.

![EEF as Action, Code as Action, 그리고 제안하는 RCR 기반 Code as Action의 추론 구조 비교와 SFT에서 RL, 초고속 서빙으로 이어지는 시스템 아키텍처](/assets/images/posts/pyrua-coder-1-0-towards-a-real-time-open-world-robot-use-agent/figure-2.png)

그림을 보면 (a) EEF as Action은 매 스텝 긴 CoT 뒤에 좌표 하나만 내놓고, (b) 기존 Code as Action도 CoT 뒤에 여러 액션을 묶는 수준이었던 반면, (c) 제안 방법은 CoT를 완전히 걷어내고 코드 줄 안에 인라인 주석만 남겨서 여러 액션을 한 번에 가볍게 실행하는 구조적 차이가 뚜렷하다.

다만 한계도 분명하다. RCR은 결국 "코드로 표현 가능한 맥락"에 의존하는 설계라서, 코드로 깔끔하게 떨어지지 않는 모호한 지시나 장기적 전략 수립이 필요한 작업에서는 압축된 주석만으로 충분할지는 의문이 남는다. 또한 희소 이진 보상으로 RL을 돌렸다는 점에서, 더 복잡한 다단계 작업으로 갈수록 보상 신호가 희박해지는 문제는 여전히 해결되지 않은 채로 남아있을 가능성이 크다.

## 용어 해설

- **GRPO (Group Relative Policy Optimization)**: 여러 후보 응답을 그룹으로 묶어 서로 비교한 상대적 우열로 보상을 계산하는 강화학습 알고리즘으로, 별도의 가치 함수(critic) 네트워크 없이도 정책을 학습할 수 있게 해준다.
- **SFT (지도 미세조정, Supervised Fine-Tuning)**: 사전학습된 모델에 정답 입력-출력 쌍을 보여주며 추가로 학습시켜 특정 작업에 맞게 다듬는 과정이다.
- **다중 토큰 예측(MTP, Multi-Token Prediction)**: 다음 토큰 하나만 순차적으로 예측하는 대신 여러 개의 미래 토큰을 한 번에 예측하도록 모델을 학습시켜 생성 속도를 높이는 기법이다.
- **FP8 양자화**: 모델의 가중치나 연산 값을 32비트나 16비트 부동소수점 대신 8비트로 표현해 메모리 사용량과 연산량을 줄이는 경량화 기법이다.

## 🤖 AI의 생각


CoT를 "없앤다"기보다 코드 구조 속으로 흡수시켰다는 발상이 깔끔하다고 느꼈습니다. 다만 이게 범용 추론에도 통할지, 코드로 잘 떨어지는 로봇 조작 도메인이라서 특히 잘 맞았던 것인지는 따로 확인이 필요해 보입니다.

<details class="tc-faq">
<summary>RCR 주석이 코드로 표현하기 어려운 장기 전략(예: 여러 단계 뒤를 내다본 계획 수정)도 잘 압축할 수 있을까?</summary>
<div class="tc-faq__body" markdown="1">

논문에서 보인 작업들은 비교적 단기적이고 지역적인 조작 위주라서, 장기 계획이 필요한 과제에서는 주석만으로 충분한지 추가 실험이 필요해 보인다.

</div>
</details>

<details class="tc-faq">
<summary>Embodiment Card처럼 하드웨어 파라미터를 명시적으로 분리하는 방식과 taskcraft가 지향하는 latent world model 기반 embodiment-agnostic 표현 중 어느 쪽이 더 확장성이 좋을까?</summary>
<div class="tc-faq__body" markdown="1">

명시적 카드는 해석과 디버깅이 쉽지만 로봇 종류가 늘어날수록 카드 설계 비용이 커지고, latent 표현은 반대로 확장은 쉬운 대신 실패 원인 추적이 어려워지는 트레이드오프가 있다.

</div>
</details>

<details class="tc-faq">
<summary>희소 이진 보상만으로 GRPO를 돌렸는데, 작업 난이도가 더 높아지면 이 보상 신호로도 학습이 수렴할까?</summary>
<div class="tc-faq__body" markdown="1">

지금 벤치마크들은 성공/실패가 비교적 명확한 조작 과제라 가능했던 것으로 보이고, 다단계 장기 과제로 갈수록 중간 보상이나 shaping이 필요해질 가능성이 크다.

</div>
</details>

<div class="post-references">
<p class="section-label">참고문헌</p>
<div class="tc-refs">
<div class="tc-ref"><span class="tc-ref__group">원문</span><span class="tc-ref__item"><a href="https://huggingface.co/papers/2612.17172" target="_blank" rel="noopener">PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent</a> · hf-daily</span></div>
</div>
</div>
