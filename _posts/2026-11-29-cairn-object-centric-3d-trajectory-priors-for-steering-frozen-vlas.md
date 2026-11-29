---
title: "VLA는 그대로, 경로만 바꿔준다"
date: 2026-11-29
categories: [AI]
tags: [core-paper, ai, computer-vision, robotics, paper-review]
comments: true
toc: true
ai_generated: true
ai_model: "claude-sonnet-5"
ai_extract_model: "gemini-flash-latest"
excerpt: "가중치를 전혀 건드리지 않고 물체의 3D 경로만 알려줘서 VLA 성공률을 24%에서 95%로 올린 Cairn을 살펴본다."
paper_title: "Cairn: Object-Centric 3D Trajectory Priors for Steering Frozen VLAs"
paper_summary: "가중치를 전혀 건드리지 않고 물체의 3D 경로만 알려줘서 VLA 성공률을 24%에서 95%로 올린 Cairn을 살펴본다."
paper_url: "https://arxiv.org/abs/2611.34914v1"
header:
  image: "/assets/images/posts/cairn-object-centric-3d-trajectory-priors-for-steering-frozen-vlas/figure-1.png"
  teaser: "/assets/images/posts/cairn-object-centric-3d-trajectory-priors-for-steering-frozen-vlas/figure-1.png"
---

## 이번 주 왜 이 논문인가

이번 주에는 스코어링 점수 0.33으로 선정된 arXiv 논문 Cairn을 다룹니다. 점수 자체는 그리 높지 않지만, 이 논문이 다루는 문제, 즉 "대규모로 학습한 로봇 정책이 왜 레이아웃이 조금만 바뀌어도 무너지는가"는 Imitation Learning이나 RL 수업에서 분포 밖(OOD) 일반화 문제로 배운 내용이 VLA 시대에 어떤 모습으로 다시 등장하는지를 아주 명확하게 보여줍니다. 또한 재학습 없이 테스트 시점에서만 정책을 조종한다는 아이디어가 기존 planning/trajectory optimization 개념과 어떻게 결합되는지를 보여주는 좋은 다리 역할을 하는 논문이라 이번 주 학습용으로 골랐습니다.

## VLA는 왜 레이아웃에 발이 묶이는가

Imitation Learning 수업에서 배운 걸 떠올려보자. 모방학습은 결국 시연 데이터에 들어있는 (관측, 행동) 쌍을 지도학습으로 외우는 과정이다. 그래서 학습 분포를 벗어난 상황, 즉 물체 위치가 바뀌거나 처음 보는 장애물이 생기는 상황에서는 성능이 급격히 떨어진다는 것이 고전적인 한계로 지적돼 왔다.

VLA(Vision-Language-Action model)는 이 문제를 거대한 데이터와 거대한 모델로 완화하려는 시도다. 카메라 영상과 자연어 명령을 입력으로 받아 로봇 행동을 직접 출력하는 generalist policy인데, π0.5 같은 최신 모델들은 다양한 태스크에서 "잡고 놓는" 모터 스킬 자체는 꽤 잘 일반화한다. 문제는 그 다음 단계다. 물체를 집는 것까지는 잘하는데, 그 물체를 어디로 어떻게 옮겨야 하는지는 학습 당시 봤던 공간 배치에 암묵적으로 박혀 있다. 그래서 물체 위치가 옮겨지거나, 기둥이나 벽 같은 장애물이 중간에 새로 생기면 VLA는 엉뚱한 곳에 물체를 놓거나 장애물과 그대로 충돌한다. 긴 물체를 좁은 틈으로 통과시키려면 회전까지 시켜야 하는데, 이런 경로 계획 능력 자체가 VLA 내부에 따로 존재하지 않는 것이다.

이 문제에 대한 가장 직관적인 해법은 새 레이아웃에서 다시 시연 데이터를 모아 파인튜닝하는 것이다. 하지만 레이아웃마다 로봇 시연을 새로 수집하는 비용이 크고, 파인튜닝 과정에서 기존에 잘하던 스킬을 잊어버리는 catastrophic forgetting도 흔히 일어난다. 그래서 최근에는 VLA 가중치는 그대로 둔 채 테스트 시점에만 출력을 조종하는 steering 기법들이 나왔는데(OmniGuide 등), 이쪽도 한계가 있다. 이런 방법들은 그리퍼 위치에 대한 국소적인 에너지, 예를 들어 장애물로부터 밀어내는 반발장이나 목표점으로 끌어당기는 끌개만 쓰기 때문에 전역 경로를 모르고 국소 최적점에 갇히기 쉽다. 게다가 조종 대상이 그리퍼일 뿐 물체가 아니라서, 물체를 회전시켜야 하는 상황 자체를 다루지 못한다. 요약하면 "고정된 VLA를 어떻게 조종할 것인가"는 이미 어느 정도 풀렸지만, "어디로 조종할 것인가"가 비어 있었다.

## Cairn의 해법: 경로는 따로 배우고, VLA는 안 건드린다

