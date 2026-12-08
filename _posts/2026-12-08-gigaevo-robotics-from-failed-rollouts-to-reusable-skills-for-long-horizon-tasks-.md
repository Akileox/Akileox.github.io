---
title: "실패한 롤아웃도 쌓이면 스킬이 된다"
date: 2026-12-08
categories: [AI]
tags: [weekly-trend, ai, computer-vision, robotics, paper-review]
comments: true
toc: true
ai_generated: true
ai_model: "claude-sonnet-5"
ai_extract_model: "gemini-flash-latest"
excerpt: "로봇 컨트롤러를 코드로 표현해 진화시키고, 실패한 시도조차 재사용 가능한 스킬로 축적하는 GigaEvo-Robotics를 읽었습니다."
paper_title: "GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots"
paper_summary: "로봇 컨트롤러를 코드로 표현해 진화시키고, 실패한 시도조차 재사용 가능한 스킬로 축적하는 GigaEvo-Robotics를 읽었습니다."
paper_url: "https://huggingface.co/papers/2612.02290"
header:
  image: "/assets/images/posts/gigaevo-robotics-from-failed-rollouts-to-reusable-skills-for-long-horizon-tasks-/figure-1.png"
  teaser: "/assets/images/posts/gigaevo-robotics-from-failed-rollouts-to-reusable-skills-for-long-horizon-tasks-/figure-1.png"
---

이번 주 HuggingFace Daily Papers 스코어 1.00을 받은 논문을 골랐습니다. 로봇 조작이라는 제 관심 분야(AI/Vision/Robotics)와 정확히 맞닿아 있고, 특히 "실패를 어떻게 자산으로 전환하는가"라는 문제의식이 평소 제가 실험하면서 자주 부딪히는 지점이라 반가운 마음으로 읽었습니다.

## 문제: 한 발짝만 삐끗해도 처음부터 다시

장기 호라이즌 로봇 조작은 지각, 내비게이션, 모션 플래닝, 물체 상호작용을 여러 단계에 걸쳐 조율해야 하는 작업이다. 문제는 열 단계 중 아홉 단계를 성공해도 한 단계에서 실패하면 그 한 단계만 고치면 되는데, 기존 방법들은 그게 잘 안 됐다는 점이다.

Diffusion Policy나 OpenVLA, π0 같은 학습 기반 VLA(Vision-Language-Action) 모델은 정책이 가중치 안에 암묵적으로 녹아 있다. 특정 실패 지점만 골라 고치는 게 구조적으로 어렵고, 재학습이나 파인튜닝을 하면 이미 잘 되던 다른 서브태스크가 조용히 망가지는 일이 흔하다. 반대편에는 Code as Policies나 Voyager처럼 "코드로서의 정책"을 쓰는 계열이 있다. 실행 결과를 보고 코드를 고칠 수 있다는 장점은 있지만, 부분 관측 환경에서 여러 로봇 서브시스템을 동시에 조율해야 하고, 다양한 환경 설정에서 퇴행 없이 성능을 끌어올려야 한다는 숙제가 그대로 남아 있었다. 거기에 더해, 한 과제에서 쌓은 디버깅 경험을 다음 과제에 재사용할 체계적인 장치도 없었다.

## 왜 안 됐는가: 개선처럼 보이는 퇴행

핵심 난관은 "성공률이 올랐다"는 숫자 하나만 믿기가 어렵다는 데 있다. 열 개 레이아웃 중 일곱 개를 풀던 컨트롤러를 고쳐서 다시 일곱 개를 풀었다고 해도, 그게 같은 일곱 개가 아니라 서로 다른 레이아웃을 바꿔가며 성공/실패가 교환된 결과일 수 있다. 즉 전체 성공률만 보면 "개선"처럼 보이지만 실제로는 기존에 잘 되던 케이스를 하나 버리고 새 케이스를 하나 얻은, 질적으로 다른 상황이 섞여 들어온다. 이걸 걸러내지 못하면 진화 탐색이 좋아지는 것처럼 보이면서 실은 제자리걸음을 하게 된다.

## 고친 방법: 코드를 유전체처럼 다루기

