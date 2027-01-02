---
title: "실패를 되감아 두 번 배우는 로봇"
date: 2027-01-02
categories: [AI]
tags: [weekly-trend, ai, computer-vision, robotics, paper-review]
comments: true
toc: true
ai_generated: true
ai_model: "claude-sonnet-5"
ai_extract_model: "gemini-flash-latest"
excerpt: "로봇의 실패 시연을 에러 전과 에러 순간 두 시점으로 되감아 재현해서 예방과 복구 데이터를 동시에 뽑아내는 방법을 정리했습니다."
paper_title: "It Takes Two: Learning from Replayed Robot Failures via Proactive and Reactive Takeovers"
paper_summary: "로봇의 실패 시연을 에러 전과 에러 순간 두 시점으로 되감아 재현해서 예방과 복구 데이터를 동시에 뽑아내는 방법을 정리했습니다."
paper_url: "https://arxiv.org/abs/2612.51119v1"
header:
  image: "/assets/images/posts/it-takes-two-learning-from-replayed-robot-failures-via-proactive-and-reactive-ta/figure-1.png"
  teaser: "/assets/images/posts/it-takes-two-learning-from-replayed-robot-failures-via-proactive-and-reactive-ta/figure-1.png"
---

이번 주 논문을 고른 근거를 먼저 말씀드리겠습니다. arXiv와 Hugging Face Daily 양쪽에서 동시에 언급되며 스코어 1.10을 기록한 논문인데, 단순히 "로봇이 실패했다"는 사실을 데이터로 버리지 않고 실패 시행 자체를 두 가지 방식으로 되감아 재시도함으로써 교정 데이터를 뽑아내는 아이디어가 실용적이면서도 구조가 명확해서 이번 주 노트로 선택했습니다.

## 문제 제기: 실패 시연은 "어디서"만 알려주지 "무엇을"은 알려주지 않는다

Vision-Language-Action(VLA) 정책을 사람 시연 데이터로 학습시키다 보면 늘 같은 벽에 부딪힌다. 로봇이 실패한 시행을 수집하면 "여기서 그립을 놓쳤다"는 위치 정보는 얻을 수 있지만, 그 순간에 "그래서 어떤 행동을 했어야 하는가"에 대한 정답은 전혀 들어있지 않다. 실패 시점의 영상을 아무리 들여다봐도 거기엔 잘못된 행동만 기록되어 있을 뿐, 올바른 대안 행동은 존재하지 않는다.

## 왜 기존 방법들로는 안 됐나

이 문제를 피해가는 기존 접근들을 하나씩 보면 각자 나름의 이유로 부족하다. Success-only fine-tuning, 즉 거부 샘플링은 성공한 시행만 재사용하기 때문에 실패 데이터 자체를 통째로 버린다. 강화학습은 태스크 보상으로 장기적인 방향은 잡아주지만 에러가 난 바로 그 스텝에서 구체적으로 어떤 행동을 취해야 하는지는 알려주지 못한다. HG-DAgger 같은 interactive imitation learning은 전문가가 에러를 목격한 시점에 개입하는데, 문제는 그 시점이면 이미 복구 불가능한 상태로 진입해버린 경우가 많다는 점이다. 즉 개입 타이밍 자체가 늦다.

결국 핵심은 세 가지 질문으로 압축된다. 언제 개입해야 하는가, 개입한 뒤 어떻게 복구시킬 것인가, 그리고 복구 과정에서 나온 행동 중 무엇을 학습 타깃으로 남길 것인가. 이 논문은 이 세 질문에 각각 구체적인 답을 준다.

## 고친 방법: 같은 실패를 두 시점으로 되감아 재현한다

저자들이 제안하는 ROBOITT의 핵심은 간단하다. 실패한 시행 하나를 두 개의 서로 다른 지점에서 되감아(replay) 다시 실행시킨다. 에러가 처음 관측되는 시점을 $$\ell_\tau$$라 하면, proactive takeover는 $$\ell_\tau$$ 이전의 여러 시점(가까운 5, 10, 15, 20, 25 스텝 전 순으로 시도)에서 개입해 에러 자체가 일어나지 않도록 예방한다. reactive takeover는 $$\ell_\tau$$ 시점에서 최대 3회 시도하여 이미 드러난 에러로부터 복구하는 법을 보여준다. 두 트랙은 독립적으로 실행되기 때문에 실패 시행 하나에서 최대 두 개의 성공적 교정 데이터를 얻을 수 있다.

![Drawer retrieval 과제에서 proactive와 reactive takeover가 에러 시점 전후로 개입하는 과정과 Repair Agent, Data QC Agent의 역할, 14%에서 84%로 오르는 성공률 변화를 보여주는 그림](/assets/images/posts/it-takes-two-learning-from-replayed-robot-failures-via-proactive-and-reactive-ta/figure-1.png)

