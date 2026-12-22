---
title: "사전학습 모델은 무엇으로 평가해야 하는가: NLL/BPB, 벤치마크, 그리고 에이전트 역량"
date: 2026-12-23 00:15:00 +0900
permalink: /notes/pretraining-evaluation-bpb-and-agentic-capability/
description: "NLL/BPB는 기존 벤치마크를 대체할 수 있을까? 30B급 공개 모델 19개 검증 결과와 함께, 사전학습 단계에서 기초 역량과 에이전트 역량을 계층적으로 평가하는 전략을 정리한다."
categories:
  - LLM
tags:
  - Pretraining
  - Evaluation
  - BPB
  - Agentic
---
## Introduction

최근 프론티어 모델 개발에서 사전학습 모델을 평가할 때 NLL(negative log-likelihood)이나 퍼플렉시티(PPL), BPB(bits per byte) 같은 손실 기반 지표를 전면에 내세우는 사례가 늘고 있다.

OpenAI의 수석 과학자 Jakub Pachocki는 GPT‑3.5 이후 모델들의 [로그 퍼플렉시티(log PPL) 추이](https://openai.com/index/perplexity-and-intelligence/)를 공개하며, 로그 퍼플렉시티가 낮아지는 과정에서 이전에는 보이지 않던 능력이 발현되었다고 설명했다. Microsoft는 [MAI-Thinking-1 기술 보고서](https://microsoft.ai/pdf/mai-thinking-1.pdf#page=11)에서 NLL을 주요 판단 기준으로 삼았고, Moonshot AI는 [Kimi K3 기술 보고서](https://arxiv.org/html/2607.24653v2#S3.SS2)에서 NLL을 기준으로 학습 효율을 비교했다. Thinking Machines Lab 역시 [Inkling 2 Small](https://thinkingmachines.ai/news/inkling-2-small/)에서 비공개 코드 데이터셋의 NLL을 BPB로 환산해 모델을 비교했으며, Prime Intellect의 Elie Bakouch는 여러 모델의 NLL을 비교하는 [Pre-training Index](https://eliebak.com/pretraining-index)를 공개했다.

그렇다면 실무에서 사전학습 모델을 평가할 때 **NLL/BPB는 MMLU 같은 기존 벤치마크를 대체할 수 있을까?** 나아가 최종 목표가 **AI 에이전트**라면, 사전학습 단계에서 에이전트 역량은 어떻게 가늠해야 할까?

공개 모델 19개를 대상으로 한 검증과 최근 프론티어 모델 사례를 종합하면 결론은 세 가지로 정리된다.

1. **기초 역량의 변화는 여전히 벤치마크로 판단하는 것이 적절하다.** 모델 크기를 통제하면 대부분의 변형 NLL/BPB 지표는 벤치마크 순위를 일관되게 따라가지 못했다.
2. **오염을 차단한 BPB는 벤치마크 대체재가 아니라, 모델의 전반적 잠재력(raw intelligence)을 가늠하는 보완 지표로 쓴다.**
3. **에이전트 역량은 기초 역량 지표만으로 포착되지 않는다.** 주요 분기점에는 **Light SFT 프로브**를 게이트로 두고, 상시 추적에는 **정적 에이전트 벤치마크**와 **행동 토큰 선별 PPL/BPB**를 계층적으로 조합하는 전략이 현실적이다.

---

## 배경: 사전학습 모델에서 무엇을 평가하는가

최종적으로 만들고 싶은 것은 사람의 업무를 대신할 수 있는 AI 에이전트다. 업무 수행 역량 자체를 직접 관찰할 수는 없지만, 모델에 과제를 주고 그 결과를 채점할 수는 있다. [AI Measurement Science](https://aimsbook.org/)에서는 이렇게 눈에 보이지 않는 역량을 **구성개념(construct)**, 그 역량을 가늠하는 데 쓰는 점수를 **관측 지표(observable measure)**라고 한다. 범용 에이전트 역량(General Agentic Capability)을 construct로 두고, 종합 지표나 에이전트 벤치마크 점수를 observable measure로 볼 수 있다.


문제는 **사전학습(base) 모델에서는 에이전트 벤치마크를 직접 측정할 수 없다**는 점이다. 현대 LLM은 더 좋은 일반화와 데이터 효율을 위해 사전학습에서는 표현(representation)을 학습하고, SFT·RL 단계에서 실질적인 instruction following과 에이전트 역량을 학습한다. 따라서 관례적으로는 지식, 코딩, 추론, 이해 같은 **기초 역량(Foundational Capabilities)**을 MMLU, GSM8K 같은 벤치마크로 확인하고, 이 점수가 높으면 사후학습을 거쳐 높은 에이전트 성능의 바탕이 될 것이라고 기대해 왔다.


---

## 1. 기초 역량의 측정값으로서의 NLL/BPB

### 벤치마크 대신 NLL: MAI vs Mistral·Qwen

기존 벤치마크는 답변 형식(format)에 매우 민감하다. 수학 벤치마크 MATH에서는 정답을 `\boxed{}`로 감싸지 않으면 채점에서 누락될 수 있고, 코딩 벤치마크 MBPP에서는 공통 프롬프트(`\n`)와 문제 설명(`\r\n`)의 줄바꿈 차이만으로도 응답이 흔들린다. MMLU를 비롯한 객관식 벤치마크 역시 모델이 객관식 답변 형식을 일반화했다는 전제를 깔고 있다.

Microsoft AI(MAI)는 이런 형식 노이즈에서 비롯되는 잘못된 해석을 피하기 위해 벤치마크 대신 NLL을 채택했다. 대학원 수준 STEM, 고급 수학 풀이, 비공개 코드와 PR, 사람과 AI의 코딩 세션 등으로 평가 데이터를 구성하고, 코딩·STEM·수학·일반 지식·다국어의 다섯 영역에 가중치를 주어 하나의 점수로 비교한다([MAI-Thinking-1 기술 보고서 §2.3](https://microsoft.ai/pdf/mai-thinking-1.pdf#page=9)).


NLL은 연속적인 지표이기 때문에 정답 여부만 채점하는 방식보다 확률 변화에 대한 민감도가 높다는 장점도 있다. 정답 확률이 20%에서 35%로 올라도 오답이면 벤치마크 점수는 그대로지만, NLL은 확률이 오른 만큼 낮아진다. 벤치마크에서는 갑자기 나타나는 창발(emergence)처럼 보이는 현상도 NLL에서는 점진적 변화로 관측된다([Schaeffer et al., 2023](https://proceedings.neurips.cc/paper_files/paper/2023/hash/adc98a266f45005c403b8311ca7e8bd7-Abstract-Conference.html)).

하지만 반대로 **NLL만 보고 의사결정하면 위험하다**는 실증 사례도 뚜렷하다.

- **Qwen3.8-Next (2026-08):** loss 차이는 `0.002`에 불과한데 벤치마크 차이는 약 2점이 벌어졌다. 아키텍처 설계 시 loss와 벤치마크가 서로 어긋나는 현상을 확인하고 두 지표를 함께 보는 관행을 강화했다([arXiv:2608.30320](https://arxiv.org/abs/2608.30320)).
- **Mistral Large 4 (2026-11):** KV 캐시를 압축한 구조가 perplexity와 지식 벤치마크에서는 문제없어 보였지만, SFT 뒤 SWE-bench 성능이 20%p 넘게 떨어져 결국 학습 후반부 대부분을 다시 수행해야 했다.
- **Nexus (ByteDance Seed, Tsinghua):** 옵티마이저만 바꿔도 사전학습 loss는 동일한데 하위(downstream) 성능이 크게 달라졌다([arXiv:2604.09258](https://arxiv.org/abs/2604.09258)).

### 실험: 공개 모델 19개로 검증한 NLL vs 벤치마크

그렇다면 실제로 NLL 계열 지표가 기초 역량 벤치마크를 대신할 수 있을까? 기초 역량을 재는 두 지표가 모두 타당하다면, **모델 크기(파라미터 수)를 통제하더라도** 두 지표는 일정 수준 이상으로 함께 움직여야 한다.

이를 확인하기 위해 아키텍처와 학습 데이터가 다른 **30B급 공개 모델 19개**를 대상으로, 로그 총 파라미터 수를 통제한 상태에서 최신 웹 문서로 오염을 차단한 [Uncheatable Eval](https://arxiv.org/abs/2609.27510)과 질문·풀이 형식을 NLL로 바꾼 변형 지표들([SuperValid](https://arxiv.org/abs/2605.28179), [retrieved](https://arxiv.org/abs/2605.28179), [freeform MMLU](https://huggingface.co/datasets/DatologyAI/mmlu-freeform-rewrites), `blankfill`)이 실제 벤치마크 순위를 얼마나 따라가는지 검증했다.

![30B급 공개 모델 19개 편상관](/assets/img/posts/pretraining-evaluation-bpb-and-agentic-capability/crossmodel30_scatter_1.png)
*그림 1. 30B급 공개 모델 19개에서 로그 총 파라미터 수를 통제한 뒤, MMLU(비STEM)와 각 NLL/BPB 후보 지표 간의 편상관.*

결과는 명확했다.

- **대부분의 변형 NLL 지표는 모델 크기 이상의 변별력을 보여주지 못했다.** MMLU 비STEM 기준으로 모델 크기를 통제했을 때 뚜렷한 상관을 유지한 것은 `Uncheatable 평균(0.71)`뿐이었다. 벤치마크 형식을 모사한 `SuperValid(0.34)`, `Uncheatable 위키백과(0.34)`, `retrieved(0.18)`, `freeform MMLU(0.47)`, `blankfill(0.27)` 모두 유의한 상관을 보이지 못했다. 30B급 안에서도 로그 총 파라미터 수만으로 `0.68`의 상관이 나오는 점을 감안하면, 변형 NLL 지표로 모델 간 우열을 가리기는 어렵다. 이는 사전학습 손실 같은 중간 지표를 거치는 것보다 학습 연산량(FLOPs·파라미터·토큰 수)만으로 하위 벤치마크 점수를 직접 예측하는 편이 더 안정적이라는 Apple의 연구([Krajewski et al., arXiv:2512.08894](https://arxiv.org/abs/2512.08894))와도 맥이 닿는다.
- **유일하게 유의했던 `Uncheatable 평균`도 영역이 제한적이었다.** ARC, GSM8K, HellaSwag와 지식 4종 묶음(MMLU 비STEM·TriviaQA·SimpleQA·FACTS)까지 넓혀 검증해도 통계적으로 유의하게 남은 지표는 `Uncheatable 평균` 하나뿐이었다(`p=0.011`, 나머지 후보는 모두 `p ≥ 0.147`). 그마저도 지식·이해 영역(MMLU 전체 `0.74`, ARC `0.63`)만 크기와 무관하게 따라갈 뿐, 수학(GSM8K `0.43`)과는 약하고 상식 문장 완성(HellaSwag `0.02`)과는 거의 무관했다.

결론적으로 **기초 역량의 변화는 벤치마크로 판단하는 것이 적절하다.**

### OpenAI의 관점: 대체재가 아니라 '잠재력'의 보완 지표

MAI가 벤치마크의 대체재로 NLL을 썼다면, OpenAI는 퍼플렉시티를 **사전학습 모델의 전반적인 잠재력(raw intelligence)**을 가늠하는 별도의 척도로 해석했다([OpenAI, *Perplexity and Intelligence*](https://openai.com/index/perplexity-and-intelligence/)). 앞선 `구성개념–관측 지표` 틀로 보면 벤치마크와 NLL은 경쟁하는 대체 관계가 아니라 **서로 다른 대상을 재는 보완 관계**다.


다만 BPB를 잠재력 추적용 보조 지표로 쓰려면 **평가 데이터가 학습에 섞이지 않았다(오염 차단)**는 전제가 반드시 지켜져야 한다. 정적인 공개 웹 스냅샷은 시간이 지날수록 오염 가능성이 커지므로, 최신 문서를 정기 갱신하는 **Uncheatable Eval / Pre-training Index**나 외부에 공개된 적이 없는 **비공개 코드베이스**를 활용하는 방식이 현실적이다.

---

## 2. 사전학습 단계에서 에이전트 역량은 어떻게 잴 것인가

### 왜 기초 역량 지표만으로는 부족한가

기초 역량 벤치마크와 오염 없는 BPB가 좋으면, 사후학습(SFT·RL) 이후의 에이전트 성능도 따라 올라갈까? 최근 사례들은 그렇지 않음을 보여준다. 앞서 본 Mistral Large 4의 KV 캐시 압축 실패뿐 아니라, NVIDIA 역시 Nemotron 3 Ultra에서 정적 벤치마크만 보던 관행에서 벗어나 Nemotron 3.5에서는 에이전트 중간학습과 별도의 평가 프로토콜을 도입했다([Singhal et al., 2026](https://arxiv.org/abs/2610.22019)).

기초 역량 지표가 에이전트 성능을 놓치는 이유는 두 가지다.

1. **데이터 분포의 차이:** 다중 턴 장기 에이전트에 필요한 패턴(상태 파악, 도구 호출, 오류 로그 기반 계획 수정, 수십 턴에 걸친 상태 유지)은 일반 웹 문서나 정적 코드 파일에 거의 등장하지 않는다.
2. **실패 양상의 차이:** NLL은 teacher forcing으로 매 단계 정답 접두부를 고정해 주므로, 여러 턴에 걸쳐 상태가 표류(drift)하거나 작은 실수가 누적되는 문제를 포착하지 못한다. 단발성 코딩 벤치마크도 마찬가지다. 실제로 공개 base 모델과 사후학습 모델 10쌍을 비교한 연구에서는 base 모델의 HumanEval 점수와 사후학습 모델의 SWE-bench Verified `pass@1` 사이의 순위 상관이 `-0.394`까지 떨어지기도 했다([Yu et al., 2026](https://arxiv.org/abs/2610.10478)).

그렇다고 기반 모델에 SWE-bench 같은 end-to-end 에이전트 벤치마크를 바로 돌리면 도구 호출 하네스를 다루지 못해 `pass@K`가 거의 0에 머문다. 결국 기존 평가는 **기반 모델에서 돌리기에는 너무 어렵거나, 사후학습 에이전트 성능을 예측하기에는 거리가 먼** 양극단에 놓여 있다.


### 비용과 타당도에 따른 3축 평가 전략

현시점에서 단일 지표로 에이전트 잠재력을 완벽히 포착하는 해법은 없다. **타당도가 가장 확실한 기준점(Light SFT)**과 **비용이 낮은 보조 지표(정적 벤치마크 + 행동 토큰 PPL/BPB)**를 계층적으로 조합하는 전략이 현실적이다.


| 평가 축 | 대표 지표 / 방식 | 측정 비용 | 후학습 타당도 | 적합한 용도 |
| --- | --- | --- | --- | --- |
| **정적 에이전트 벤치마크** | `RepoBench`, `CRUXEval-O`, `APTBench`, `Patch MCQ`, `RuDE` | 낮음 | 중간 (불안정 사례 존재) | 학습 중 상시 모니터링 |
| **행동 토큰 선별 PPL/BPB** | `AgenticPPL`, `Decisive-Action BPB` | 낮음 | 중상 (행동 토큰 선별 시) | 학습 중 상시 추적, 미세 변화 비교 |
| **경량 SFT 프로브** | 고정 짧은 SFT + 다중 하네스 SWE/Terminal 평가 | 높음 | 높음 | 아키텍처·중간학습 레시피 등 주요 분기점 게이트 |

#### 1) 주요 분기점 게이트: Light SFT 프로브

현재 가장 타당도가 높은 방법은 **평가 대상 체크포인트에 동일하고 짧은 SFT를 적용한 뒤 실제 에이전트 환경에서 해결률을 직접 재는 것**이다. 최소한의 형식 학습만 거쳐도 실제 도구 호출과 다중 턴 상호작용을 열어놓고 평가할 수 있다.

관건은 비용을 감당할 수 있는 적정 학습량이다. Nemotron 3.5는 Full SFT(100B 토큰) 대신 약 1/3 예산인 **33B 토큰**의 고정 SFT 후 SWE-bench·Terminal-Bench 등을 평가했고([Singhal et al., 2026](https://arxiv.org/abs/2610.22019)), Mistral Large 4 역시 중간 체크포인트에 짧은 SFT 쿨다운을 붙여 KV 캐시 압축의 에이전트 성능 저하를 조기에 잡아냈다. 비용이 크므로 매 스텝 상시 추적용이 아니라, **아키텍처 변경이나 중간학습 데이터 혼합 결정 같은 되돌리기 어려운 분기점의 게이트**로 쓰는 것이 맞다.

#### 2) 상시 추적 보조 지표: 정적 벤치마크 + 행동 토큰 PPL/BPB

주요 분기점 사이에서는 비용이 낮은 두 갈래의 지표를 함께 모니터링한다.

- **정적 벤치마크 (Static Benchmarks):** 컨테이너 실행 없이 에이전트의 세부 역량을 분해해 측정한다.
  - **RepoBench:** 저장소 내 교차 파일 문맥을 보고 다음 코드를 완성하는 평가. 공개 모델 10쌍에서 후학습 SWE-bench Verified와 `ρ = 0.830`을 기록했다([Yu et al., 2026](https://arxiv.org/abs/2610.10478)).
  - **CRUXEval-O:** 짧은 파이썬 함수의 실행 출력을 예측해 코드 실행 추론 능력을 측정한다.
  - **APTBench:** 다중 턴 에이전트 궤적을 계획·도구 사용·오류 처리 등의 정적 형식으로 변환해 측정한다([Qin et al., 2025](https://arxiv.org/abs/2510.24397)).
  - **Patch MCQ:** 검증기를 통과한 황금 패치와 기각된 대안 패치 중 정답을 고르는 평가(`ρ = 0.867 ~ 0.903`, [Yu et al., 2026](https://arxiv.org/abs/2610.10478)).
  - **RuDE:** 의료·법률·금융 등 비코딩 지식 업무에서 복잡한 루브릭 준수 여부를 판별한다.
- **행동 토큰 선별 PPL / BPB:** 단일 forward pass로 연속적인 신호를 얻되, **궤적 전체가 아니라 행동 토큰만 선별**하는 것이 핵심이다.
  - **AgenticPPL:** Terminal-Bench 2.1에서 궤적 전체 PPL은 환경 출력(observation) 노이즈 때문에 역상관(`ρ = -0.29`)을 보였지만, command 토큰만 선별하자 held-out 모델에서도 `ρ = 0.733 ~ 0.788`의 양의 상관을 회복했다([Chai, 2026](https://wenhaochai.com/blogs/agentic-ppl.html)).
  - **Decisive-Action BPB:** 성공 에이전트 궤적에서 테스트가 실패에서 통과로 처음 바뀌는 '결정적 단계'의 행동 토큰에 대한 BPB로, 후학습 SWE-bench Verified와 `ρ = 0.915 ~ 0.964`의 높은 순위 일치를 보였다([Yu et al., 2026](https://arxiv.org/abs/2610.10478)).

다만 위 상관계수들은 대부분 사후학습 레시피가 서로 다른 공개 모델들을 비교한 결과이므로, 순수 사전학습 지표의 예측력으로 과신해서는 안 된다. 정적 벤치마크는 다중 턴 상호작용이 빠지고, PPL 계열 역시 teacher forcing 기반이라 오류 누적이나 RL 이후의 성능 상승을 직접 포착하지 못한다.

### 남아 있는 빈틈

에이전트 사전학습 평가는 아직 초기 단계이며 두 가지 큰 과제가 남아 있다.

- **코딩 도메인 편중:** 현재 지표와 근거 대부분이 SWE-bench·Terminal-Bench 등 소프트웨어 공학 영역에 쏠려 있다. 심층 검색이나 복합 오피스 업무 같은 비코딩 에이전트 영역(예: MiniMax가 [TheAgentCompany](https://arxiv.org/abs/2412.14161) 궤적의 32K PPL을 추적하는 시도)으로 대리 지표를 넓혀야 한다.
- **통제된 검증:** [OlmPool](https://olmpool.com/)처럼 사전학습 변수를 분리하고 동일한 사후학습 레시피로 통제해 예측력을 검증한 연구는 아직 드물다. 실무에서는 공개 모델 쌍으로 후보 지표를 1차 필터링한 뒤, 주요 분기점에 쌓이는 동일 Light SFT 결과와 대조하며 지표의 타당도를 계속 검증해 나가야 한다.

---

## 결론: 사전학습 평가 체계 요약

정리하면, 사전학습·중간학습 단계의 평가는 단일 만능 지표를 찾기보다 **역할이 다른 세 층위를 조합**하는 방향이 가장 견고하다.

1. **기초 역량은 벤치마크로, 잠재력(raw intelligence)은 오염 없는 BPB로 본다.** BPB는 벤치마크 대체재가 아니라 `Uncheatable Eval`이나 비공개 코드베이스처럼 오염이 차단된 보완 지표로 유지한다.
2. **에이전트 역량의 주요 분기점 의사결정은 통제된 Light SFT 프로브로 한다.** 아키텍처 변경이나 중간학습 데이터 혼합처럼 되돌리기 어려운 결정 앞에서는 짧은 SFT 뒤 실제 에이전트 해결률로 최종 검증한다.
3. **상시 추적에는 정적 에이전트 벤치마크와 행동 토큰 선별 PPL/BPB를 병행한다.** 그리고 분기점마다 쌓이는 Light SFT 결과를 기준선 삼아 보조 지표의 타당도를 지속적으로 걸러내고 비코딩 영역으로 확장한다.
