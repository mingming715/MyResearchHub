---
title: "자율주행 SW / AI 모델 업데이트 (2026-11-29)"
date: 2026-11-29
category: autonomous-sw
items:
  - title: "텍스트형 CoT를 넘어선다 — 자율주행 VLA의 '행동에 뿌리박힌 추론'을 정리한 EMNLP 2026 서베이"
    type: "논문"
    summary: "EMNLP 2026에 채택된 'Beyond Textual Chain-of-Thought: A Survey on Action-Grounded Reasoning in Autonomous Driving'은 자율주행 VLA 모델이 단순히 텍스트로 '왜 이렇게 판단했는지'를 설명하는 수준(textual CoT)을 넘어, 실시간 행동과 직접 연결되고 안전 검증까지 가능한 '행동-근거 추론 표현(action-grounded reasoning representation)'으로 나아가야 한다는 분류체계를 제시한다. 최근 다룬 VLA 아키텍처 taxonomy 서베이(모듈형 vs 이중시스템)와는 달리, 이 논문은 '추론의 중간 표현 형식' 자체에 초점을 맞춰 설명가능성과 실시간성·안전검증 가능성 사이의 간극을 어떻게 메울지를 다룬다는 점에서, VLA 기반 주행 모델을 공부하는 사람에게 또 하나의 축을 제공한다."
    source_url: "https://arxiv.org/abs/2609.01659"
  - title: "시뮬레이션이 진짜 같은지, 사람 눈이 아니라 '스타일 거리'로 잰다 — SEDD 메트릭"
    type: "논문"
    summary: "IEEE Intelligent Vehicles Symposium(IV) 2026에 채택된 이 논문은 합성(시뮬레이션) 주행 이미지와 실제 이미지 사이의 '격차'를 기존의 무기준 이미지 품질 지표보다 사람의 지각 판단에 더 가깝게 측정하는 Style Embedding Distribution Discrepancy(SEDD) 지표를 제안한다. 자율주행 모델을 합성 데이터로 학습·검증할 때 '이 시뮬레이터가 얼마나 현실적인가'를 정량화할 표준이 마땅치 않았던 문제를 짚은 것으로, 시뮬레이션/합성 데이터 기반 학습 방법론을 공부하는 사람이라면 모델 설계보다 먼저 봐야 할 '평가 방법론' 쪽의 진전이다."
    source_url: "https://arxiv.org/abs/2510.10203"
  - title: "CVPR 2026이 보여준 방향전환 — '인식만 잘하는 모델'에서 '3D를 이해하고 행동하는 모델'로"
    type: "뉴스"
    summary: "역대 최다인 16,092편이 제출된 CVPR 2026을 돌아본 자율주행 기업 Torc의 리캡에 따르면, 올해 학회의 핵심 흐름은 멀티모달 연구가 작년 대비 주요 논문 비중을 거의 두 배로 늘린 것과, 3D/4D 재구성·월드모델·임바디드(embodied) 시스템 연구가 크게 늘어난 것이다. '인식(perception)만 잘하는 모델'에서 '완전한 3D 세계 이해와 실제 배치가 가능한 멀티모달·생성형·임바디드 시스템'으로 학계의 무게중심이 옮겨가고 있다는 진단으로, 개별 논문 하나보다 자율주행 SW 연구가 어디로 향하는지 큰 그림을 잡는 데 유용하다. 다만 Torc가 자사 트럭용 데이터셋을 함께 소개한 자사 블로그 글이라는 점은 참고할 필요가 있다."
    source_url: "https://torc.ai/cvpr-2026-recap-torc-trends-physical-multi-modal-ai-deployable-systems/"
---
