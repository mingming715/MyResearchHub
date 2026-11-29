---
title: "자율주행 HW 업데이트 (2026-11-29)"
date: 2026-11-29
category: autonomous-hw
items:
  - title: "같은 다이 안에서도 안전 경계를 긋는다 — 르네사스 R-Car X5H가 UCIe 칩렛에 ASIL-D를 입힌 법"
    type: "뉴스"
    summary: "르네사스가 ISSCC 2026에서 발표한 R-Car X5H(3nm, 멀티도메인 차량용 SoC)는 표준 UCIe 다이-투-다이 인터커넥트 위에 자체 RegionID 태깅을 얹어, 서로 다른 안전·보안 도메인의 다이를 한 패키지에 묶으면서도 ASIL-D 수준의 '간섭으로부터의 자유(Freedom from Interference)'를 보장한다. 표준 UCIe 자체는 다이 간에 RegionID를 전달할 방법이 없어 이를 물리 주소 공간에 매핑해 해결했고, 51.2GB/s 링크 속도와 IR드롭 13% 감소 등 수치도 함께 공개됐다. 자율주행 SoC가 '하나의 거대 칩'에서 '안전 등급이 분리된 칩렛들의 조합'으로 넘어가는 과도기에, 칩렛 경계를 넘는 안전 인증을 실제로 어떻게 설계하는지 보여주는 구체적 사례라는 점에서 SoC 설계 트레이드오프를 공부하는 사람에게 유의미하다."
    source_url: "https://www.renesas.com/en/about/newsroom/renesas-develops-soc-technologies-automotive-multi-domain-ecus-essential-sdv-era"
    pick: true
    pick_reason: "자동차 SoC가 단일 다이에서 칩렛 조합으로 바뀌는 흐름 속에서, 서로 다른 안전 등급의 다이를 어떻게 하나의 ASIL-D 패키지로 인증하는지를 보여준 구체적 사례다. S&P Global AutoTechInsight·EE Times Japan·Jon Peddie Research·EEJournal 등 여러 독립 매체가 함께 다뤄, 칩렛 기반 차량 SoC 설계가 업계 전반에서 현실적인 방향으로 자리잡고 있음을 보여준다 (근거: c)."
  - title: "배선을 줄이는 게 아니라 아키텍처를 바꾼다 — GM이 설명하는 '이더넷 백본'이 중앙집중형 차량 컴퓨팅을 가능케 하는 법"
    type: "개념정리"
    summary: "GM 엔지니어링 블로그가 정리한 글은 차량용 이더넷이 2004년부터 존재했지만 왜 최근에야 실제 아키텍처의 기반이 됐는지를 설명한다. 핵심은 '분산형 Zonal(구역별 로컬 컴퓨트가 I/O를 처리)'과 '중앙집중형(구역이 I/O만 모아 중앙 컴퓨트로 보냄)' 설계의 차이이며, 자율주행 센서 데이터량이 커지면서 멀티기가비트 이더넷이 각 구역의 카메라·센서 데이터를 중앙 컴퓨트로 모으는 백본 역할을 맡게 됐다는 것이다. IEEE 802.1AS(시간동기화)와 802.1AE MACsec(암호화)가 왜 필요한지도 함께 설명해, CAN/LIN에서 이더넷 기반 제노럴 아키텍처로 넘어가는 배경을 이해하는 데 좋은 입문 자료다."
    source_url: "https://news.gm.com/home.detail.html/Pages/news/us/en/engineering/2026/jul/0722-ethernet-backbone-reshapes-vehicle-architecture.html"
---
