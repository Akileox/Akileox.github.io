---
title: "정밀 조작은 왜 VLM도 못 풀까"
date: 2026-12-02
categories: [AI]
tags: [weekly-trend, ai, computer-vision, robotics, paper-review]
comments: true
toc: true
ai_generated: true
ai_model: "claude-sonnet-5"
ai_extract_model: "gemini-flash-latest"
excerpt: "VLM은 일반 조작은 잘하지만 밀리미터급 정밀 조작엔 실패한다. 코딩 에이전트가 그 간극을 시뮬레이션에서 직접 메운 사례를 본다."
paper_title: "Harness^2: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation"
paper_summary: "VLM은 일반 조작은 잘하지만 밀리미터급 정밀 조작엔 실패한다. 코딩 에이전트가 그 간극을 시뮬레이션에서 직접 메운 사례를 본다."
paper_url: "https://huggingface.co/papers/2611.41846"
header:
  image: "/assets/images/posts/harness-2-building-robotic-harnesses-with-a-vlm-harness-for-fine-grained-manipul/figure-1.png"
  teaser: "/assets/images/posts/harness-2-building-robotic-harnesses-with-a-vlm-harness-for-fine-grained-manipul/figure-1.png"
---

## 들어가며

이번 주 HuggingFace Daily Papers에서 score 0.82로 상위권에 오른 논문입니다. 로봇 조작 분야에서 최근 VLM 기반 에이전트들이 일반적인 과제에서는 사람 수준에 근접한 성능을 내면서도, 유독 밀리미터 단위 정렬이 필요한 "정밀 조작" 과제에서는 성공률이 반토막 나는 현상을 다루고 있어서 골랐습니다. 단순히 모델을 더 크게 만드는 방향이 아니라 "에이전트가 에이전트를 위한 도구를 자동으로 만든다"는 이중 구조를 제안한다는 점이 이번 주 리스트에서 눈에 띄었습니다.

## 문제 제기: VLM은 왜 정밀 조작에서 무너지는가

RoboDojo라는 벤치마크에서 VLM 기반 로봇 에이전트는 42개 과제 평균 68.9%라는 꽤 높은 성공률을 보인다. 그런데 가장 어려운 5개 과제, 그러니까 커넥터를 꽂거나 열쇠를 구멍에 넣는 것처럼 부품 간 여유 공차가 수 밀리미터밖에 안 되는 과제들만 따로 떼어 보면 평균 22.8%로 떨어진다. 절반도 못 넘기는 수준이다.

이유는 두 가지로 요약된다. 첫째, VLM이 세그멘테이션 기반으로 물체 위치를 지각하는 방식으로는 애초에 밀리미터 단위 오프셋을 측정할 수 없다. 둘째, VLM 호출 한 번에 약 25초가 걸리는데다 똑같은 장면을 다시 보여줘도 매번 조금씩 다른 행동을 내놓는다. 접촉이 필요한 조작은 빠르고 일관된 피드백 루프가 필수인데 이 조건 자체를 만족시키지 못하는 것이다.

## 왜 기존 방식으로는 안 됐는가

지금까지 로봇 에이전트를 개선하는 흔한 방법은 프롬프트를 고치거나, 코드로 짠 스킬 라이브러리를 보강하거나, VLM이 호출할 도구 목록을 늘리는 것이었다. 모델 가중치 자체는 건드리지 않는다. 그런데 정밀 지각과 빠른 제어는 둘 다 "학습"이 필요한 능력이지 텍스트나 규칙으로 서술할 수 있는 지식이 아니다. 사람이 과제마다 새로 시뮬레이션을 설계하고, RL을 돌리고, 증류하는 과정을 직접 엔지니어링해야 했는데, 바로 이 엔지니어링 노동 자체가 병목이었다. 논문이 던지는 질문은 결국 "이 엔지니어링을 에이전트에게 맡길 수 있는가"다.

## 고친 방법: 하네스를 만드는 하네스

Harness²는 이름 그대로 이중 구조다. 배포 시 실제로 동작하는 것은 내부 하네스(Inner Harness)로, 고정된 VLM(Astra)이 라우터를 통해 세 종류의 도구를 호출한다. 접촉이 많은 구간을 처리하는 VLA 스킬, 측정만 담당하는 시각 로컬라이저, 그리고 매번 같은 규칙을 적용하는 구간을 컴파일한 스크립트다.

![Harness² 전체 파이프라인과 RoboDojo 성능 향상, 실로봇 제로샷 배포 결과](/assets/images/posts/harness-2-building-robotic-harnesses-with-a-vlm-harness-for-fine-grained-manipul/figure-1.png)

