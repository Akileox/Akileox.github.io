---
title: "트래킹 모델, 로봇 정책이 되다"
date: 2026-12-16
categories: [AI]
tags: [weekly-trend, ai, computer-vision, robotics, paper-review]
comments: true
toc: true
ai_generated: true
ai_model: "claude-sonnet-5"
ai_extract_model: "gemini-flash-latest"
excerpt: "3D 포인트 트래커의 모션 latent를 그대로 읽어 로봇 액션까지 뽑아내는 Track Action Model을 다뤘다."
paper_title: "Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy"
paper_summary: "3D 포인트 트래커의 모션 latent를 그대로 읽어 로봇 액션까지 뽑아내는 Track Action Model을 다뤘다."
paper_url: "https://huggingface.co/papers/2612.22942"
header:
  image: "/assets/images/posts/track-action-model-repurposing-a-3d-point-tracker-as-a-generalizable-manipulatio/figure-1.png"
  teaser: "/assets/images/posts/track-action-model-repurposing-a-3d-point-tracker-as-a-generalizable-manipulatio/figure-1.png"
---

## 왜 이 논문인가

안녕하세요. 이번 주는 HuggingFace Daily Papers에서 score 1.00으로 가장 눈에 띈 논문, Track Action Model을 골랐습니다. 로봇 조작 정책을 처음부터 새로 설계하지 않고, 이미 잘 학습된 3D 포인트 트래커를 그대로 재활용해서 액션까지 뽑아낸다는 아이디어가 taskcraft에서 고민하는 "공유 표현에 embodiment별 디코더를 붙인다"는 그림과 구조적으로 겹쳐서 올해 읽은 논문 중 가장 반가웠습니다.

## 조작 정책이 일반화하지 못하는 이유

로봇 조작 정책이 처음 보는 환경과 과업에서도 동작하려면 두 가지를 동시에 해내야 한다. 관측에서 지금 과업과 관련된 요소를 알아보는 것, 그리고 그 요소를 초기 장면 배치와 목표 달성에 필요한 모션으로 연결하는 것이다. 이 연결을 배우려면 관측과 액션이 짝지어진 데이터가 많이 필요한데, 현실에서 이런 데이터를 대규모로 모으는 건 비용이 크다.

그래서 두 갈래 길이 생겼다. 하나는 Vision-Language 모델로 의미적 이해를 지원하는 방식이고, 다른 하나는 비디오 생성 모델로 미래 관측을 먼저 예측해 액션 생성을 안내하는 방식이다. 문제는 두 번째 방식이다. RGB 비디오를 예측하려면 물체 모양과 질감까지 함께 복원해야 하는데, 영상이 그럴듯해 보인다고 해서 그 밑에 깔린 기하학과 물리가 맞는다는 보장은 없다. 실제로 실행하면 손이 허공을 잡거나 물체가 찌그러지는 식의 어긋남이 생길 수 있다.

3D 포인트 궤적을 예측하는 쪽은 좀 다르다. 외형을 복원할 필요 없이 점들이 어디로 움직이는지만 보면 되니 기하학적으로 더 안전하다. 그런데 기존 포인트 트래킹 기반 방법들은 "초기 장면 기하"와 "미래 모션"의 대응관계를 모션 예측 단계까지만 쓰고, 정작 액션을 뽑아내는 출력 단계에서는 이 대응관계를 명시적으로 쓰지 않는다. 즉 모션은 기하에 잘 붙어 있는데, 액션은 그 모션으로부터 따로 떼어내서 예측하는 셈이다. 이 논문은 이 틈을 메우는 게 목표다.

## 트래커를 액션 모델로 바꾸는 법

출발점은 TrackCraft3R라는 사전학습된 비디오 Diffusion Transformer 기반 3D 트래커다. 이 모델은 초기 프레임의 잠재벡터 $$T_0$$를 모든 미래 프레임 자리에 복제해서 reference latent로 쓰고, 실제 비디오와 포인트맵으로 채운 anchor latent를 Temporal RoPE로 프레임 순서에 맞춰 정렬한 뒤, 시공간 어텐션으로 둘을 엮어 초기 장면과 미래 기하를 연결한다.

