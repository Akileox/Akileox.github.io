---
title: "로봇이 31밀리초 앞을 내다보는 법"
date: 2026-12-12
categories: [AI]
tags: [weekly-trend, ai, computer-vision, robotics, paper-review]
comments: true
toc: true
ai_generated: true
ai_model: "claude-sonnet-5"
ai_extract_model: "gemini-flash-latest"
excerpt: "VLA 로봇의 추론 지연을 월드 모델이 미래 관측을 예측해 가리는 WM4VLA를 리뷰합니다."
paper_title: "Real-Time VLAs with World Model Foresight"
paper_summary: "VLA 로봇의 추론 지연을 월드 모델이 미래 관측을 예측해 가리는 WM4VLA를 리뷰합니다."
paper_url: "https://huggingface.co/papers/2612.17132"
header:
  image: "/assets/images/posts/real-time-vlas-with-world-model-foresight/figure-1.png"
  teaser: "/assets/images/posts/real-time-vlas-with-world-model-foresight/figure-1.png"
---

이번 주 논문 노트는 HuggingFace Daily Papers에서 스코어 1.00으로 선별된 "Real-Time VLAs with World Model Foresight"입니다. VLA 로봇 제어의 고질적인 병목인 추론 지연을 정면으로 다루면서, 월드 모델을 행동 생성이 아니라 "실행 시점의 관측을 미리 보여주는" 역할로 쓴다는 설계가 흥미로워서 이번 주 소재로 골랐습니다.

## 추론 지연이라는 당연한 듯 당연하지 않은 문제

VLA(Vision-Language-Action) 모델은 카메라 영상과 언어 지시를 받아 액션 청크를 생성하는데, 이 한 번의 계산에 보통 100ms 안팎이 걸린다. 문제는 그 100ms 동안 로봇이 뭘 해야 하느냐다. 가장 단순한 해법인 동기식(Synchronous) 실행은 답을 간단히 낸다. 계산이 끝날 때까지 로봇을 멈춰 세운다. 안전하지만 로봇이 중간중간 정지(Stall)하니 실시간성이라는 말 자체가 무색해진다.

그래서 실무에서는 비동기식(Asynchronous) 실행을 쓴다. 이전 청크를 실행하는 동안 다음 청크를 미리 계산해 두는 방식인데, 여기서 숨은 문제가 생긴다. 추론을 시작하는 시점에 들어온 카메라 영상은 사실 "지금"이 아니라 "지연 시간만큼 과거"의 장면이다. 컨베이어 벨트 위의 물체를 잡는 태스크를 생각해 보면, 추론이 끝나고 새 청크가 실제로 실행될 즈음엔 물체도 로봇도 이미 다른 위치에 가 있다. 결과적으로 로봇은 과거의 세상을 보고 계획한 행동을 현재의 세상에서 실행하는, 관측과 실행의 불일치(Observation-Execution Misalignment)를 떠안게 된다.

## 왜 기존 방법으로는 안 됐나

RTC나 VLASH 같은 기존 비동기 기법들은 이 간극을 메우려고 시도는 했다. 다만 접근 방식이 제한적이었다. 로봇의 고유수용감각(proprioception) 상태나 이미 확정된 액션 접두사를 미래 시점으로 전파하는 식이었는데, 정작 정책이 실제로 바라보는 카메라 영상 자체는 그대로 과거 것을 썼다. 로봇 팔의 관절 각도는 미래 예측치를 쓰면서, 눈으로 보는 장면은 여전히 과거라는 뒤틀린 조합이었던 셈이다. 물체처럼 로봇이 직접 제어하지 않는 환경 요소(컨베이어 벨트 위의 타겟 등)의 움직임은 proprioception 전파만으로는 전혀 보정되지 않는다는 게 이 논문이 짚은 핵심 허점이다.

그럼 영상 자체를 예측하면 되지 않느냐고 할 수 있는데, 여기엔 속도 문제가 가로막는다. 영상 예측을 하는 월드 모델은 보통 diffusion 기반이라 다단계 denoising을 거쳐야 하고, 그러면 영상 하나 뽑는 데 수 초가 걸린다. VLA의 추론 지연(100ms)을 가리자고 몇 초짜리 예측기를 앞단에 붙이면 배보다 배꼽이 커지는 꼴이다.

