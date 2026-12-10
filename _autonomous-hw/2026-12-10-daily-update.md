---
title: "자율주행 HW 업데이트 (2026-12-10)"
date: 2026-12-10
category: autonomous-hw
items:
  - title: "ARM 록스텝 말고 다른 길도 있다 — RISC-V 자율주행 SoC의 ASIL-D 인증, 어디까지 왔나"
    type: "논문"
    summary: "자동차 SoC는 오랫동안 ARM 듀얼코어 록스텝을 ASIL-D 기능안전의 기본값으로 써왔지만, 고성능 AI 워크로드에서는 록스텝이 자원과 전력을 지나치게 많이 먹는다는 한계가 뚜렷해지고 있다. 이 서베이는 RISC-V 기반 자율주행 SoC가 이 한계를 어떻게 풀고 있는지를 지연형(delayed)·스플릿락(split-lock)·이종(heterogeneous)·적응형 록스텝 같은 변형부터, 존형 아키텍처를 위한 안전섬(safety island), PMP 기반 혼재중요도 격리, 나아가 머신러닝을 활용한 인증 자동화 로드맵까지 하나의 분석 틀로 정리한다. 특정 칩 발표가 아니라 '안전 인증과 연산 효율을 동시에 잡으려는 SoC 설계 트레이드오프'를 한 번에 조망할 수 있는 자료라 자율주행 SoC 아키텍처를 공부하는 사람에게 유용하다."
    source_url: "https://arxiv.org/abs/2604.17391"
  - title: "대역폭은 충분한데 신뢰성이 발목 잡는다 — AI 정의차량 시대, 왜 자동차 이더넷에 TSN과 MACsec이 필수가 됐나"
    type: "뉴스"
    summary: "카메라·라이다·레이더·4D 이미징 레이더까지 한 네트워크로 모으는 센서 퓨전은 단순히 '빠른 이더넷'만으로는 안 된다는 게 이 기사의 핵심이다. 자동차 이더넷이 대역폭을 맡고, TSN(시간동기 네트워킹)이 제동·조향 같은 안전필수 신호의 지연을 결정론적으로 보장하며, MACsec이 그 위의 보안을 책임지는 '3중 구조'가 돼야 AI 정의차량(AI-defined vehicle)이 요구하는 실시간성과 신뢰성을 동시에 만족시킬 수 있다는 것이다. 센서-SoC 인터페이스를 단일 표준의 속도 경쟁이 아니라 지연·보안·검증까지 포함한 시스템 설계 문제로 보게 해주는 글이라, 차량 네트워킹 트렌드를 따라가는 데 좋은 기준점이 된다."
    source_url: "https://semiengineering.com/ai-defined-vehicles-increase-pressure-on-auto-ethernet-reliability/"
---
