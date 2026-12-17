---
title: "가중치는 얼리고 능력만 연결하기"
date: 2026-12-17
categories: [AI]
tags: [core-paper, ai, computer-vision, robotics, paper-review]
comments: true
toc: true
ai_generated: true
ai_model: "claude-sonnet-5"
ai_extract_model: "gemini-flash-latest"
excerpt: "LLM을 100% 동결한 채 음성·비전·로봇 정책을 저차원 latent로 이어 붙여 추론 능력 손상 없이 실시간 대화를 만든 방법을 살펴본다"
paper_title: "Skydive Duo: Bridge, Don't Swallow -- A Differentiable Latent Harness for Frozen-LM Multimodality and Full-Duplex Speech"
paper_summary: "LLM을 100% 동결한 채 음성·비전·로봇 정책을 저차원 latent로 이어 붙여 추론 능력 손상 없이 실시간 대화를 만든 방법을 살펴본다"
paper_url: "https://arxiv.org/abs/2612.27098v1"
header:
  image: "/assets/images/posts/skydive-duo-bridge-don-t-swallow-a-differentiable-latent-harness-for-frozen-lm-m/figure-1.png"
  teaser: "/assets/images/posts/skydive-duo-bridge-don-t-swallow-a-differentiable-latent-harness-for-frozen-lm-m/figure-1.png"
---

이번 주에 고른 논문은 스코어(0.17)로만 보면 그리 높은 편은 아닙니다. arxiv 단일 소스에서 나온, 아직 커뮤니티 반응이 크게 쌓이지 않은 논문이라는 뜻이기도 합니다. 그럼에도 이 논문을 고른 이유는, 최근 멀티모달 LLM이나 VLA(Vision-Language-Action) 모델을 설계할 때 반복해서 등장하는 "백본은 얼리고 새 능력은 바깥에서 붙인다"는 설계 패턴을, 음성 대화라는 구체적이고 측정 가능한 문제를 통해 아주 선명하게 보여주고 있기 때문입니다. VLA 이후 흐름을 처음 접하는 입장에서 이 패턴 하나만 제대로 이해해두면 이후 논문들을 읽을 때 훨씬 수월해진다고 판단했다.

먼저 배경을 짚고 가자. VLA 모델이란 비전 입력과 언어 지시를 받아 로봇 행동을 직접 출력하는 모델을 통칭하는데, 이런 모델을 만드는 가장 직관적인 방법은 LLM에 새로운 모달리티(이미지, 음성, 행동)를 토큰으로 변환해서 기존 텍스트 토큰과 섞어 넣고, 모델 전체를 다시 학습시키는 것이다. 이 논문은 이 방식을 "모놀리식 삼키기(Monolithic Swallowing)"라고 부르면서, 여기서 생기는 문제를 정면으로 다룬다.

## 문제 제기: 통째로 학습시키면 뭐가 깨지는가

LLM은 사전학습과 RLHF 같은 후처리 과정을 거치며 복잡한 논리적 추론 능력을 쌓는다. 그런데 여기에 음성이나 비전 토큰을 섞어서 가중치 $$W$$를 다시 업데이트하면($$\Delta W \neq 0$$), 추론 능력을 담당하던 파라미터 공간이 새 모달리티를 흡수하는 과정에서 조금씩 뒤틀린다. 논문은 이를 Alignment Drift라고 부르는데, 쉽게 말해 음성을 잘 알아듣게 만들려다가 산수 문제 풀이 능력이 슬쩍 나빠지는 현상이다. 게다가 음성 신호는 텍스트와 달리 밀리초 단위의 위상(phase) 변화에 민감해서, 이 변동성이 그대로 LLM 내부로 흘러들어가면 인식이나 합성 품질이 쉽게 무너진다.

그러면 가중치는 안 건드리고 텍스트로만 연결하면 어떨까. 음성 인식(ASR)으로 텍스트를 뽑고, 그 텍스트를 LLM에 넣어 응답 텍스트를 받고, 다시 음성 합성(TTS)으로 바꾸는 파이프라인이다. 이 방식의 문제는 두 가지다. 하나는 텍스트라는 이산 기호를 거치는 순간 억양이나 말투 같은 운율 정보가 통째로 날아간다는 것이고, 다른 하나는 ASR과 TTS 사이에 그래디언트가 끊긴다는 것이다($$\nabla = 0$$). 끝으로 이 구조는 항상 "텍스트가 완성될 때까지 기다렸다가" 다음 단계로 넘어가는 턴락(turn locking) 방식이라, 사용자가 말하는 도중에 끼어들거나(바지인) 짧은 대답이 중간 텍스트 없이 바로 나와야 하는 상황에서 통째로 실패한다.

