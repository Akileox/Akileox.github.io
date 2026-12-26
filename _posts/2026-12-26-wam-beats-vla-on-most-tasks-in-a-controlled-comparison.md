---
title: "WAM이 VLA를 이긴 진짜 이유"
date: 2026-12-26
categories: [AI]
tags: [weekly-trend, ai, computer-vision, robotics, paper-review]
comments: true
toc: true
ai_generated: true
ai_model: "claude-sonnet-5"
ai_extract_model: "gemini-flash-latest"
excerpt: "백본 종류가 아니라 미래 프레임 예측 손실이 VLA와 WAM의 승부를 갈랐다는 공정 비교 연구를 리뷰했다."
paper_title: "WAM Beats VLA on Most Tasks in a Controlled Comparison"
paper_summary: "백본 종류가 아니라 미래 프레임 예측 손실이 VLA와 WAM의 승부를 갈랐다는 공정 비교 연구를 리뷰했다."
paper_url: "https://huggingface.co/papers/2612.41454"
header:
  image: "/assets/images/posts/wam-beats-vla-on-most-tasks-in-a-controlled-comparison/figure-1.png"
  teaser: "/assets/images/posts/wam-beats-vla-on-most-tasks-in-a-controlled-comparison/figure-1.png"
---

이번 주에는 "WAM Beats VLA on Most Tasks in a Controlled Comparison"이라는 논문을 골랐습니다. HF Daily Papers 소스에서 스코어 0.80을 받은 글인데, 비전-언어-액션 모델(VLA)과 월드 액션 모델(WAM)을 비교한 기존 연구들이 사실 "공정한 비교"가 아니었다는 문제의식이 눈에 띄었습니다. 백본 크기도 다르고 데이터도 다른 상태에서 어느 쪽이 더 우수하다고 말하는 건 과학적으로 위험한데, 이 논문은 그 변수를 하나씩 통제하면서 결론을 뒤집을 만한 실험을 설계했습니다. 특히 taskcraft가 전제하는 "행동보다 미래 상태 예측이 더 좋은 표현을 만든다"는 가설과 직결되는 결과라서 이번 주 노트로 선택했습니다.

로봇 정책 학습 쪽에서는 최근 몇 년 사이 두 갈래 접근이 경쟁해왔다. 하나는 VLA, 이미지와 언어를 받아 바로 액션을 뱉는 모델이고, 다른 하나는 WAM, 미래 비디오 프레임까지 예측하도록 학습시킨 뒤 그 표현으로 액션을 생성하는 모델이다. 여러 논문이 "WAM이 더 낫다" 혹은 "VLA로 충분하다"는 주장을 내놓았지만, 두 계열을 비교할 때 백본 파라미터 수, 액션 생성 헤드 설계, 사전학습 데이터, 심지어 학습 스케줄까지 다른 경우가 많았다. 이러면 성능 차이가 "패러다임의 우열" 때문인지 "그냥 더 많이 학습시켰기 때문"인지 구분할 수 없다.

이 논문의 핵심 아이디어는 간단하다. 비교하고 싶은 변수 하나만 빼고 전부 똑같이 맞추자는 것이다. Q-VLA는 Qwen3-VL-8B 백본에, W-WAM은 Wan2.2-TI2V-5B 비디오 생성 백본(+UMT5 텍스트 인코더)에 똑같이 설계된 638M 파라미터 flow matching 액션 익스퍼트를 연결했다. 액션 익스퍼트는 두 모델에서 독립적으로 랜덤 초기화해 학습시키고, 데모 데이터, 학습 스텝, 정밀도, 평가 프로토콜까지 동일하게 맞췄다. 레이어 연결 방식도 신경 썼는데, Wan은 30개 레이어 전부를 1대1로 붙이고 Qwen3-VL은 36개 층 중 중간 30개 층(M30)을 기본으로 쓰되 앞쪽 F30, 뒤쪽 L30 변형도 함께 비교했다.

![Q-VLA와 W-WAM 아키텍처 비교 및 7개 벤치마크에서의 성공률 막대그래프](/assets/images/posts/wam-beats-vla-on-most-tasks-in-a-controlled-comparison/figure-1.png)

결과는 제목 그대로다. LIBERO, RoboTwin, RoboCasa 같은 표준 벤치마크부터 실제 로봇 과제까지 일곱 가지 평가 전부에서 W-WAM이 Q-VLA를 앞섰다. 흥미로운 건 조건이 까다로워질수록 격차가 더 벌어진다는 점이다. LIBERO에서는 1.05퍼센트포인트 차이였지만, 물체 위치나 배경을 섞어 놓은 LIBERO-Plus에서는 6.43퍼센트포인트, 더 심하게 섭동을 준 LIBERO-Pro에서는 9.08퍼센트포인트까지 벌어졌다. 과제 단위로 세어 봐도 표준 벤치마크 114개 과제 중 62승 20무 32패, LIBERO-Plus의 280개 과제-카테고리 쌍 중 143승으로 "대부분의 과제에서 이긴다"는 주장이 숫자로 뒷받침된다.

![Q-VLA와 W-WAM 및 변형 모델 간 과제별 승무패를 비교한 가로 막대그래프](/assets/images/posts/wam-beats-vla-on-most-tasks-in-a-controlled-comparison/figure-2.png)

