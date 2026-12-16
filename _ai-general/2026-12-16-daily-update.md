---
title: "AI 전반 업데이트 (2026-12-16)"
date: 2026-12-16
category: ai-general
items:
  - title: "OpenAI, 검증 안 된 수학 논문 12편 공개 — abc 추측·확장 리만 가설 '증명'을 Lean으로 공개 체크"
    type: "뉴스"
    summary: "OpenAI가 공개하지 않은 내부 모델이 작성한 수학 논문 12편을 GitHub 저장소에 올렸다. 초월수론 8편, 디오판토스 방정식(abc 추측 포함) 3편, 데데킨트 제타함수에 대한 확장 리만 가설 증명 1편으로 구성되며, 동료 심사는 전혀 거치지 않은 '원시 연구 데이터'라고 회사 스스로 못박았다. MIT 수학자 Andrew Sutherland가 독립적으로 돌린 Lean 형식검증에서 리만 가설 관련 파일은 모두 통과했고 Schanuel 추측 쪽 체크도 진행 중이며, 일부 abc 관련 보조 결과에서는 코드상 불일치로 실패한 부분도 보고됐다. 공교롭게도 닷새 전인 12월 7일에는 Anthropic의 수학자 Levent Alpöge가 Claude를 활용해 abc 추측 등에서 얻은 결과를 먼저 공개한 바 있어, 두 프런티어 연구소가 미검증 상태의 AI 생성 수학 증명을 경쟁적으로 쏟아내는 모습 자체가 이 분야를 공부하는 사람이라면 주목할 만한 현상이다. 증명의 최종 진위와 별개로, 형식검증(Lean)이 AI 생성 연구물의 신뢰 판정 기준으로 자리잡아가는 흐름을 보여주는 사례다."
    source_url: "https://aa.com.tr/en/artificial-intelligence/openai-publishes-12-ai-generated-manuscripts-claiming-major-mathematics-advances/4158371"
    pick: true
    pick_reason: "여러 독립 매체가 동시에 다뤘고(기준 c), 닷새 전 Anthropic의 경쟁 결과 공개와 맞물려 두 프런티어 연구소가 미검증 AI 생성 수학 증명을 쏟아내는 흐름 자체가 이 분야 공부하는 사람이 놓치면 안 되는 현상임."
  - title: "K2-Horizon, 어텐션에도 MoE를 끼얹다 — 값 투영을 통째로 라우팅하는 MoVA 아키텍처"
    type: "논문"
    summary: "MBZUAI 산하 Institute of Foundation Models가 공개한 K2-Horizon은 0.9B부터 375B까지 여섯 개 모델을 가중치·코드·학습데이터까지 전부 Apache 2.0으로 푼 완전 개방형 파운데이션 모델군이다. 그중 36B(활성 파라미터 약 4~4.6B) 모델이 쓰는 MoVA(Mixture-of-Value Attention)는 기존에 피드포워드 층에만 쓰이던 MoE 희소성을 어텐션의 값(value) 투영에 적용한다는 점이 핵심이다. 표준 어텐션의 단일 값 투영을 64개의 비선형 값 전문가 중 4개만 골라 조합하는 라우팅 함수로 바꾸면서도, 어텐션 계산 자체는 그대로 두기 때문에 FlashAttention·GQA·희소 어텐션과 그대로 호환된다. 이는 '파라미터를 어디에 희소하게 흩뿌릴 것인가'라는 질문을 FFN 바깥, 어텐션 내부까지 확장한 설계로, 더 적은 활성 파라미터로 더 큰 모델을 이기는 효율의 다음 축이 어디서 나올 수 있는지 보여주는 사례다."
    source_url: "https://arxiv.org/abs/2611.21003"
  - title: "Qwen4-35B-A3B, 로컬 GPU 한 대에 백만 토큰 멀티모달을 욱여넣다"
    type: "뉴스"
    summary: "알리바바가 Qwen4 계열의 첫 개방형 가중치 모델인 Qwen4-35B-A3B를 Apache 2.0으로 공개했다. 텍스트·이미지·비디오를 입력으로 받는 네이티브 멀티모달 MoE로, 총 35B 파라미터 중 약 3~4B만 활성화하면서도 네이티브 백만 토큰 컨텍스트를 지원한다는 점이 특징이다. 아키텍처 상으로는 Gated DeltaNet 레이어 3개와 Qwen Sparse Attention 레이어 1개를 번갈아 쌓는 하이브리드 블록을 반복하는 구조로 알려져 있는데, 이는 선형 시간 복잡도의 상태공간 계열 레이어와 희소 어텐션을 섞어 긴 컨텍스트의 메모리·연산 비용을 누르려는 최근 파운데이션 모델 아키텍처 트렌드를 잘 보여주는 사례다. 로컬 추론과 온디바이스 배포를 겨냥한 포지셔닝이라, LLM 아키텍처 진화가 '더 큰 모델'이 아니라 '더 효율적으로 긴 컨텍스트를 다루는 모델' 쪽으로도 계속 갈라지고 있음을 보여준다."
    source_url: "https://technode.com/2026/12/04/alibaba-opens-qwen4-35b-a3b-with-multimodal-input-and-million-token-context/"
---