Track Action Model(TAM)은 여기서 한 가지를 바꾼다. 원래는 미래 프레임 자리에 실제 비디오가 들어가야 하는데, 로봇이 처음 보는 관측 한 장 $$(I_0, D_0)$$만 가지고 있으니 비디오가 없다. 그래서 미래 anchor latent 자리를 학습 가능한 latent $$\tilde{T}_1,\dots,\tilde{T}_K$$로 채우고, 거기에 언어 지시 $$\ell$$을 크로스어텐션으로 주입한다. 결과적으로 모델은 "지금 보이는 장면 + 이런 지시를 받으면, 미래에 어떤 모션이 일어날지"를 하나의 forward pass로 예측하게 된다.

![TAM 아키텍처: 공유 모션 latent에서 Track Head와 Action Head가 각각 출력을 뽑는 구조](/assets/images/posts/track-action-model-repurposing-a-3d-point-tracker-as-a-generalizable-manipulatio/figure-1.png)

## 공유 latent에서 트랙과 액션을 동시에 읽어내기

여기까지만 하면 그냥 모션을 잘 예측하는 모델이다. TAM의 진짜 핵심은 이 예측된 모션 latent $$\{Z_k\}$$를 두 개의 머리가 나눠 읽는다는 점이다. 하나는 track head로, 밀집한 3D 변위와 가시성을 뽑아 기존 트래커처럼 작동한다. 다른 하나는 action head로, 로봇의 TCP(Tool Center Point) 위치, 회전, 그리퍼 개폐를 뽑는다.

action head의 설계가 영리하다. 먼저 mask head가 object, destination, gripper 영역을 골라낸다(grounded point tokenizer). 그다음 선택된 각 3D 포인트마다 "현재 기하"(초기 포인트맵, TCP와의 오프셋)와 "미래 공간 정보"(해당 프레임의 모션 latent)를 묶어 point token을 만든다. 초기 로봇 상태 $$s_0$$로 조건화된 action query가 이 토큰들을 point cross-attention으로 모으고, temporal self-attention으로 전체 시퀀스 맥락까지 통합해 각 프레임의 포즈를 예측한다. 위치는 초기 포인트들의 가중평균에 예측된 오프셋을 더하는 reference-based 방식이라, 트래킹과 액션 예측이 같은 원리로 돌아간다는 점이 설계의 일관성을 만든다.

## 합성 데이터와 학습 전략

학습 데이터는 전부 시뮬레이션이다. MuJoCo와 MolmoSpaces 에셋을 써서 Franka FR3 팔과 Robotiq 그리퍼로 4만 개 에피소드, 1만 8천 장면, 407개 객체를 만들었다. 시뮬레이터 상태를 직접 읽으니 밀집 3D 트랙과 로봇 액션이 시공간적으로 완벽하게 정렬된 채로 공급된다는 게 합성 데이터의 이점이다.

![합성 데이터 생성 파이프라인: MuJoCo와 MolmoSpaces 에셋으로 구성한 조작 에피소드](/assets/images/posts/track-action-model-repurposing-a-3d-point-tracker-as-a-generalizable-manipulatio/figure-2.png)

학습 전략에서도 흥미로운 ablation이 있다. 트랙 손실을 액션 학습 단계에서 아예 빼는 Action-only, 모션을 먼저 다 학습하고 나서 트랙 손실을 끄는 2-stage, 그리고 끝까지 트랙 손실을 유지하는 Joint 세 가지를 비교했는데, Joint가 grounding과 forecasting 정확도 모두에서 가장 좋았다. 트랙 supervision이 계속 걸려 있어야 공유 latent $$\{Z_k\}$$가 "궤적 예측에도, 액션 예측에도 쓸 수 있는" 상태로 유지된다는 뜻으로 읽힌다. 손실 하나만 빼도 공유 표현의 품질이 떨어진다는 건, 역으로 이 공유 표현이 얼마나 조심스럽게 유지되어야 하는지를 보여주는 결과이기도 하다.

## 결과와 한계

제로샷 실세계 평가에서 TAM은 가림(occlusion), 방해물에 의한 grounding 혼동, 얇은 물체 조작, 붓기까지 네 가지 까다로운 스위트 전부에서 MolmoBot, NovaFlow보다 높은 점수를 받았다. 특히 grounding 스위트에서 TAM 100점 대 MolmoBot 45점이라는 격차가 크다. 합성 데이터만으로 학습했는데도 "장면을 보고 적절한 파지·배치 행동으로 연결하는" 능력이 실세계에서 흔들리지 않았다는 뜻이다.