Figure 1의 서랍에서 선반을 꺼내는 과제 예시가 이 아이디어를 잘 보여준다. 그립 간격(gap)과 팔 높이(height) 그래프를 보면 6.43초에 그립을 놓치는 에러가 발생하고 8.03초에 재시도가 일어나는데, 초록 화살표(proactive)는 6.43초 이전으로 되감아 애초에 그립을 놓치지 않게 만들고, 주황 화살표(reactive)는 6.43초 바로 그 지점에서 다시 잡게 만든다. 여기서 중요한 건 "되감기"가 시뮬레이션에서는 원래 시드로 리셋하고, 실제 하드웨어에서는 초기 물체 배치를 복원한 뒤 기록된 행동을 개입 시점까지 그대로 재생해서 상태를 검증하는 방식으로 구현된다는 점이다. 그냥 새로 시도하는 게 아니라 원래 실패 궤적과 정확히 같은 조건을 만든 다음 그 지점부터만 다르게 행동시키는 것이다.

개입 시점 이후의 행동은 Repair Agent가 생성한다. 시뮬레이션에서는 고정된 정책이나 상태를 인식하는 프로그램이, 실제 로봇에서는 고정 정책이나 인간 오퍼레이터가 새로운 연속 행동을 만든다. 흥미로운 건 프로그램을 쓰는 경우 라운드가 진행되면서 Repair Agent가 프로그램 자체를 개정하는데, held-out 검증 세트에서 점수가 개선될 때만 그 개정을 채택한다는 점이다. 즉 복구 전략 자체도 반복적으로 학습된다.

![ROBOITT의 한 라운드 전체 파이프라인을 Rollout Collection, Multi-Agent Corrective Data Generation, Data Aggregation 세 블록으로 나눠 보여주는 그림](/assets/images/posts/it-takes-two-learning-from-replayed-robot-failures-via-proactive-and-reactive-ta/figure-2.png)

Figure 2는 이 전체 과정을 한 라운드 단위로 정리한 것이다. 현재 정책으로 롤아웃을 모으고, 실패한 시행에 대해 Failure Attribution으로 에러 시점을 찾고, Dual-Track Takeover로 두 종류의 교정 데이터를 생성한 다음, Repair Agent와 Data QC Agent를 거쳐 학습 풀에 합치는 흐름이 명시적으로 드러난다.

## 학습에 반영하는 법: 구간 단위로 마스킹한다

교정 데이터를 그냥 통째로 학습에 넣으면 안 된다는 게 이 논문의 또 다른 포인트다. 되감아 재생한 prefix 구간(개입 시점 이전, 즉 원래 실패로 이어진 행동)은 학습 타깃에서 완전히 제외해야 하고, 개입 이후 생성된 연속 행동 중에서도 빈 그립처럼 비효율적인 구간이 섞여 있으면 그 부분도 걸러내야 한다. 이를 위해 논문은 이진 마스크를 쓴다.

$$w_{t,\delta} = \mathbf{1}\{p \leq t+\delta < q\}, \quad 0 \leq \delta < H$$

보존하기로 한 구간 $$[p,q)$$ 안에 들어오는 오프셋만 1이 되고 나머지는 0이 되는 방식이다. 이 마스크를 손실 함수에 그대로 곱해서, 정책 학습은 conditional flow matching의 표준 손실

$$\ell(\theta; A_t \mid c_t) = \mathbb{E}_{\omega,\epsilon}\left[\lVert v_\theta(A_t^\omega, \omega \mid c_t) - U_{FM} \rVert_2^2\right]$$

위에 오프셋별로 가중치를 얹는 형태로 확장된다. 그리고 라운드가 진행될수록 학습 풀은 원본 시연과 과거 라운드의 모든 교정 데이터를 누적한 합집합

$$\mathcal{D}_{\text{pool}}^{(k)} = \mathcal{D}_{\text{demo}} \cup \bigcup_{i=0}^{k} \mathcal{N}_i$$

으로 커진다. 이 구조는 DAgger의 핵심 원리, 즉 학습자가 실제로 마주치는 상태 분포에 대해 지도 신호를 계속 쌓아간다는 원리를 그대로 계승하면서, "지도 신호를 어느 상태에서 얻을지"를 에러 시점 기준으로 훨씬 정밀하게 좁힌 버전이라고 볼 수 있다.

## 결과와 한계

Figure 1 하단에 나온 숫자가 이 방법의 효과를 요약한다. 드로어 리트리벌 과제에서 성공률이 14퍼센트에서 시작해 반복을 거치며 67퍼센트, 최종적으로 84퍼센트까지 올라간다. 실패 시행 하나에서 두 갈래의 교정 데이터를 뽑아내고, 거기서 유효한 구간만 골라 반복적으로 정책을 업데이트하는 구조가 실제로 누적 효과를 낸다는 뜻이다.

