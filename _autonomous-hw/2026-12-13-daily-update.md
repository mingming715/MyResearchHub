---
title: "자율주행 HW 업데이트 (2026-12-13)"
date: 2026-12-13
category: autonomous-hw
items:
  - title: "레이더 신호처리, 엣지에서 중앙으로 — 인피니언 CTRX8188F 양산 돌입"
    type: "뉴스"
    summary: "인피니언이 8Tx8Rx 77GHz 레이더 트랜시버 CTRX8188F의 양산을 시작했다. 기존 레이더는 센서 모듈마다 자체 MCU에서 신호처리를 끝내고 포인트클라우드만 중앙 ECU로 보내는 '엣지(edge)' 구조였는데, 이 칩은 raw ADC 데이터를 그대로 중앙 컴퓨터로 스트리밍하는 '중앙집중형(centralized)' 구조를 지원하며 32Tx32Rx 이상으로 캐스케이딩도 가능하다고 인피니언은 설명한다. 센서단은 단순한 RF 송수신만 맡고 무거운 연산은 중앙 컴퓨트가 떠안는 쪽으로, 레이더 HW 아키텍처가 카메라·라이다처럼 'raw 데이터 중앙처리' 패러다임으로 수렴하고 있음을 보여주는 사례이며, 센서-SoC 인터페이스 대역폭 요구치가 계속 치솟는 이유를 이해하는 데 도움이 된다. 다만 400m 탐지거리 등 성능 수치는 아직 실차 검증 전 벤더 주장이라는 점은 유의해야 한다."
    source_url: "https://www.automotiveworld.com/news/infineons-ctrx8188f-enables-centralised-radar-for-adas/"
  - title: "로보센스, 단일 광학 경로로 2160채널 SPAD-SoC 라이다 칩 공개"
    type: "뉴스"
    summary: "로보센스가 'EOCENE' SPAD-SoC 아키텍처 기반의 Phoenix/Peacock 칩셋을 공개했다. 경쟁사들이 여러 개의 작은 다이를 클러스터링하거나 캐스케이딩해 채널 수를 늘리는 것과 달리, 이 칩은 단일 광학 경로(single optical path) 설계로 2160빔까지 스케일링해 2160×1900 해상도의 '이미지급' 근적외선 출력을 낸다고 주장한다. 라이다가 희소한 포인트클라우드 대신 카메라에 가까운 고해상도 깊이 이미지를 직접 뽑아내는 방향으로 가는 흐름, 그리고 그것을 모놀리식 단일 칩으로 구현하려는 설계 경쟁 구도를 보여주는 사례다. 2026년 내 완성차 탑재가 예정돼 있다고 밝혔으나 독립적인 성능 검증 데이터는 아직 공개되지 않았다."
    source_url: "https://cnevpost.com/2026/04/23/robosense-releases-image-grade-spad-soc-platform-lidar-competition-heats-up/"
  - title: "멀티칩렛 NPU, 자율주행 인식 파이프라인에 어떤 트레이드오프를 남기나"
    type: "논문"
    summary: "이 논문은 테슬라 FSD류의 인식 파이프라인을 기준 워크로드로 삼아, 하나의 거대한 단일 NPU 대신 여러 개의 작은 가속기 칩렛(chiplet)을 엮어 쓰는 설계를 모델링한다. 칩렛 개수·인터커넥트 토폴로지·이기종 구성을 변수로 두고 하드웨어 활용률, 에너지 소모, 파이프라이닝 지연 사이의 트레이드오프를 정량적으로 분석하고, 이를 완화하는 스케줄링 기법도 함께 제안한다. '칩렛으로 쪼개면 수율과 비용은 좋아지는데 지연과 결정성(determinism)은 어떻게 나빠지는가'라는, 최근 자율주행 SoC 업계가 UCIe 기반 칩렛 아키텍처로 몰려가면서 실제로 맞닥뜨리는 질문을 다루고 있어 참고할 만하다."
    source_url: "https://arxiv.org/abs/2411.16007"
  - title: "소니, 직렬화 칩 없이 MIPI A-PHY를 내장한 차량용 이미지센서 IMX828 출시"
    type: "뉴스"
    summary: "소니가 MIPI A-PHY 송신단을 센서 다이에 직접 내장한, 업계 최초의 차량용 CMOS 이미지센서 IMX828을 발표했다. 기존에는 카메라 모듈마다 별도의 직렬화(SerDes) 칩을 붙여야 했는데, 이를 없애면서 모듈 기판 면적을 약 20% 줄이고 BOM 비용도 수 달러 절감할 수 있다고 소니는 설명한다. A-PHY의 비대칭(asymmetric) 설계 철학대로 센서 쪽 송신단은 가볍게 두고 무거운 신호처리는 반대편 디시리얼라이저(ECU 측)가 맡기 때문에, 규격을 만족하는 디시리얼라이저라면 제조사와 무관하게 연결된다. 표준 인터페이스가 '상호운용성'을 넘어 '부품 통합'까지 밀고 들어가는 사례로, 센서-SoC 인터페이스가 디스크리트 부품 체계에서 점점 사라지는 방향을 잘 보여준다."
    source_url: "https://www.automotiveworld.com/news/sony-launches-first-automotive-image-sensor-with-a-phy/"
---