Cairn의 핵심 아이디어는 간단하다. VLA가 "경로"를 모른다면, 경로만 전문적으로 생성하는 작은 모델을 따로 두고 그 경로를 VLA에게 테스트 시점에 알려주면 되지 않겠냐는 것이다. 그런데 여기서 중요한 선택이 하나 있다. 이 경로를 그리퍼 기준이 아니라 "쥐고 있는 물체" 기준으로 정의했다는 점이다. 물체의 위치와 회전을 시간에 따라 나열한 궤적을 SE(3) 웨이포인트들로 표현하는데, SE(3)는 3차원 공간에서의 위치와 회전을 함께 표현하는 공간이라고 생각하면 된다. 그리퍼가 아니라 물체를 기준으로 삼았기 때문에, 긴 상자를 세워서 틈을 통과시키는 것 같은 회전 동작도 자연스럽게 표현할 수 있다.

![Cairn이 선택한 최종 경로와, steering 없는 π0.5의 실패, steering된 π0.5의 성공을 비교하는 그림](/assets/images/posts/cairn-object-centric-3d-trajectory-priors-for-steering-frozen-vlas/figure-1.png)

이 그림이 논문의 문제의식과 해법을 한 장으로 보여준다. (a)는 Cairn이 생성한 최종 경로인데, 상자가 기둥을 피해 돌아가면서 동시에 똑바로 세워지는 모습이 보인다. (b)는 조종 없이 π0.5만 썼을 때로, 로봇이 기둥에 그대로 부딪혀 상자를 떨어뜨린다. (c)는 가중치를 전혀 바꾸지 않은 동일한 π0.5가 Cairn의 경로로 조종된 경우인데, 같은 정책인데도 성공적으로 상자를 목표 위치에 놓는다. 모터 스킬은 VLA 안에 이미 있고, 비어 있던 것은 경로였다는 주장이 이 세 장면에 압축돼 있다.

이 경로 생성 모델은 rectified flow라는 생성 방식으로 학습된다. Diffusion Policy를 배웠다면 익숙할 텐데, 노이즈에서 시작해 점진적으로 깨끗한 출력(여기서는 SE(3) 웨이포인트 시퀀스)으로 바꿔나가는 과정이라고 생각하면 된다. 장면 포인트클라우드, 쥐고 있는 물체의 포인트클라우드, grasp 자세, 자연어 명령을 조건으로 받아 경로를 샘플링하는데, 특히 물체 포인트클라우드를 장면과 분리해서 별도로 인코딩한 점, 그리고 각 웨이포인트가 자기 주변의 장면 기하에만 로컬 어텐션을 거는 점이 설계상 포인트다. 웨이포인트가 샘플링 과정에서 계속 움직이기 때문에, "지금 이 위치에서 가까운 장면 구조가 뭔지"를 매번 다시 참조해야 한다는 문제를 로컬 어텐션으로 푼 것이다. 회전 손실에는 6D 회전 표현의 잘 알려진 약점, 즉 표현 공간에서의 오차가 실제 회전 거리와 정확히 일치하지 않는다는 문제를 보정하기 위해 flow 시간이 충분히 진행된 구간에서만 geodesic 거리 손실을 추가로 걸었다.

이 경로 모델을 학습시키려면 레이아웃이 다양하고 장애물이 있는 데이터가 많이 필요한데, 기존 LIBERO 시연에는 이런 다양성이 부족했다. 그래서 MimicGen 방식으로 grasp와 carry와 place를 재배치하고, 게이트나 기둥 같은 장애물 6종을 시뮬레이션에 삽입해 우회 경로를 만든 뒤, 충돌 검사와 시뮬레이션 성공 여부로 걸러낸 궤적만 학습 데이터로 채택했다. 이렇게 약 1만 6천 개의 데모와 7만 9천 개에 가까운 대안 경로를 자동으로 생성했다.

![프라이어 네트워크의 구조와, 프라이어와 π0.5가 서로를 조종하는 양방향 루프를 보여주는 그림](/assets/images/posts/cairn-object-centric-3d-trajectory-priors-for-steering-frozen-vlas/figure-2.png)

이 그림의 왼쪽(a)은 경로 생성 네트워크 내부 구조로, 장면은 Point Transformer V3로 인코딩하고 명령어는 CLIP 텍스트 인코더로, 물체는 별도 브랜치로 인코딩한 뒤 각 웨이포인트가 가까운 장면 토큰에만 어텐션을 거는 과정을 보여준다. 오른쪽(b)이 이 논문에서 가장 흥미로운 부분인데, 경로 모델과 VLA가 한 방향으로만 정보를 주는 게 아니라 서로 주고받는다. "prior's turn"에서는 π0.5가 조종되지 않은 상태로 내놓을 의도 행동을 물체 포즈로 환산한 뒤, Cairn이 샘플링한 여러 후보 경로 중 이 의도와 가장 잘 맞고 장애물과 충분히 떨어져 있는 경로를 최종 경로로 고른다. "π0.5's turn"에서는 거꾸로, π0.5가 denoising을 진행하는 매 스텝마다 현재 추정되는 물체 포즈를 Gauss-Newton 보정으로 다음 웨이포인트 쪽으로 슬쩍 끌어당긴다. 이때 VLA의 가중치는 전혀 바뀌지 않고, denoising 중간 상태에 작은 보정값만 더해지는 식이다. 둘 중 어느 쪽도 상대를 완전히 무시하지 않고 매 스텝 서로의 판단을 참고한다는 점이 기존 hierarchical VLA 구조(상위 플래너가 하위 정책에 한 번 계획을 던지고 끝나는 단방향 구조)와 다른 지점이다.