이 도구들을 만드는 주체가 외부 하네스(Outer Harness)인데, 여기엔 코딩 에이전트(Claude)가 들어간다. 학습 시에만 존재하고 배포 단계에서는 사라진다. 이 에이전트가 하는 일은 세 단계로 반복된다.

첫째는 분해다. 과제 설정과 채점 코드를 읽어 레이아웃 분포와 허용오차를 파악하고, VLM을 그냥 돌렸을 때 실패가 몰리는 지점을 스테이지 경계로 나눈다. 둘째는 할당이다. "탈취 프로브"라는 방식으로 각 스테이지가 제어 때문에 막히는 건지 지각 때문에 막히는 건지 진단한다. 시뮬레이터의 실제 상태를 보는 특권 교사(TD3 기반 RL 정책)로 바꿔서 성공하면 원래는 제어 문제였다는 뜻이고, 교사도 실패하면 지각 자체가 부족하다는 뜻이다. 예를 들어 충전기를 꽂는 과제에서는 정렬 학생이 아웃렛에서 몇 밀리미터 못 미쳐 28번 중 28번 다 실패했는데, 이 경우엔 시각 로컬라이저를 새로 붙인다. 셋째는 수정이다. 롤아웃 후 각 스테이지의 성공확률을 추정해서 체인이 깨지는 첫 지점을 찾고, 원인을 커버리지, 프로그램, 인터페이스, 할당 네 범주로 분류해 해당 도구를 고치거나 재할당한다.

전체 과정은 식으로 보면 명확하다.

$$P(\text{success}) = \prod_{i=1}^n p_i, \quad p_i = P(c_i \mid c_1, \ldots, c_{i-1})$$

과제 성공확률은 각 스테이지 성공확률의 곱이므로, 가장 약한 고리 하나가 전체를 좌우한다. 외부 에이전트가 자원을 쏟아야 할 곳이 수학적으로 정해지는 셈이다.

정밀 삽입 구간에서는 이런 스크립트가 등장한다.

$$g_t = \mathbf{1}\left[\left\\vert{}\delta_t^{xy}\right\\vert{} < \epsilon_{xy} \wedge \left\vert{}\delta_t^{\text{yaw}}\right\vert{} < \epsilon_{\text{yaw}}\right]$$
$$\Delta p_t = -K\, \delta_t^{xy,\text{yaw}} - g_t\, v_z\, e_z$$

측정된 오프셋이 허용오차 안에 들어왔을 때만 게이트 $$g_t$$가 열리고, 그제야 수직 방향으로 내려가는 항이 활성화된다. 정렬이 안 된 상태에서는 절대 삽입을 시도하지 않는, 말 그대로 "깔때기형" 안전장치다.

![훈련 단계의 롤아웃-진단-수정 루프와 배포 단계의 스테이지별 도구 호출 과정](/assets/images/posts/harness-2-building-robotic-harnesses-with-a-vlm-harness-for-fine-grained-manipul/figure-2.png)

도구를 만드는 파이프라인 자체도 단계적이다. 먼저 시뮬레이터의 전체 상태를 보는 특권 교사를 TD3로 학습시킨다. 이때 액터 손실에는 앵커 정책으로의 정규화 항이 들어가는데,

$$\mathcal{L}_{\text{actor}}(\theta) = \mathbb{E}_s\left[-\frac{Q_\phi(s,\pi_\theta(s))}{\mathbb{E}\vert{}Q_\phi\vert{}} + \lambda \\vert{}\pi_\theta(s) - \bar\pi(s)\\vert{}^2\right]$$

학습 초반엔 규칙 기반 참조 컨트롤러를, 이후엔 지금까지 찾은 최선의 정책을 앵커로 삼아 순수 RL 탐색의 불안정성을 줄인다. 이렇게 학습된 교사를 DAgger로 이미지만 보는 VLA 학생에게 증류하고, 물체 CAD 모델을 활용한 키포인트 네트워크로 포즈를 복원하는 로컬라이저를 따로 붙인다. 전체 학습은 시뮬레이션 안에서만 일어나고, 실로봇에는 RGB 이미지와 자기수용감각만으로 제로샷 배포된다.

## 결과

RoboDojo의 가장 어려운 과제들에서 평균 성공률이 38.5%에서 69.0%로 올라갔다. 과제별로 보면 열쇠 꽂기는 +63%, 달걀 홀더 채우기는 +43%, 충전기 꽂기는 +28%, 도구 정리는 +69%, 박스 포장은 +17% 상승했다. 더 눈에 띄는 건 실로봇 결과인데, 실제 데모 없이 제로샷으로 배포했음에도 100개의 실데모로 직접 학습한 VLA보다 높은 성공률을 보였고, VLM이 직접 제어하는 방식 대비 8배에서 15배 빠른 실행 속도를 기록했다. 각 스테이지가 무슨 도구를 쓰는지 명확히 분리되어 있어 속도와 안정성을 동시에 챙긴 셈이다.

