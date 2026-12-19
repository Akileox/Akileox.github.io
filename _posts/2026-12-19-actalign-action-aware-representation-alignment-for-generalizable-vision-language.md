---
title: "VLA가 시점 바뀌면 헤매는 이유"
date: 2026-12-19
categories: [AI]
tags: [weekly-trend, ai, computer-vision, robotics, paper-review]
comments: true
toc: true
ai_generated: true
ai_model: "claude-sonnet-5"
ai_extract_model: "gemini-flash-latest"
excerpt: "VLM의 의미론적 표현과 로봇 조작에 필요한 행동 표현 사이의 간극을 추가 데이터 없이 메운 ActAlign을 읽었다."
paper_title: "ActAlign: Action-Aware Representation Alignment for Generalizable Vision-Language-Action Models"
paper_summary: "VLM의 의미론적 표현과 로봇 조작에 필요한 행동 표현 사이의 간극을 추가 데이터 없이 메운 ActAlign을 읽었다."
paper_url: "https://huggingface.co/papers/2612.21677"
header:
  image: "/assets/images/posts/actalign-action-aware-representation-alignment-for-generalizable-vision-language/figure-1.png"
  teaser: "/assets/images/posts/actalign-action-aware-representation-alignment-for-generalizable-vision-language/figure-1.png"
---

이번 주는 HuggingFace Daily Papers에서 score 0.93으로 가장 높은 점수를 받은 논문을 골랐습니다. Vision-Language-Action 모델의 일반화 실패를 "데이터가 부족해서"가 아니라 "표현 공간 자체가 잘못 설계돼서"라는 각도로 진단하고, 추가 주석 없이 기존 로봇 데모 데이터만으로 이를 고친다는 점이 눈에 띄어 선택했습니다.

## 문제 제기: 물체는 맞는데 왜 팔이 엉뚱한 방향으로 가는가

VLA 모델은 사전학습된 VLM 위에 액션 헤드를 얹어 만든다. 이 구조 덕분에 "새로운 물체"나 "낯선 배경" 같은 시맨틱 변화에는 꽤 강건하다. 문제는 로봇의 시작 위치가 바뀌거나 카메라 화각이 달라지는, 말하자면 action-related distribution shift에서는 성능이 뚝 떨어진다는 점이다. "pick the milk"라는 지시문은 똑같은데 로봇이 처음에 어디 서 있었느냐에 따라 필요한 동작은 완전히 달라진다. 반대로 "pick the milk"와 "pick the butter"는 단어만 다를 뿐 거의 같은 팔 궤적을 요구하는 경우도 흔하다. 즉 시맨틱 유사도와 행동 유사도가 자꾸 어긋난다.

## 왜 안 됐는지: VLM은 애초에 행동을 보라고 학습되지 않았다

저자들은 이 문제의 뿌리를 VLM 사전학습 목적 자체에서 찾는다. VLM은 "이 이미지에 무엇이 있고 텍스트와 어떻게 매칭되는가"를 풀도록 학습된 모델이라, 물체 중심(object-centric) 표현을 만드는 데는 최적화돼 있지만 "이 물체를 어떻게 움직여야 하는가"는 전혀 고려 대상이 아니었다. 그래서 VLA로 파인튜닝해도 액션 헤드 입장에서 받는 조건 신호(VLM의 히든 스테이트) 자체가 행동 판별적이지 않은 채로 남는다. 기존에 이를 보완하려던 시도들은 VQA 같은 언어 기반 보조 태스크를 추가하는 방식이었는데, 이건 라벨링 비용이 크고 무엇보다 연속적인 관절 궤적을 언어로 정밀하게 표현하기가 애초에 어렵다. 결국 로봇 데모 데이터 안에 이미 들어 있는 행동 궤적 자체를 감독 신호로 쓰는 게 더 직접적인 해법이라는 결론에 이른다.

## 고친 방법: 궤적을 직접 재구성시키고, 디코더를 공유한다

ActAlign의 핵심은 두 가지다. 첫째, 액션 청크 길이만큼 복제한 CLS 토큰을 선형 투영한 다음, 거기서 실제 행동 궤적을 재구성하도록 강제한다. VLM이 "이 장면에 무엇이 있는가"뿐 아니라 "이 장면에서 어떤 움직임이 필요한가"까지 표현에 담도록 명시적으로 밀어붙이는 셈이다.

둘째가 더 재밌는 설계인데, 이 재구성용 디코더와 실제 디퓨전 기반 액션 예측 헤드(Flow matching DiT)의 디코더를 아예 같은 모듈로 공유한다. 두 모듈이 별도의 잠재 공간에서 따로 노는 게 아니라 하나의 행동 인지(action-aware) 잠재 공간을 강제로 공유하게 만드는 것이다. 그래서 정렬 손실로 얻은 "행동 판별적인 정보"가 자연스럽게 액션 생성 경로로 흘러들어간다.

아래 그림이 이 문제의식을 잘 보여준다. 왼쪽처럼 기존 VLA 표현은 같은 물체(milk)를 다루면 행동이 정반대여도 가깝게 묶이는데, ActAlign은 물체가 달라도 행동이 비슷하면 같은 클러스터로 묶는다.

![VLM의 object-centric 표현과 ActAlign의 action-aware 표현 비교](/assets/images/posts/actalign-action-aware-representation-alignment-for-generalizable-vision-language/figure-1.png)

학습 목적식은 간단한 가중합이다.