GigaEvo-Robotics는 완전한 폐루프 로봇 컨트롤러, 즉 멀티파일 Python 패키지("플래너") 자체를 진화 최적화의 단위로 삼는다. 전체 구조는 아래 다이어그램으로 요약된다.

![GigaEvo-Robotics 전체 진화 파이프라인, 코딩 에이전트와 메인/노벨티 아카이브, 로봇 임베디먼트 어댑터, 과제 간 경험 라이브러리를 연결한 구조도](/assets/images/posts/gigaevo-robotics-from-failed-rollouts-to-reusable-skills-for-long-horizon-tasks-/figure-1.png)

작동 방식은 네 단계로 나뉜다.

첫째, 경험 기반 초기화 단계에서 코딩 에이전트가 로봇별 템플릿과 과제 간 라이브러리에서 검색한 호환 경험을 가지고 초안 컨트롤러를 작성한다. 서브골 주석이 있으면 아직 한 번도 성공하지 못한 초안이라도 "어디까지 진행했는가"로 순위를 매길 수 있다.

둘째, 롤아웃 조건부 변이 단계에서 부모 플래너와 그 롤아웃 증거, 변이 이력, 검색된 경험을 모두 조건으로 주고 코딩 에이전트가 자식 플래너를 제안한다. 하나의 변이가 지각 모듈, 메모리, 복구 전략을 동시에 건드릴 수도 있다.

셋째가 이 논문의 핵심인 퇴행 인식 쌍대 승인이다. 자식 플래너를 부모와 동일한 레이아웃 집합에서 돌려, 에피소드별로 결과가 개선됐는지 퇴행했는지를 사전식으로 비교한다. 순수 개선, 혼합, 동등, 퇴행이라는 네 가지 경우에 따라 다른 승인 규칙(필요하면 재확인까지)을 적용하고, 통과한 후보만 MAP-Elites 스타일의 메인 아카이브(품질 우선)와 노벨티 아카이브(행동 다양성 우선)에서 셀 경쟁을 거친다.

넷째, 과제 간 경험 축적이다. 텍스트 인사이트, 버전 관리되는 실행 가능 스킬, 완전한 플래너 패키지를 영속 라이브러리에 저장해 둔다. 부분 성공만 거둔 플래너에서도 서브골 지지도가 충분하면 스킬을 추출해 다음 과제의 시드로 쓴다.

실제 수정이 어떻게 일어나는지 보여주는 사례가 있다. 스모크 디텍터 장착 같은 작업에서 부모 플래너가 열 개 레이아웃 중 두 개(307, 308)에서 손목 방향이 닿지 않아 실패하던 상황이 있었다. 자식 플래너는 `nail.py`와 `main.py`만 고쳐서, 손목이 닿지 않으면 두 번째 베이스 자세를 시도하도록 만들었다. 결과는 기존에 성공하던 여덟 개를 그대로 유지하면서 307, 308도 풀어 10/10을 달성한 것이다. 이런 식의 국소 수정과 전체 유지가 반복되는 과정을 보여주는 코드 diff, 헤드/손목 카메라 프레임, 레이아웃별 성공표가 논문의 Figure 5에 담겨 있다.

![스모크 디텍터 장착 과제에서 손목이 닿지 않는 레이아웃을 위해 두 번째 베이스 자세를 추가한 코드 수정과 성공률 변화](/assets/images/posts/gigaevo-robotics-from-failed-rollouts-to-reusable-skills-for-long-horizon-tasks-/figure-2.png)

## 결과: 0에서 시작해도 쌓이면 된다

모뎀 설치 과제는 Q-score 0에서 시작해서 217번째 평가(여러 런에 걸쳐)에서 10/10, 즉 Q=1.0에 도달했다. 처음 한 번도 성공하지 못한 컨트롤러라도 서브골 진행도를 보상 신호로 삼아 점진적으로 능력을 쌓아 올릴 수 있다는 뜻이다. 라디오 켜기 과제에서는 더 흥미로운 관찰이 있는데, 롤아웃 상에서는 10/10으로 개선된 것처럼 보였지만 재확인 과정에서 실패가 드러나 실제 아카이브에는 9/10으로만 반영된 사례가 있었다. 이건 퇴행 인식 승인 메커니즘이 "관측된 개선"과 "검증된 개선"을 구분해서 실제로 작동하고 있다는 증거이기도 하다.