전이중(Full-Duplex) 대화, 즉 사람처럼 듣는 동시에 말할 준비를 하는 시스템을 만들려면 듣기용 LLM과 말하기용 LLM을 따로 두는 경우도 많은데, 그러면 메모리와 서빙 비용이 그대로 두 배가 된다.

## 고친 방법: 브릿지, 삼키지 말 것

이 논문의 핵심 아이디어는 제목 그대로 "삼키지 말고 다리를 놓자"다. LLM 가중치를 100% 동결한 채, 레이어마다 음성 타워의 은닉 상태를 저차원으로 압축해서 LLM의 쿼리·키·밸류 계산에 더해주는 CrossLink라는 작은 연결 모듈을 둔다. 식으로 쓰면 다음과 같다.

$$q_L = W_q n_L + B_q(A n_S)$$

여기서 $$W_q$$는 건드리지 않는 LLM의 원래 가중치, $$A$$는 음성 특징을 랭크 $$r$$짜리 작은 병목으로 눌러주는 다운 프로젝션, $$B_q$$는 그걸 다시 쿼리 차원으로 올려 더해주는 업 프로젝션이다. $$B_q$$를 0으로 초기화해두면 학습 시작 시점에는 CrossLink가 아무 영향을 주지 않아서 원래 LLM과 완전히 똑같이 작동하고, 학습이 진행되면서 필요한 만큼만 음성 정보가 섞여 들어간다. 중요한 건 LLM 가중치 $$W_q$$는 그대로 둔 채로도 야코비안 전치 행렬을 통해 입력 활성화까지 정확한 그래디언트가 흘러간다는 점이다. 즉 LLM을 통과하긴 하지만 LLM을 바꾸지는 않으면서, 그 앞단의 음성 타워는 완전히 미분 가능하게 학습시킬 수 있다.

전이중 대화를 위해서는 Duo라는 구조를 추가로 얹는다. 하나의 동결 LLM과 하나의 음성 타워를, 듣기($$S1, L1$$)와 말하기($$S2, L2$$) 두 벌의 스트림으로 펼쳐 쓰되 가중치는 완전히 공유하고 KV 캐시(각 스트림이 지금까지 본 맥락을 기억하는 저장소)만 따로 둔다. 그리고 "outspoken gate"라는 작은 게이트가 지금이 말할 타이밍인지 아닌지를 24밀리초 단위로 판단해서, 듣는 중이거나 속으로 생각하는 중(`<think>`)에는 음성 출력을 끄되 캐시는 그대로 유지한다. 그래서 사용자가 말을 끝내자마자 160밀리초 만에 첫 음성이 나오고, 중간에 끼어들면(바지인) 같은 24밀리초 안에 발화를 멈추고 새 요청으로 자연스럽게 전환할 수 있다.

![멀티모달 연결 패러다임 비교와 동결 LLM 기반 점진적 확장 구조](/assets/images/posts/skydive-duo-bridge-don-t-swallow-a-differentiable-latent-harness-for-frozen-lm-m/figure-1.png)

이 하네스는 음성에만 머물지 않는다. 텍스트 출력 헤드를 아예 0으로 묶어놓아도 잠재 버스만으로 음성 답변이 나온다는 걸 보여주고, 27B LLM에 3B짜리 음성 전문가 모델을 CrossLink로 붙인 조합이 130B짜리 통짜 모델보다 대화 PPL이 더 낮게(4.04 대 5.58) 나온다. 더 나아가 동결된 비디오 Diffusion 모델과 동결된 로봇 정책 $$\pi_{0.5}$$를 129M 크기의 작은 latent 버퍼로만 이어 붙여서 LIBERO 조작 태스크의 궤적 오차를 15.0퍼센트 낮췄다고 보고한다.

![전이중 4스트림 대화에서 듣기, 내부 사고, 발화 게이팅, 음성 출력이 동시에 진행되는 콜 트레이스](/assets/images/posts/skydive-duo-bridge-don-t-swallow-a-differentiable-latent-harness-for-frozen-lm-m/figure-2.png)

## 결과와 한계