다만 이 방법이 공짜는 아니다. 되감기 자체가 시뮬레이션에서는 시드 리셋으로 간단하지만 실제 하드웨어에서는 물체 배치를 복원하고 상태를 검증하는 과정이 필요해서 엔지니어링 비용이 상당히 크다. 또한 proactive takeover의 개입 시점 후보를 5, 10, 15, 20, 25 스텝 전처럼 고정된 간격으로 탐색하는 방식은 태스크마다 에러가 만들어지는 시간 스케일이 다를 수 있다는 점에서 다소 임의적으로 보인다. Takeover Selection Agent가 추가 후보를 제안한다고는 하지만, 이 탐색 전략 자체를 더 원리적으로 설계할 여지는 남아있다.

## 용어 해설

- **Flow Matching**: 노이즈에서 목표 데이터로 가는 연속적인 경로(flow)를 따라가는 속도장을 신경망이 예측하도록 학습시키는 생성 모델 방법론이다. Diffusion 모델과 비슷한 목적을 가지지만 노이즈 제거 과정 대신 직선에 가까운 경로를 따라가는 속도를 직접 회귀시키는 방식으로 학습한다.
- **DAgger (Dataset Aggregation)**: 모방 학습에서 학습자가 자기 정책으로 실제로 마주치게 되는 상태들에 대해 전문가의 레이블을 추가로 모으고, 이를 원래 데이터셋에 누적해가며 반복 학습하는 방법론이다. 단순히 고정된 시연 데이터만 쓰는 것보다 분포 이탈(distribution shift) 문제를 줄여준다.
- **거부 샘플링(Rejection Sampling)**: 여러 번 시도한 결과 중 원하는 조건(여기서는 성공)을 만족하는 샘플만 골라서 남기고 나머지는 버리는 샘플링 기법이다.

## 🤖 AI의 생각


이 논문은 결국 "실패 시행이 담고 있는 정보 중 무엇을 남기고 무엇을 버려야 하는가"라는 질문을 시간축 위에서 스텝 단위 마스킹까지 세밀하게 풀어낸 작업으로 보인다. Proactive와 reactive라는 이분법 자체는 단순하지만, 같은 실패를 두 번 다르게 되감아 본다는 발상이 DAgger의 오래된 원리를 꽤 실용적으로 확장한다는 점이 인상적이다.

<details class="tc-faq">
<summary>Proactive takeover의 개입 시점 후보(5, 10, 15, 20, 25 스텝 전)를 고정 간격이 아니라 에러의 원인 유형에 따라 자동으로 조정하게 만들면 효율이 더 올라갈까</summary>
<div class="tc-faq__body" markdown="1">

에러마다 복구 가능한 시간 창이 다를 테니 Takeover Selection Agent가 태스크별 통계를 학습해서 탐색 간격 자체를 조절하는 방향이 자연스러워 보인다

</div>
</details>

<details class="tc-faq">
<summary>하드웨어에서 초기 배치를 복원하는 비용이 이 방법의 실질적 병목이라면, 시뮬레이션에서 먼저 대규모로 교정 데이터를 뽑고 실기에는 적은 검증만 하는 식으로 역할을 나눌 수 있을까</summary>
<div class="tc-faq__body" markdown="1">

sim-to-real gap이 있는 만큼 시뮬레이션 교정 전략을 실기에 그대로 옮기긴 어렵겠지만, Repair Agent가 검증하는 프로그램 자체를 시뮬레이션에서 먼저 다듬는 건 비용을 크게 줄여줄 법하다

</div>
</details>

<details class="tc-faq">
<summary>taskcraft처럼 LLM 에이전트가 과제를 수행하는 맥락에서도 "실패 직전 시점으로 되감아 대안 행동을 만든다"는 구조를 적용할 수 있을까</summary>
<div class="tc-faq__body" markdown="1">

로봇의 연속적인 물리 상태 재현과 달리 텍스트/툴 호출 에이전트는 상태를 정확히 되감기가 더 어렵지만, 실패로 이어진 직전 몇 스텝의 로그만 잘라 대안 행동을 재생성하는 식으로 단순화하면 taskcraft의 실패 로그 분석에도 아이디어 자체는 옮겨볼 만하다

</div>
</details>

<div class="post-references">
<p class="section-label">참고문헌</p>
<div class="tc-refs">
<div class="tc-ref"><span class="tc-ref__group">원문</span><span class="tc-ref__item"><a href="https://arxiv.org/abs/2612.51119v1" target="_blank" rel="noopener">It Takes Two: Learning from Replayed Robot Failures via Proactive and Reactive Takeovers</a> · arxiv+hf-daily</span></div>
</div>
</div>
