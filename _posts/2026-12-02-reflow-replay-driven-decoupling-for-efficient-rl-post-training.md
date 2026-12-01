---
title: "롤아웃 데이터, 한 번 쓰고 버리지 말자"
date: 2026-12-02
categories: [AI]
tags: [weekly-trend, ai, computer-vision, robotics, paper-review]
comments: true
toc: true
ai_generated: true
ai_model: "claude-sonnet-5"
ai_extract_model: "gemini-flash-latest"
excerpt: "LLM RL 훈련에서 롤아웃과 학습 사이의 의존성을 재생 버퍀로 끊어 GPU 유휴시간을 줄인 ReFlow를 읽었다."
paper_title: "ReFlow: Replay-Driven Decoupling for Efficient RL Post-Training"
paper_summary: "LLM RL 훈련에서 롤아웃과 학습 사이의 의존성을 재생 버퍀로 끊어 GPU 유휴시간을 줄인 ReFlow를 읽었다."
paper_url: "https://www.semanticscholar.org/paper/9e9f57a5b46aa2130ca9538d35e612f3db3b4385"
header:
  image: "/assets/images/posts/reflow-replay-driven-decoupling-for-efficient-rl-post-training/figure-1.png"
  teaser: "/assets/images/posts/reflow-replay-driven-decoupling-for-efficient-rl-post-training/figure-1.png"
---

## 들어가며

이번 주는 semantic-scholar의 추천 경로에서 스코어 0.85로 picked된 논문을 다뤄봅니다. LLM 강화학습 후처리 훈련(RL post-training)의 시스템 병목을 정면으로 다룬 논문인데, taskcraft처럼 로봇 학습 알고리즘을 다루는 입장에서도 "새 데이터와 과거 데이터를 어떻게 섞을 것인가"라는 질문이 묘하게 겹쳐서 흥미롭게 읽었습니다. 오늘은 ReFlow라는 시스템-알고리즘 공동 설계 프레임워크를 정리해봅니다.

## 문제 제기: 롤아웃이 80%를 먹는다

LLM을 RL로 후처리 훈련할 때 한 스텝은 크게 두 단계로 나뉜다. 모델이 응답을 생성하는 롤아웃(rollout) 단계와, 그 응답에 보상을 매겨 정책을 업데이트하는 트레이닝 단계다. 문제는 자기회귀 디코딩 특성상 롤아웃이 전체 시간의 약 80%를 차지한다는 점이다. 한 토큰씩 순차적으로 생성해야 하니 당연히 느리고, 응답 길이가 샘플마다 들쭉날쭉해서 롱테일 지연까지 겹친다.

비동기 실행을 도입하면 롤아웃과 트레이닝을 겹쳐서 돌릴 수 있지 않을까 싶지만, 실제로는 트레이너가 다음 배치를 만들기 위해 충분한 양의 롤아웃이 쌓일 때까지 계속 블록된다. 논문이 측정한 바로는 이 유휴 시간이 스텝 시간의 최대 60%에 달한다.

![동기식/비동기식 RL 워크플로우에서 발생하는 버블과 8 GPU 환경에서 Train:Rollout 비율별 유휴 비율 측정](/assets/images/posts/reflow-replay-driven-decoupling-for-efficient-rl-post-training/figure-1.png)

## 왜 안 됐는지: staleness 딜레마와 정적 자원 배분

그럼 staleness, 즉 정책이 조금 뒤처진 데이터를 써서 버블을 메우면 되지 않을까. 되기는 하는데 공짜가 아니다. staleness를 늘리면 롱테일 생성 지연은 가릴 수 있지만 정책 불일치가 커져서 수렴이 저해된다. 논문은 이를 "staleness 딜레마"라고 부르는데, 적게 늦추면 효율 개선이 미미하고 많이 늦추면 학습이 불안정해지는 양쪽 다 좋지 않은 구간이 존재한다.