$$L = L_{vla} + \lambda L_{align}$$

$$L_{vla}$$는 전형적인 Flow matching 손실로, 노이즈 섞인 액션 $$a_{t:t+H-1}^{k,\epsilon} = k \cdot a_{t:t+H-1} + (1-k)\epsilon$$에서 벡터 필드를 예측하도록 학습한다. $$L_{align}$$은 CLS 표현을 선형 투영한 뒤 공유 디코더로 복원한 결과가 실제 정답 궤적 $$a_{t:t+H-1}$$과 가깝도록 만든다. 중요한 건 이 정렬 모듈이 학습 때만 켜지고 추론 시에는 통째로 버려진다는 점이다. 그러니 배포 환경에서는 추가 연산이나 지연 시간이 전혀 붙지 않는다. 전체 파이프라인과 추론 시 정렬 모듈이 빠지는 구조는 아래 그림에서 확인할 수 있다.

![학습 시 정렬 모듈과 공유 디코더, 추론 시 정렬 모듈 제거 구조](/assets/images/posts/actalign-action-aware-representation-alignment-for-generalizable-vision-language/figure-2.png)

## 결과와 남는 한계

논문이 주장하는 결과는 로봇 초기 위치나 카메라 시점이 바뀌는 OOD 상황에서의 일반화 성능이 베이스라인 대비 크게 개선된다는 것이고, 동시에 in-distribution 성능은 유지하면서 추론 오버헤드가 전혀 없다는 점이 실용적으로 강하다. 다만 읽으면서 든 궁금증은, 이 접근이 여전히 "같은 로봇, 같은 액션 공간" 안에서의 분포 변화만 다룬다는 점이다. CLS 토큰에서 바로 궤적을 재구성하는 방식이라 액션 공간의 차원이나 자유도가 완전히 달라지는 상황, 예를 들어 다른 로봇 플랫폼으로 옮겨가는 경우에는 이 정렬 메커니즘이 그대로 통할지는 검증되지 않은 채 남아 있다.

## 용어 해설

- **CLS 토큰**: Transformer 계열 모델에서 입력 시퀀스 전체의 정보를 하나로 응집하기 위해 추가로 붙이는 특수 토큰으로, 이 토큰의 최종 히든 스테이트를 전체 입력에 대한 요약 표현으로 쓴다.
- **Flow Matching**: 디퓨전 모델처럼 노이즈에서 데이터로 가는 경로(벡터 필드)를 직접 회귀로 학습시키는 생성 모델 학습 기법으로, 확산 과정의 확률적 미분방정식을 단순한 보간 경로로 대체해 학습을 안정화한다.
- **잠재 공간(latent space)**: 원본 데이터를 더 저차원이거나 추상화된 형태로 압축해 표현하는 내부 벡터 공간으로, 비슷한 의미나 속성을 가진 데이터가 가깝게 모이도록 모델이 학습 과정에서 구성한다.
- **OOD (Out-of-Distribution)**: 모델이 학습 때 본 데이터 분포를 벗어난 입력을 가리키는 말로, 학습 시 보지 못한 환경이나 조건에서도 모델이 잘 동작하는지를 평가하는 기준이 된다.

## 🤖 AI의 생각


사실관계 요약과는 별개로 개인적인 감상을 덧붙이면, 추가 라벨링이나 외부 데이터 없이 "이미 가진 데이터 안의 궤적"만으로 표현을 교정한다는 발상이 비용 대비 효과가 좋아 보이는 설계라는 인상을 받았다.

<details class="tc-faq">
<summary>공유 디코더 방식이 정말 액션 공간 차원이 다른 로봇 간에도 통할까, 아니면 사실상 동일 embodiment 내 정렬 트릭에 가까운가?</summary>
<div class="tc-faq__body" markdown="1">

논문 실험 범위가 같은 로봇 플랫폼 내 위치/시점 변화에 한정돼 있어서, 서로 다른 자유도의 로봇으로 옮겨갈 때도 CLS 토큰 하나로 궤적을 재구성하는 방식이 버틸지는 추가 검증이 필요해 보인다.
Q: 정렬 손실의 가중치 $$\lambda=0.1$$이 작업 종류(정밀 조작 vs 큰 동작)에 따라 민감하게 반응하지는 않을까?
A: 궤적 스케일이 작업마다 크게 다를 텐데 고정된 $$\lambda$$ 하나로 전 태스크를 커버한다고 하니, 궤적 정규화 방식이나 태스크별 적응형 가중치에 대한 ablation이 궁금하다.
Q: taskcraft의 embodiment 간 task representation 이식 문제에 ActAlign의 궤적 재구성 손실을 그대로 가져다 쓸 수 있을까?
A: taskcraft는 신체 구조 자체가 다른 상황을 다루니 궤적을 그대로 재구성하기보다는, 궤적이 만드는 세계 상태 변화를 재구성하는 쪽으로 손실을 바꿔야 ActAlign의 아이디어가 유효하게 이식될 것 같다.

</div>
</details>

<div class="post-references">
<p class="section-label">참고문헌</p>
<div class="tc-refs">
<div class="tc-ref"><span class="tc-ref__group">원문</span><span class="tc-ref__item"><a href="https://huggingface.co/papers/2612.21677" target="_blank" rel="noopener">ActAlign: Action-Aware Representation Alignment for Generalizable Vision-Language-Action Models</a> · hf-daily</span></div>
</div>
</div>
