---
title: "자율주행 HW 업데이트 (2026-12-04)"
date: 2026-12-04
category: autonomous-hw
items:
  - title: "표준이 진짜 호환되는지 네 회사가 한자리에서 보였다 — MIPI A-PHY, 자동차 SerDes 최초의 멀티벤더 상호운용성 시연"
    type: "뉴스"
    summary: "지금까지 차량용 카메라·디스플레이를 SoC에 붙이는 긴 거리(최대 15m) 고속 링크는 GMSL(NVIDIA/Maxim)이나 FPD-Link(TI) 같은 벤더 전용 SerDes가 장악해 왔는데, 이는 OEM이 특정 반도체 공급사에 묶이는 구조였다. MIPI A-PHY는 CSI-2/DSI-2를 투명하게 실어 나르는 로열티-프리 개방 표준으로 이 종속을 깨려는 시도이며, AutoSens USA에서 Sony Semiconductor, Southchip, Valens, Velinktech 4개사의 칩이 서로 맞물려 동작함을 보인 것은 '표준 문서는 있지만 실제로 섞어 쓸 수 있는가'라는, 개방형 하드웨어 표준이 실전에 들어가기 전 항상 걸리는 마지막 관문을 넘었다는 뜻이다. MIPI가 같은 시기에 컴플라이언스 프로그램을 가동한 것도 OEM이 '표준 준수'를 서류가 아니라 실측으로 검증할 수 있게 만드는 조치로, 중앙집중형 컴퓨팅으로 가는 차량 아키텍처에서 센서-SoC 인터페이스가 폐쇄형에서 개방형으로 넘어가는 흐름을 보여준다."
    source_url: "https://www.automotiveworld.com/news/mipi-a-phy-standard-gets-four-vendor-demo-at-autosens-usa/"
  - title: "TDA4는 32TOPS였는데 TDA5는 400에서 1200까지 — TI가 그린 '자동차 AI 컴퓨트'의 다음 세대"
    type: "뉴스"
    summary: "TI가 CES 2026에서 공개한 TDA5 패밀리는 전작 TDA4의 최고 성능 모델(32TOPS)보다 한 세대 만에 12배 이상 뛴 400~1200TOPS를 내걸면서도, 비슷한 전력 소비와 24TOPS/W 이상의 효율을 유지한다고 주장한다. 주목할 점은 성능만 올린 게 아니라는 것인데, 첫 제품인 TDA54-Q1은 최대 16개 카메라를 처리하면서도 Cortex-R52+ 코어를 락스텝(3중 페어)으로 묶어 ASIL-D 또는 ASIL-D/B 혼합 등급을 FFI(간섭으로부터의 자유)와 함께 지원하도록 설계됐다. 최근 르네사스 R-Car X5H나 NXP S32N7에서 보였던 '칩렛 기반 중앙집중 컴퓨팅 + 안전섬(safety island) 분리'라는 업계 공통 패턴을 TI도 그대로 따르면서, TDA4용 소프트웨어를 거의 재작업 없이 TDA5로 옮길 수 있다고 강조한 점은 SoC 세대교체 때마다 소프트웨어 스택을 다시 짜야 하는 자율주행 업계의 실제 고충을 정면으로 겨냥한 것이다."
    source_url: "https://eepower.com/news/texas-instruments-intros-new-soc-family-at-ces-to-scale-automotive-ai/"
---