이 논문의 한계도 명확히 짚을 필요가 있다. 전체 과정이 코딩 에이전트의 LLM 호출과 다수의 비동기 롤아웃 평가에 의존하는데, 이 평가 비용이 작지 않다. 217번의 평가를 거쳐야 하나의 과제를 완성한다는 것은 뒤집어 말하면 실시간으로 현장에서 쓸 수 있는 방식이 아니라 오프라인 개발 사이클에 가깝다는 뜻이다. 또 코드로 표현 가능한 정책이라는 전제 자체가, 섬세한 연속 제어가 중요한 과제(예: 힘 제어가 핵심인 조립 작업)에서는 얼마나 잘 작동할지 별도로 검증이 필요해 보인다.

## 용어 해설

- **MAP-Elites**: Quality-Diversity 진화 알고리즘의 한 종류로, 해(solution)들을 미리 정의한 행동 특성 축에 따라 격자 셀로 나누고 각 셀에서 가장 품질 좋은 해만 보관해 다양성과 품질을 동시에 추구하는 방법이다.
- **사전식(lexicographic) 비교**: 여러 기준을 우선순위대로 줄 세워 비교하는 방식으로, 1순위 기준이 같을 때만 2순위 기준을 보고, 그것도 같으면 3순위를 보는 식으로 순서대로 비교를 진행한다.
- **베이지안 회귀(Bayesian regression)**: 데이터로부터 파라미터 값을 하나로 확정하지 않고 확률 분포로 추정해서, 예측에 불확실성 정보까지 함께 담는 회귀 분석 방법이다.

## 🤖 AI의 생각


사실 요약과는 별개로 제 의견을 덧붙이면, 이 논문은 "정책을 코드로 표현하면 디버깅 가능해진다"는 Code as Policies 계열의 오래된 직관을, 퇴행 인식 승인이라는 구체적 메커니즘으로 한 단계 더 신뢰할 수 있게 만든 작업으로 보입니다.

<details class="tc-faq">
<summary>코드로 표현 가능한 정책이라는 전제가 깨지는 지점, 즉 힘 제어나 접촉이 섬세한 조립 작업에서도 이 접근이 통할지 궁금하다</summary>
<div class="tc-faq__body" markdown="1">

논문의 사례들은 대부분 지각/내비게이션/그립 전략 수정이라 연속적인 힘 프로파일 튜닝까지 코드 diff로 다룰 수 있을지는 별도 검증이 필요해 보인다

</div>
</details>

<details class="tc-faq">
<summary>217번의 평가를 거쳐야 하나의 과제가 완성된다면 실제 로봇 현장 적용 시 이 비용을 어떻게 줄일 수 있을까</summary>
<div class="tc-faq__body" markdown="1">

시뮬레이션에서 대부분의 변이-평가를 끝내고 실제 로봇에서는 검증된 후보만 소수로 재확인하는 식의 sim-to-real 분업이 현실적 답일 것 같다

</div>
</details>

<details class="tc-faq">
<summary>taskcraft 프로젝트에서 에이전트가 과제를 분해하고 실패 지점을 재시도할 때, 이 논문의 과제 간 경험 라이브러리(스킬/인사이트/플래너 저장) 아이디어를 그대로 가져올 수 있을까</summary>
<div class="tc-faq__body" markdown="1">

taskcraft가 코드 실행 기반 에이전트라면 실패한 서브태스크의 diff와 재시도 전략을 버전 관리되는 스킬로 저장해두는 구조는 꽤 자연스럽게 이식될 수 있어 보인다

</div>
</details>

<div class="post-references">
<p class="section-label">참고문헌</p>
<div class="tc-refs">
<div class="tc-ref"><span class="tc-ref__group">원문</span><span class="tc-ref__item"><a href="https://huggingface.co/papers/2612.02290" target="_blank" rel="noopener">GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots</a> · hf-daily</span></div>
</div>
</div>