## 결과와 한계

레이아웃이 바뀌거나 장애물이 추가된 1,941개의 held-out 시나리오에서, 조종 없는 π0.5는 24.5%의 성공률에 그쳤지만 Cairn으로 조종한 동일한 π0.5는 95.1%까지 올라갔다. VLA 가중치를 한 번도 다시 학습시키지 않고 얻은 수치라는 게 핵심이다. ablation에서는 경로를 grasp 시점에 한 번 고정해두고 끝(단방향)보다, 매 denoising 스텝마다 서로 피드백을 주고받는 양방향 구조가 LIBERO-PRO 벤치마크에서 2.3점 더 나은 것으로 나타나, "서로 조종한다"는 설계가 실제로 기여하고 있음을 보여준다.

다만 한계도 분명하다. Cairn은 여전히 같은 로봇, 같은 embodiment 안에서 레이아웃 변화에 대응하는 방법이지, 전혀 다른 로봇으로 스킬을 옮기는 문제를 풀지는 않는다. 또 경로 모델 자체가 시뮬레이션에서 자동 생성한 데이터로 학습되기 때문에, 실제 장애물의 기하가 학습 때 본 6종류 장애물과 많이 다르면 경로 품질이 떨어질 가능성이 있다. 매 denoising 스텝마다 Gauss-Newton 보정을 계산해야 하므로 추론 비용도 조종 없는 경우보다는 늘어난다.

## 용어 해설

- **VLA(Vision-Language-Action model)**: 카메라 영상과 자연어 명령을 입력으로 받아 로봇의 행동을 직접 출력하도록 대규모 데이터로 학습한 generalist 정책 모델을 말한다.
- **Rectified Flow**: 노이즈 상태에서 출발해 목표 데이터 분포까지 직선에 가까운 경로를 따라 점진적으로 변환해가는 생성 모델 방식으로, Diffusion 계열과 비슷하게 노이즈 제거 과정을 통해 샘플을 만든다.
- **SE(3)**: 3차원 공간에서의 이동(위치)과 회전을 함께 표현하는 수학적 공간으로, 로봇팔이나 물체의 자세를 나타낼 때 흔히 쓰인다.
- **Gauss-Newton 보정**: 비선형 최소제곱 문제를 풀 때 쓰는 반복적 최적화 기법으로, 잔차(목표와 현재 추정치의 차이)를 줄이는 방향으로 추정치를 조금씩 업데이트한다.

## 🤖 AI의 생각


여기서부터는 사실 요약이 아니라 제 의견인데, "VLA를 재학습하지 말고 테스트 시점에 경로만 알려주자"는 설계가 생각보다 단순하면서도 효과가 크다는 점이 인상적이었다.

<details class="tc-faq">
<summary>경로 모델이 시뮬레이션에서 자동 생성한 장애물 6종으로만 학습됐는데, 실제 세계의 훨씬 다양한 장애물 형태에서도 비슷한 성능이 나올까?</summary>
<div class="tc-faq__body" markdown="1">

논문에서는 다루지 않지만, 장애물 다양성에 대한 일반화는 경로 모델의 실전 적용 가능성을 가르는 중요한 변수로 보인다.

</div>
</details>

<details class="tc-faq">
<summary>"prior's turn"과 "π0.5's turn"이 매 스텝 서로를 참고하는 구조가 두 모델의 판단이 서로 충돌할 때는 어떻게 수렴하는가?</summary>
<div class="tc-faq__body" markdown="1">

논문은 장애물 근접 경로를 기각하고 나머지의 medoid를 택하는 식으로 다수결에 가까운 안전장치를 두지만, 극단적으로 상충하는 상황에서의 행동은 더 분석해볼 여지가 있어 보인다.

</div>
</details>

<details class="tc-faq">
<summary>taskcraft가 지향하는 embodiment-agnostic task representation 관점에서 보면, Cairn의 물체 중심 SE(3) 경로는 그대로 다른 로봇에 옮겨 쓸 수 있을까?</summary>
<div class="tc-faq__body" markdown="1">

경로 자체는 embodiment와 무관한 표현이지만 Cairn은 같은 π0.5 안에서만 이를 활용하므로, 다른 embodiment의 액션 공간으로 이 경로를 번역하는 추가 레이어가 필요할 것 같다.

</div>
</details>

<div class="post-references">
<p class="section-label">참고문헌</p>
<div class="tc-refs">
<div class="tc-ref"><span class="tc-ref__group">원문</span><span class="tc-ref__item"><a href="https://arxiv.org/abs/2611.34914v1" target="_blank" rel="noopener">Cairn: Object-Centric 3D Trajectory Priors for Steering Frozen VLAs</a> · arxiv</span></div>
</div>
</div>