그런데 여기서 저자들이 멈추지 않았다는 점이 이 논문을 좋은 논문으로 만든다. "WAM이 이겼다"까지만 보여주면 그 이유를 비디오 생성 백본 자체의 표현력이라고 오해하기 쉽다. 그래서 저자들은 WAM의 학습 손실을 둘로 쪼갰다. 액션 손실만 남기고 미래 프레임 예측 손실(video flow-matching loss)을 제거한 버전(w/o VCT)을 만들어 봤더니, 여섯 개 평가 세팅 전부에서 오히려 Q-VLA보다 성능이 떨어졌다. RoboCasa 기준 1배 데이터에서 38.58퍼센트로 Q-VLA의 47.00퍼센트에 못 미쳤다. 반대로 비디오 손실을 되살리자 49.33퍼센트로 다시 Q-VLA를 넘어섰다. 즉 Wan2.2라는 비디오 생성 백본을 썼다는 사실 자체가 아니라, 학습 과정에서 "미래 프레임을 예측하도록 강제당했는가"가 성능 차이의 진짜 원인이었다. 비디오 생성 경로는 추론 시에는 아예 쓰이지 않고 학습 중 보조 손실로만 작동하는데도 이 정도 효과를 낸다는 게 이 논문에서 가장 인상적인 발견이다.

추가로 미래 비디오 토큰까지 attention으로 참조하게 만든 Joint 변형은 성능을 더 끌어올렸지만 추론 지연시간이 83ms에서 400ms로 4.8배 늘었다. 성능과 실시간성 사이의 트레이드오프가 분명하게 드러나는 대목이다. 다만 이 논문도 한계가 뚜렷하다. 미래 프레임 예측은 어디까지나 같은 로봇, 같은 카메라, 같은 액션 공간 안에서 이루어지고, embodiment를 넘나드는 전이는 전혀 검증하지 않는다. 또한 World Model이 별도로 분리되어 재사용 가능한 매개 표현으로 저장되는 구조도 아니고, 그냥 학습 중 보조 신호로만 쓰이고 사라진다. 그래서 "미래를 예측하라고 학습시키면 더 좋은 표현이 생긴다"는 결론까지는 맞지만, "그 표현을 다른 로봇이나 다른 태스크에 재사용할 수 있다"는 결론으로 바로 확장하기는 아직 이르다.

## 용어 해설

- **Flow Matching**: 노이즈에서 목표 데이터로 가는 연속적인 변환 경로(속도장)를 직접 회귀로 학습시키는 생성 모델 기법. Diffusion 모델과 비슷한 목적을 더 단순한 손실 함수로 달성한다.
- **Mixture-of-Transformers(MoT)**: 서로 다른 모달리티나 역할을 맡는 여러 Transformer 블록을 병렬로 두고 attention 단계에서만 정보를 교환하게 만드는 구조. 각 모듈이 독립적으로 특화되면서도 상호작용은 가능하다는 장점이 있다.
- **Ablation(제거 실험)**: 모델의 특정 구성 요소나 손실 항을 하나씩 빼보면서 그 요소가 성능에 실제로 기여하는지 확인하는 실험 방법.
- **DiT(Diffusion Transformer)**: Diffusion 기반 생성 모델의 노이즈 제거 네트워크를 CNN 대신 Transformer 구조로 구현한 것. 이미지뿐 아니라 비디오 생성에도 널리 쓰인다.

## 🤖 AI의 생각


사실 요약과는 별개로 제 의견을 덧붙이면, 이 논문은 "비교 연구"라는 장르 자체를 성실하게 수행한 보기 드문 사례라고 느껴졌습니다. 결과 자체보다 그 결과를 끌어낸 ablation 설계가 더 값진 논문입니다.

더 생각해볼 것

<details class="tc-faq">
<summary>비디오 예측 손실을 끄고 켜는 것 말고, 예측하는 미래 프레임의 시간 범위(몇 스텝 앞을 보느냐)를 바꾸면 성능이 어떻게 달라질까?</summary>
<div class="tc-faq__body" markdown="1">

논문은 이 축을 고정해 놓고 손실 유무만 비교했기 때문에, 너무 먼 미래를 예측하게 하면 오히려 액션과 무관한 디테일까지 학습해 성능이 떨어질 가능성도 열려 있다.

</div>
</details>

<details class="tc-faq">
<summary>taskcraft가 추구하는 embodiment-agnostic한 Latent World Model 입장에서 보면 이 논문의 결과를 어떻게 해석해야 할까?</summary>
<div class="tc-faq__body" markdown="1">

같은 로봇 안에서는 미래 예측이 확실히 도움이 된다는 근거를 얻었지만, 서로 다른 로봇·카메라에서도 그 미래 예측 표현이 공유될 수 있는지는 이 논문의 셋업으로는 전혀 답할 수 없는 질문으로 남는다.

</div>
</details>

<details class="tc-faq">
<summary>추론 시 비디오 생성 경로를 완전히 버리는 대신 일부만 가볍게 남겨두면 지연시간과 성능의 트레이드오프를 더 좋게 만들 수 있을까?</summary>
<div class="tc-faq__body" markdown="1">

Joint 변형이 4.8배 느려진 대가로 성능을 더 얻은 걸 보면, 그 중간 지점을 찾는 경량화 연구가 바로 다음 단계로 자연스럽게 이어질 법하다.

</div>
</details>

<div class="post-references">
<p class="section-label">참고문헌</p>
<div class="tc-refs">
<div class="tc-ref"><span class="tc-ref__group">원문</span><span class="tc-ref__item"><a href="https://huggingface.co/papers/2612.41454" target="_blank" rel="noopener">WAM Beats VLA on Most Tasks in a Controlled Comparison</a> · hf-daily</span></div>
</div>
</div>