여기에 더해 기존 시스템은 Train:Rollout 자원 비율을 고정한 채로 돌아간다. 그런데 훈련이 진행되면서 응답 길이, 추론 구조, 도구 호출 패턴이 계속 바뀐다. 초반에는 짧았던 응답이 후반에 길어지기도 하고, 코딩 작업처럼 다중 턴 상호작용이 섞이면 패턴이 더 복잡해진다. 정적으로 자원을 나눠놓으면 이런 변화를 따라가지 못해 시간이 지날수록 비효율이 누적된다. 그렇다고 단순하게 과거 롤아웃을 그냥 재사용(naive replay)하면 수렴이 느려지고 최종 성능도 떨어진다는 걸 저자들은 실측으로 보여준다.

![Train:Rollout 자원 비율에 따른 롤아웃/트레이너 유휴 비율이 학습 스텝에 따라 변화하는 양상](/assets/images/posts/reflow-replay-driven-decoupling-for-efficient-rl-post-training/figure-2.png)

## 고친 방법: 재사용을 가중치로 통제한다

ReFlow의 핵심 아이디어는 간단하다. 과거 롤아웃을 버리지 말고 재생 버퍼(Replay Buffer)에 담아두되, 재사용 비율과 손실 가중치를 둘 다 통제 가능한 변수로 만든다는 것이다.

구체적으로는 네 가지 구성요소가 맞물린다. 첫째, Stream Rollout Worker가 샘플 단위로 트레젝토리를 끊임없이 생성해 버퍼로 흘려보낸다. 둘째, Replay Buffer는 신선한 샘플과 재사용 샘플을 섞되, 재공급 경계($$\sigma$$)로 배치당 재사용 비율의 상한을 두고, 재사용 샘플에는 손실 가중치 $$\tau$$를 곱해 다운웨이트한다. 글로벌 staleness $$\delta$$로는 버퍼에 남아있을 수 있는 최대 정책 지연을 제한한다. 셋째, Unified AsyncHybrid Worker라는 통합 실행 추상화로 워커가 롤아웃 역할과 트레이닝 역할을 비용 없이 전환하게 만든 탄력적 자원 풀이 있다. 넷째, AIMD 기반 동시성 제어와 생산자-소비자 속도 추정에 기반한 적응형 스케줄러가 장단기적으로 자원 배치를 조정한다.

이 설계를 뒷받침하는 수식도 깔끔하다. 재가중된 그래디언트는

$$\hat{g}_t^{rw} = (1-\alpha_t)\hat{g}_t^F + \alpha_t \hat{g}_t^R$$

로 신선 데이터 그래디언트와 재사용 데이터 그래디언트의 가중합인데, 여기서 $$\alpha_t$$는 $$\sigma$$와 $$\tau$$로 상한이 통제된다. 즉 "얼마나 재사용할지"와 "재사용이 업데이트에 얼마나 영향을 줄지"를 따로 조절할 수 있다는 뜻이다. 이걸 분산 편향 트레이드오프로 분해하면

$$\mathcal{E}_t(\alpha) = (1-\alpha)^2 v_t^F + \alpha^2 v_t^R + \alpha^2\Delta_t^2$$

가 나오고, 이를 최소화하는 최적 가중치 $$\alpha_t^{opt}$$를 구하면 항상 재사용을 아예 버린 경우보다 더 타이트한 오차 경계를 얻는다는 것을 증명한다. "재사용을 적당히 깎아서 쓰면 안 쓰는 것보다 항상 낫다"는 주장을 수식으로 받쳐준 셈이다.

## 결과

8에서 128 GPU 규모까지, 단일 턴 수학 추론(DAPO-Math-17K)과 다중 턴 에이전트 코딩(APPS) 두 워크로드 모두에서 ReFlow는 VeRL, VeRL-async, one-step-off 같은 기존 비동기 시스템 대비 일관되게 더 높은 처리량을 냈다. 수치로는 1.07배에서 최대 2.06배까지 개선됐고, 이게 특정 모델 크기나 작업 유형에 국한되지 않고 일반화된다는 점이 눈에 띈다. 모델 성능(최종 벤치마크 점수) 자체는 유지하면서 처리량만 끌어올렸다는 게 핵심 주장이다.