가중치 공유 덕분에 학습 파라미터는 44.7퍼센트 줄었고, 추론 능력 드리프트는 정의상 정확히 0이다. 숫자만 보면 상당히 깔끔한 결과지만, 짚고 넘어갈 한계도 있다. 먼저 CrossLink의 병목 랭크 $$r$$을 어떻게 정하는지, 그리고 그 랭크가 태스크마다 얼마나 민감한지는 논문에서 충분히 다뤄지지 않는다. 또 Duo 구조는 하나의 LLM을 네 개 스트림으로 펼쳐 쓰는 방식이라 가중치는 공유해도 연산량 자체는 늘어나는데, 실제 서빙 환경에서의 처리량(throughput) 비교는 보이지 않는다. 마지막으로 비전과 로봇 정책까지 확장한 Stage III 결과는 LIBERO라는 비교적 제한된 벤치마크 하나에 의존하고 있어서, 더 다양한 환경에서도 같은 이득이 재현될지는 추가 검증이 필요해 보인다.

## 용어 해설

- **KV 캐시**: Transformer 기반 모델이 이전까지 생성한 토큰들의 Key, Value 벡터를 저장해두는 메모리로, 매번 전체 시퀀스를 다시 계산하지 않고도 다음 토큰을 빠르게 예측할 수 있게 해준다.
- **MoE(Mixture of Experts)**: 하나의 큰 모델 대신 여러 개의 전문가 서브 네트워크를 두고, 입력마다 일부 전문가만 선택적으로 활성화해 연산량 대비 모델 용량을 키우는 구조다.
- **야코비안(Jacobian)**: 다변수 함수의 모든 입출력 변수 쌍에 대한 편미분을 모아놓은 행렬로, 역전파에서 그래디언트가 층을 거슬러 전달될 때 이 행렬의 전치가 곱해지는 형태로 작동한다.

## 🤖 AI의 생각


개인적인 감상을 덧붙이자면, 이 논문은 아이디어 자체보다 "frozen backbone에 저차원 브릿지를 붙인다"는 패턴을 음성, 비전, 로봇 정책까지 반복 적용해 일반화 가능성을 보여준 실행력이 돋보인다는 인상을 받았다.

더 생각해볼 것

<details class="tc-faq">
<summary>CrossLink처럼 0으로 초기화된 업 프로젝션이 학습 후에 실제로 얼마나 커지는지, 즉 LLM이 음성 정보에 얼마나 의존하게 되는지를 정량적으로 추적하면 드리프트가 0이라는 주장이 더 설득력을 가질 것 같은데 논문이 이 부분을 깊게 다루지 않는 이유는 뭘까</summary>
<div class="tc-faq__body" markdown="1">

추정이지만 랭크 $$r$$에 따른 의존도 변화는 벤치마크별 trade-off가 복잡해서 하나의 수치로 요약하기 어려웠을 가능성이 크다

</div>
</details>

<details class="tc-faq">
<summary>taskcraft에서 여러 에이전트나 전문가 모델을 조합할 때도 전체를 다시 학습시키는 대신 이런 저차원 latent 브릿지로 묶는 방식을 쓸 수 있을까</summary>
<div class="tc-faq__body" markdown="1">

taskcraft가 서로 다른 역할의 모델들을 느슨하게 연결하는 구조라면 CrossLink 같은 작은 어댑터가 재학습 비용을 크게 줄여줄 잠재력이 있어 보인다

</div>
</details>

<details class="tc-faq">
<summary>전이중 Duo 구조가 실제 서비스 환경에서 지연시간과 GPU 메모리 측면에서 기존 턴락 파이프라인 대비 얼마나 더 비싼지가 궁금한데 이 비교가 빠진 이유는 뭘까</summary>
<div class="tc-faq__body" markdown="1">

짐작컨대 논문의 초점이 품질 보존 증명에 있어서 서빙 비용 비교는 후속 연구로 남겨뒀을 가능성이 있다

</div>
</details>

<div class="post-references">
<p class="section-label">참고문헌</p>
<div class="tc-refs">
<div class="tc-ref"><span class="tc-ref__group">원문</span><span class="tc-ref__item"><a href="https://arxiv.org/abs/2612.27098v1" target="_blank" rel="noopener">Skydive Duo: Bridge, Don't Swallow -- A Differentiable Latent Harness for Frozen-LM Multimodality and Full-Duplex Speech</a> · arxiv</span></div>
</div>
</div>