다만 한계도 분명하다. 학습과 평가가 전부 Franka FR3 + Robotiq 그리퍼라는 단일 embodiment으로만 이뤄졌다. 공유 모션 latent를 두 개의 head가 나눠 읽는 구조 자체는 다른 로봇 형태에도 적용할 여지가 있어 보이지만, 그게 실제로 작동하는지는 이 논문에서 검증되지 않았다. 그리고 결국 track head는 embodiment와 무관한 장면 기하를, action head는 특정 로봇에 종속된 포즈를 뽑는 구조인데, 이 둘 사이의 경계가 로봇이 바뀌어도 그대로 유지될지는 또 다른 문제다.

## 용어 해설

- **Video Diffusion Transformer(Video DiT)**: 이미지나 비디오를 노이즈로부터 점진적으로 복원하도록 학습된 Transformer 기반 생성 모델. 원래는 노이즈 제거(디노이징)를 위한 구조지만, 중간 잠재벡터가 시공간 정보를 풍부하게 담고 있어 생성 외의 다른 작업에도 재활용되곤 한다.
- **Temporal RoPE(Rotary Positional Embedding)**: Transformer의 어텐션 연산에 "몇 번째 위치/프레임인지"를 회전 변환 형태로 주입하는 위치 인코딩 방식. 영상처럼 시간 축이 있는 데이터에서 프레임 순서를 모델이 인식하도록 돕는다.
- **TCP(Tool Center Point)**: 로봇 팔의 그리퍼나 엔드이펙터에서 실제로 작업이 이뤄지는 기준점. 로봇 제어에서 "로봇이 어디로 움직여야 하는가"를 표현할 때 관절 각도 대신 이 점의 위치와 자세로 명령하는 경우가 많다.
- **Grounding**: 언어 지시나 추상적 개념을 실제 관측(이미지 속 영역, 3D 좌표 등) 속 구체적 대상과 짝짓는 과정. 로봇이 "오이를 상자에 넣어라"는 문장에서 실제로 어떤 픽셀/포인트가 오이이고 상자인지 찾아내는 일이 여기 해당한다.

## 🤖 AI의 생각


사실 요약과는 별개로 느낀 점을 말하자면, 디퓨전 모델을 "생성기"가 아니라 "구조화된 표현 추출기"로 재해석하는 흐름이 이 논문에서도 다시 확인되어 반가웠다.

<details class="tc-faq">
<summary>공유 모션 latent를 두 head가 나눠 읽는 구조가 Franka FR3 외의 다른 로봇 형태, 예를 들어 양팔 로봇이나 모바일 매니퓰레이터에도 그대로 옮겨질 수 있을까</summary>
<div class="tc-faq__body" markdown="1">

track head 쪽은 embodiment와 무관하게 유지될 가능성이 높지만 action head의 point token 구성이 TCP와 그리퍼라는 특정 액추에이터 구조에 맞춰져 있어 재설계가 필요해 보인다

</div>
</details>

<details class="tc-faq">
<summary>Joint 학습에서 트랙 손실을 계속 유지해야 공유 latent 품질이 떨어지지 않는다는 결과를 taskcraft의 공유 world model 학습에도 그대로 적용할 수 있을까</summary>
<div class="tc-faq__body" markdown="1">

embodiment-agnostic한 보조 손실을 끝까지 유지하는 것이 공유 표현의 붕괴를 막는 일반적인 레시피일 수 있어 taskcraft의 멀티태스크 손실 설계에서 참고할 가치가 있다

</div>
</details>

<details class="tc-faq">
<summary>합성 데이터만으로 학습했는데 grounding 격차가 이렇게 크게 벌어진 이유가 데이터 다양성 때문인지 아키텍처 설계 때문인지 분리해서 볼 수 있을까</summary>
<div class="tc-faq__body" markdown="1">

논문의 ablation은 학습 전략 비교에 집중되어 있어 데이터 규모를 줄인 실험이 추가되면 두 요인의 기여도를 더 명확히 가를 수 있을 것 같다

</div>
</details>

<div class="post-references">
<p class="section-label">참고문헌</p>
<div class="tc-refs">
<div class="tc-ref"><span class="tc-ref__group">원문</span><span class="tc-ref__item"><a href="https://huggingface.co/papers/2612.22942" target="_blank" rel="noopener">Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy</a> · hf-daily</span></div>
</div>
</div>
