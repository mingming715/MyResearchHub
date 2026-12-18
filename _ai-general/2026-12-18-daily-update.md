---
title: "AI 전반 업데이트 (2026-12-18)"
date: 2026-12-18
category: ai-general
items:
  - title: "올해 AI 연구가 가장 높게 평가한 것 — NeurIPS 2026 Best Paper 수상작 발표"
    type: "뉴스"
    summary: "2026년 12월 8일 NeurIPS가 올해의 Best Paper 수상작을 발표했다. 메인트랙에는 기하학 기반 유사도 측정, NVIDIA의 계단식 도메인별 RL 기법 Nemotron-Cascade, 스케일에 민감한 샤터링(shattering) 이론 분석 등이 이름을 올렸고, Evaluations and Datasets 트랙 Best Paper에는 MOVEBENCH가 선정됐다. 특히 눈에 띄는 건 올해의 Sejnowski-Hinton Prize로, 재앙적 망각(catastrophic forgetting)을 완화하는 'elastic weight consolidation' 계열 연구가 선정되며 10년 넘게 인용되어 온 고전 기법이 다시 조명받았다. 개별 논문 하나의 디테일보다, 그 해 AI 연구 커뮤니티가 '무엇을 가장 중요하게 평가했는가'를 보여주는 지표라는 점에서 한 해의 연구 흐름을 조망하는 데 유용하다."
    source_url: "https://blog.neurips.cc/2026/12/08/neurips-2026-best-paper-awards/"
  - title: "정렬은 모델 전체에 퍼져 있지 않다 — 안전-결정적 파라미터를 콕 집어내는 연구"
    type: "논문"
    summary: "LLM·멀티모달 LLM 전체 파라미터 중 '안전성에만 결정적으로 기여하는' 극소수 파라미터를 식별하고 개입하는 연구다. 제안하는 Expected Safety Impact(ESI) 프레임워크는 전체 가중치의 단 1%, 그것도 100회 남짓의 반복 업데이트만으로 정렬이 풀린 모델의 공격 성공률을 절반 넘게 낮출 수 있다고 보고한다. 또한 밀집(dense) LLM에서는 안전 핵심 파라미터가 중간층의 value 투영 행렬과 MLP에 몰려 있는 반면, MoE 모델에서는 그 위치가 후반층 MLP로 옮겨간다는 아키텍처별 차이도 짚는다. '정렬이 모델 전체에 막연히 퍼져 있다'는 통념 대신 안전성이 실제로 어디에 물리적으로 위치하는지를 정량적으로 짚어낸 연구라, 해석가능성과 안전 연구 모두에 실용적 함의가 크다."
    source_url: "https://arxiv.org/abs/2612.05693"
  - title: "도구를 쓰는 법을 가르치는 세 가지 방식 — AI 에이전트 '도구 사용' 연구를 정리한 서베이"
    type: "개념정리"
    summary: "AI 에이전트의 '도구 사용(tool use)' 연구들이 과제·도구 종류·학습 설정별로 제각각 흩어져 있다는 문제의식에서 출발해, 이를 세 단계 패러다임으로 정리한 서베이다. 프롬프트만으로 돌리는 plug-and-play 단계, 지도학습으로 도구 호출 문법을 가르치는 supervised tool learning 단계, 보상 기반으로 도구 사용 정책 자체를 학습시키는 reward-driven tool policy learning 단계로 나누고, 특히 supervised 단계의 핵심 병목을 '고품질 대규모 데이터셋 구축의 어려움'으로 짚는다. 이는 최근 도구사용 연구의 무게중심이 왜 RL 쪽으로 옮겨가고 있는지를 설명해주는 배경지식이 된다. 최신 뉴스는 아니지만, 에이전트 설계를 공부하는 사람이 파편화된 연구 지형을 한눈에 정리하는 데 유용한 개념정리형 자료다."
    source_url: "https://arxiv.org/abs/2604.00835"
---