## 고친 방법: 실행 정렬 스케줄링과 초고속 월드 모델

WM4VLA가 내놓은 해법은 두 축으로 나뉜다. 하나는 파이프라인을 다시 짜는 스케줄링, 다른 하나는 그 스케줄링이 성립하려면 필수적인 월드 모델 가속이다.

![동기식·비동기식·WM4VLA 실행 방식 비교](/assets/images/posts/real-time-vlas-with-world-model-foresight/figure-1.png)

스케줄링 아이디어는 이렇다. 로봇이 이미 확정된 액션을 실행하고 있는 구간 동안, 월드 모델이 먼저 "그 액션이 끝나는 시점에 카메라가 보게 될 장면"을 예측한다. VLA는 그 예측 영상을 입력으로 받아 다음 액션 청크를 계산한다. 즉 로봇, 월드 모델, VLA가 순서대로 파이프라인을 이루면서 각자의 시간을 겹치게 쓰는 구조다.

| 실행 방식 | 로봇 동작 | 관측 기준 | 문제 |
|---|---|---|---|
| 동기식 | 추론 중 정지 | 현재 관측 | 실시간성 상실 |
| 비동기식 | 연속 실행 | 과거(stale) 관측 | 관측-실행 불일치 |
| WM4VLA | 연속 실행 | 예측된 미래 관측 | (해결 대상) |

이 스케줄링이 실제로 돌아가려면 조건이 하나 있다. 월드 모델과 VLA를 순차로 돌리는 총 시간이 로봇이 확정 액션을 실행하는 시간보다 짧아야 한다. 논문의 식으로 쓰면, 월드 모델 지연 $$\delta_{\text{WM}}$$과 VLA 지연 $$\delta_{\text{VLA}}$$을 더한 $$T_{\text{comp}}$$가 예측 지평선 시간 $$h\Delta t$$보다 길면 결국 로봇이 다시 멈춘다($$T_{\text{stall}} = [T_{\text{comp}} - h\Delta t]_+$$). 그래서 월드 모델을 얼마나 빠르게 만드느냐가 이 전체 아이디어의 성립 여부를 가른다.

여기서 저자들은 두 가지를 동시에 공략한다. 먼저 모델 구조. 중간 프레임을 하나하나 순차 롤아웃하지 않고, 요청받은 지평선 $$h$$ 시점의 프레임을 단번에 직접 예측하는 skip-dynamics 방식을 쓴다. 액션 접두사는 DiT의 Cross-Attention으로 넣고, 지평선 $$h$$는 AdaLN 경로로 넣어서 하나의 모델이 다양한 지연 시간에 대응하게 만들었다.

![실행 정렬 WM4VLA 파이프라인 타이밍 다이어그램](/assets/images/posts/real-time-vlas-with-world-model-foresight/figure-2.png)

그다음은 순전히 엔지니어링 가속이다. Classifier-Free Guidance를 제거하고, DMD2 증류로 다단계 denoising을 1-step으로 압축하고, VAE 채널을 75% 프루닝한 LightVAE를 쓰고, 그래프를 정적으로 컴파일하고, 소스 이미지만 인코딩하고 필요한 부분만 디코딩하는 식으로 가지치기를 반복했다. 이 모든 걸 합쳐서 RTX 4090 한 장에서 영상 예측 지연을 4.18초에서 31.3ms로, 133.5배 줄였다.

마지막으로 WM4VLA+라는 추가 적응 단계가 있다. 월드 모델이 아무리 잘 예측해도 실제 카메라 영상과는 미세한 도메인 갭이 남는데, VLA가 이 갭에 취약하면 예측 영상을 줘도 성능이 떨어진다. 그래서 학생 월드 모델이 만든 예측 영상을 VLA 학습 입력으로 그대로 써서 파인튜닝한다. 테스트 시점에 보게 될 입력 분포로 미리 적응시켜 두는 셈이다.

## 결과와 남는 한계