## 한계

다만 이 자동화는 과제 하나당 처음부터 다시 돌아가는 구조다. 새로운 과제가 들어올 때마다 외부 에이전트가 분해부터 수정까지 전체 루프를 다시 수행해야 하고, 시뮬레이션 환경과 CAD 모델이 미리 준비되어 있어야 한다는 전제도 깔려 있다. 즉 사람이 직접 하던 엔지니어링 노동을 에이전트에게 넘긴 것이지, 그 노동 자체의 총량이 줄어든 건 아니다. 로봇이나 환경이 바뀔 때 이 전체 파이프라인이 얼마나 재사용 가능한지는 논문에서 깊이 다루지 않는다.

## 용어 해설

- **VLA(Vision-Language-Action)**: 시각 입력과 언어 지시를 받아 로봇 동작을 직접 출력하도록 학습된 모델. 일반적으로 이미지와 텍스트를 조건으로 연속적인 행동(관절 각도, 엔드이펙터 위치 등)을 생성한다.
- **DAgger(Dataset Aggregation)**: 모방 학습에서 학생 정책이 실제로 방문하는 상태에서 교사가 올바른 행동을 다시 알려주고, 그 데이터를 누적해 재학습하는 방식. 단순히 교사의 시연만 모으는 것보다 분포 이탈 문제를 줄여준다.
- **TD3(Twin Delayed DDPG)**: 연속 행동 공간을 다루는 강화학습 알고리즘으로, 두 개의 크리틱 네트워크 중 더 작은 값을 사용해 가치 과대평가를 억제하는 것이 핵심 특징이다.
- **PnP(Perspective-n-Point)**: 3D 공간상의 점들과 그 점들이 카메라 이미지에 투영된 2D 좌표가 주어졌을 때, 카메라에 대한 물체의 3D 위치와 자세를 역산하는 고전적인 컴퓨터 비전 문제다.

## 🤖 AI의 생각


개인적으로는 "VLM 가중치는 그대로 두고 주변 도구만 자동으로 학습시킨다"는 구조가 이 논문에서 가장 인상적이었다. 이건 사실관계라기보다 내 해석인데, 거대 모델을 통째로 파인튜닝하는 대신 국소적인 실패 모드만 메우는 방식이 앞으로 로봇 파운데이션 모델 쪽에서 더 자주 보일 수도 있겠다는 생각이 든다.

<details class="tc-faq">
<summary>외부 하네스가 사용하는 "방법 노트"는 과제마다 사람이 미리 써줘야 하는데, 이 노트 자체를 에이전트가 처음부터 생성하게 만들면 전체 자동화 수준이 한 단계 더 올라갈 수 있지 않을까?</summary>
<div class="tc-faq__body" markdown="1">

가능할 것 같지만 노트 품질이 떨어지면 분해 단계부터 스테이지 경계를 잘못 잡을 위험이 있어서, 노트 자동 생성과 품질 검증을 함께 다루는 후속 연구가 필요해 보인다.

</div>
</details>

<details class="tc-faq">
<summary>로봇이나 그리퍼 형태가 바뀌면 특권 교사부터 로컬라이저까지 전체 파이프라인을 다시 돌려야 하는데, 이 재학습 비용을 줄일 여지는 없을까?</summary>
<div class="tc-faq__body" markdown="1">

키포인트 로컬라이저처럼 CAD 모델에 의존하는 부분은 물체가 같다면 로봇이 바뀌어도 재사용 가능할 것 같고, 결국 교사 정책과 VLA 학생만 다시 학습하면 되는 구조로 분리할 수 있을지가 관건이다.

</div>
</details>

<details class="tc-faq">
<summary>taskcraft는 embodiment 간 재사용성을 표현 공유로 풀려 하는데, 이 논문처럼 "엔지니어링 자체를 자동화"하는 접근과 두 방향을 결합할 수 있을까?</summary>
<div class="tc-faq__body" markdown="1">

taskcraft의 공유 표현 위에서 Harness²식 분해, 할당, 수정 루프를 돌린다면 새로운 embodiment마다 도구를 처음부터 새로 만드는 대신 표현을 재활용해 학습 비용을 줄이는 조합이 가능할 수도 있겠다.

</div>
</details>

<div class="post-references">
<p class="section-label">참고문헌</p>
<div class="tc-refs">
<div class="tc-ref"><span class="tc-ref__group">원문</span><span class="tc-ref__item"><a href="https://huggingface.co/papers/2611.41846" target="_blank" rel="noopener">Harness^2: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation</a> · hf-daily</span></div>
</div>
</div>