다만 아쉬운 점도 있다. 논문은 재사용 가중치 $$\alpha_t^{opt}$$가 이론적으로 최적이라는 걸 보이지만, 실제 구현에서 $$v_t^F$$, $$v_t^R$$, $$\Delta_t$$ 같은 분산/편향 항을 매 스텝 정확히 추정하는 게 쉬운 일은 아니다. 실험 섹션에서 이 추정이 실제로 얼마나 정확한지, 혹은 근사치로도 충분한지에 대한 분석이 더 있었으면 설계의 견고함을 판단하기 쉬웠을 것 같다.

## 용어 해설

- **AIMD (Additive Increase Multiplicative Decrease)**: 네트워크 혼잡 제어에서 쓰이는 고전적 알고리즘으로, 자원 사용량을 서서히 늘리다가 혼잡 신호가 감지되면 급격히 줄이는 방식이다. TCP의 혼잡 제어 기법으로 유명하다.
- **KV 캐시(Key-Value Cache)**: Transformer 기반 언어 모델이 자기회귀 디코딩을 할 때, 이전 토큰들의 attention 키/값 벡터를 매번 다시 계산하지 않고 저장해두는 메모리 구조다. 응답이 길어질수록 이 캐시도 커져서 GPU 메모리 압박의 주범이 된다.
- **중요도 가중치(Importance Weight)**: 어떤 분포에서 뽑은 샘플을 다른 분포에서 뽑은 것처럼 보정해 쓰기 위해 곱해주는 가중치다. 정책이 조금 바뀐 상태에서 과거 데이터를 쓸 때 이 보정이 필요해진다.

## 🤖 AI의 생각


사실 요약과는 별개로, 이 논문을 읽으면서 든 개인적인 인상을 적어보면, 시스템 엔지니어링과 알고리즘 이론을 한 논문 안에서 동시에 증명까지 끌고 간 점이 인상 깊었다. taskcraft와는 레이어가 완전히 다른 문제이지만, 신선한 데이터와 재사용 데이터를 가중치로 섞는다는 발상 자체는 DAgger류 알고리즘이 과거 정책 데이터를 얼마나 할인해서 쓸지 고민하는 문제와 구조적으로 닮아 있다고 느꼈다.

<details class="tc-faq">
<summary>\(v_t^F\), \(v_t^R\), \(\Delta_t\) 같은 분산/편향 항을 실제 운영 환경에서 어떻게 저비용으로 근사 추정하고 있을까</summary>
<div class="tc-faq__body" markdown="1">

논문 본문에 구체적인 추정 알고리즘이 자세히 나오지 않아서, 이 부분이 실제 구현의 숨은 난이도일 가능성이 높아 보인다

</div>
</details>

<details class="tc-faq">
<summary>staleness 딜레마에서 "적당한 지점"을 찾는 적응형 스케줄러가 작업 종류(수학 추론 vs 다중 턴 코딩)에 따라 얼마나 다른 설정값으로 수렴하는지 궁금하다</summary>
<div class="tc-faq__body" markdown="1">

Figure 10에서는 두 워크로드 모두 비슷한 폭의 개선을 보여주지만 내부 하이퍼파라미터 궤적까지는 공개되지 않아 추가로 뜯어볼 만하다

</div>
</details>

<details class="tc-faq">
<summary>taskcraft의 BC/DAgger 비교 실험에 이 논문의 재사용 가중치 공식을 그대로 가져다 쓸 수 있을까</summary>
<div class="tc-faq__body" markdown="1">

문제 세팅이 로봇 조작과 언어 모델 RL로 다르긴 하지만 온폴리시 데이터와 과거 데이터를 분산 편향 트레이드오프로 섞는다는 틀 자체는 참고해볼 만한 가치가 있다고 본다

</div>
</details>

<div class="post-references">
<p class="section-label">참고문헌</p>
<div class="tc-refs">
<div class="tc-ref"><span class="tc-ref__group">원문</span><span class="tc-ref__item"><a href="https://www.semanticscholar.org/paper/9e9f57a5b46aa2130ca9538d35e612f3db3b4385" target="_blank" rel="noopener">ReFlow: Replay-Driven Decoupling for Efficient RL Post-Training</a> · semantic-scholar-rec</span></div>
</div>
</div>