31.3ms라는 숫자 자체가 이 논문의 핵심 성과다. VLA의 추론 지연(약 100ms)에 비해 월드 모델의 추가 지연이 충분히 작아졌다는 뜻이고, 그래서 Eq. 3의 $$T_{\text{stall}}$$을 0으로 만들 수 있는 현실적인 지평선 설정이 가능해졌다. 다만 이 구조는 월드 모델이 액션 접두사와 로봇 고유수용감각 상태라는 embodiment 고유 정보에 깊게 조건화돼 있다는 뜻이기도 하다. 즉 로봇 종류나 제어 주기가 바뀌면 월드 모델을 다시 학습시켜야 할 가능성이 크고, 이는 범용성 측면에서는 비용으로 남는다. 또한 이 논문의 검증이 어떤 범위의 태스크와 환경에서 이루어졌는지, 더 빠르게 움직이는 물체나 더 복잡한 장면에서도 31.3ms라는 숫자가 유지되는지는 추가로 따져봐야 할 지점이다.

## 용어 해설

- **Classifier-Free Guidance (CFG)**: Diffusion 모델에서 조건부 생성과 무조건부 생성을 함께 계산해 그 차이를 이용해 생성 품질을 높이는 기법으로, 보통 추론 시 모델을 두 번 돌려야 해서 속도 비용이 크다.
- **AdaLN (Adaptive Layer Normalization)**: 신경망의 Layer Normalization 파라미터(스케일, 시프트)를 입력 조건(예: timestep, 클래스)에 따라 동적으로 바꾸는 방식으로, Transformer 계열 생성 모델에서 조건 정보를 주입하는 표준적인 방법 중 하나다.
- **지식 증류 (Knowledge Distillation)**: 느리고 무거운 teacher 모델의 행동을 더 작거나 더 적은 단계로 동작하는 student 모델이 모방하도록 학습시켜, 성능은 비슷하게 유지하면서 추론 속도나 크기를 줄이는 기법이다.

## 🤖 AI의 생각

제 생각에는 이 논문이 보여주는 핵심은 world model이 더 이상 먼 미래를 그럴듯하게 상상하는 느린 생성기가 아니라, 밀리초 단위로 돌아가는 제어 루프 안에 끼워 넣을 수 있는 부품이 될 수 있다는 증명 사례라는 점입니다.

<details class="tc-faq">
<summary>skip-dynamics로 중간 프레임을 건너뛰고 목표 시점을 바로 예측하는 방식이, 예측 지평선이 더 길어지거나 물체의 움직임이 더 비선형적일 때도 정확도를 유지할 수 있을까?</summary>
<div class="tc-faq__body" markdown="1">

논문에서 검증한 지평선 범위를 벗어나면 단일 모델의 AdaLN 조건화가 외삽에 약해질 가능성이 있어 보여서, 긴 지평선에서의 열화 곡선을 더 보고 싶다.

</div>
</details>

<details class="tc-faq">
<summary>WM4VLA+처럼 예측 영상으로 VLA를 재학습시키는 방식이, 월드 모델을 업그레이드할 때마다 VLA도 다시 파인튜닝해야 하는 연쇄 비용을 만들지는 않을까?</summary>
<div class="tc-faq__body" markdown="1">

두 모델이 서로의 출력 분포에 맞춰 묶이는 구조라 한쪽만 교체하기 어려워지는 유지보수 비용이 실제 배포에서는 꽤 클 수 있다고 본다.

</div>
</details>

<details class="tc-faq">
<summary>taskcraft가 추구하는 embodiment-agnostic latent world model 표현에 이 논문의 skip-dynamics와 horizon conditioning을 가져다 쓴다면, 액션 접두사 대신 무엇으로 조건화해야 비슷한 속도 이점을 유지할 수 있을까?</summary>
<div class="tc-faq__body" markdown="1">

embodiment 독립적인 "상태 변화의 의도" 같은 추상 표현으로 조건화를 바꿔야 할 텐데, 그 표현이 이 논문의 액션 접두사만큼 구체적이고 빠르게 처리될 수 있을지가 관건이라고 생각한다.

</div>
</details>

<div class="post-references">
<p class="section-label">참고문헌</p>
<div class="tc-refs">
<div class="tc-ref"><span class="tc-ref__group">원문</span><span class="tc-ref__item"><a href="https://huggingface.co/papers/2612.17132" target="_blank" rel="noopener">Real-Time VLAs with World Model Foresight</a> · hf-daily</span></div>
</div>
</div>
