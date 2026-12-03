---
title: "자율주행 SW / AI 모델 업데이트 (2026-12-03)"
date: 2026-12-03
category: autonomous-sw
items:
  - title: "매 스텝 과거를 다시 그리지 않는다 — AR-WAM이 월드모델 추론을 '증분 갱신'으로 바꾼 법"
    type: "논문"
    summary: "Toyota Motor North America R&D가 낸 이 논문은 기존 world-action model들이 매 스텝마다 과거 비디오를 전부 다시 인코딩하고 미래 영상을 재생성하는 비효율을 짚는다. AR-WAM은 causal video backbone으로 시각적 컨텍스트를 증분적으로만 갱신해 과거 연산을 재사용하고, 관측된 움직임에 조건화된 미래 feature를 단 한 번의 forward pass로 뽑아 궤적 생성에 쓴다. 이후 강화학습으로 주행 reward에 맞춰 정책을 직접 최적화해, 전면 카메라 1대만으로 NAVSIM-v1에서 SFT 91.5 PDMS를 RL 이후 94.0 PDMS까지 끌어올렸다고 보고한다. 월드모델 설계에서 '추론 효율 vs 표현력'을 어떻게 절충하는지 보여주는 사례다."
    source_url: "https://arxiv.org/pdf/2611.21851"
  - title: "느리게 이해하고 빠르게 반응한다 — SWIFT가 모듈형과 엔드투엔드 사이에 다리를 놓은 법"
    type: "논문"
    summary: "느린 GPU에서는 Video Diffusion Transformer가 서라운드뷰 히스토리를 스트리밍해 예측적 월드 컨텍스트를 구축하고, 가벼운 'freshness carrier'가 매 스텝 최신 카메라 이미지를 key/value bank로 인코딩한다. 빠른 GPU의 Action DiT는 이 최신 시각 정보와 가장 최근 완료된 월드 컨텍스트를 함께 써서 행동을 생성한다. '느린 세계 이해'와 '빠른 실시간 반응'을 분리하면서도 둘 사이의 신선도 격차를 메우는 게 핵심 아이디어로, 모듈형(분리)과 엔드투엔드(통합) 논쟁에 대한 절충안으로 읽힌다. open-loop NAVSIM 94.2 PDMS를 198.4ms에, closed-loop Bench2Drive 80.30 Driving Score를 109.9ms에 달성했다고 보고한다."
    source_url: "https://arxiv.org/pdf/2611.23813"
  - title: "카메라 1대, 50ms — BADAS-3.0이 '더 크고 많은 센서'라는 전제에 반기를 든 법"
    type: "논문"
    summary: "Empiric Earth의 이 논문은 10억 파라미터급 비디오 인코더와 4개의 작은 출력 헤드만으로, 전방 카메라 1대·2초 영상에서 현재 속도·주행 경로·충돌 위험 점수·6.4초 미래 후보 경로 6개를 50ms 이내에 뽑아낸다. 저자들은 자신들이 학습하지 않은 카메라 리그에서도, 6개 카메라를 쓰고 100배 느린 34B 파라미터 VLA보다 다섯 궤적 벤치마크에서 minADE6가 44% 낮다고 보고한다(단, 같은 리그에서는 성능이 비슷했다고 솔직히 밝혀 일반화 능력이 핵심 주장임을 드러낸다). 대시캠 충돌·급정거 데이터와 Euro NCAP 시나리오로 만든 오픈루프 안전성 벤치마크도 더해, '거대 VLA 대 경량 특화 모델' 아키텍처 논쟁에 실증 데이터를 보탠다."
    source_url: "https://arxiv.org/pdf/2611.26294"
  - title: "데이터는 양이 아니라 '누구에게 쓰이는가'다 — PAD가 플래너별로 다르게 값을 매기는 법"
    type: "논문"
    summary: "'자율주행 학습 데이터는 많을수록 좋다'는 통념에 반기를 든 논문이다. 핵심 주장은 어떤 주행 시연의 가치가 데이터 자체의 속성이 아니라 '그 데이터를 학습하는 특정 플래너에게 얼마나 유용한가'에 달려 있다는 것 — 같은 데이터가 플래너 A에는 도움이 되고 플래너 B에는 중복이거나 해로울 수 있다. scene-level calibration 피드백과 projected policy gradient, 로컬 학습 곡면의 정규화된 근사를 결합해 영향력 기반 가치를 계산하며, DiffusionDrive에 적용했을 때 real-only 학습보다 NavTest +3.5, NavHard +5.0 EPDMS 향상을 보고한다. '합성 데이터로 양을 늘리기'가 아니라 '어떤 데이터를 누구에게 줄지'를 고민하게 만드는 신선한 관점이다."
    source_url: "https://arxiv.org/pdf/2611.25604"
  - title: "차·보트·드론·로봇이 가중치를 공유한다 — XPeng이 그린 '하나의 월드모델' 구상"
    type: "뉴스"
    summary: "XPeng이 2026년 11월 공개한 'Turing World Model' 패밀리는 자동차·보트·드론·단일/듀얼암 로봇·휴머노이드 등 6종의 서로 다른 머신을 '하나의 동일한 가중치'로 다룬다고 주장한다. 인식·시뮬레이션·행동을 embodiment별로 따로 만드는 대신, 클라우드의 공유 teacher 모델이 6종 머신에서 배운 지식을 각 기기에 맞는 경량 student 모델로 distillation해서 탑재하는 '범용 월드모델 → 온디바이스 특화 모델' 구조다. 자율주행 쪽은 NAVSIM v2 semi-closed-loop 벤치마크에서 1위라고 자체 발표했지만, 기술보고서는 아직 공개되지 않아 독립 검증은 더 필요하다. 월드모델을 '차량용'으로 한정하지 않고 범용 물리 AI로 확장하려는 시도의 한 사례다."
    source_url: "https://www.xpeng.com/pressroom/news/01a20bcf44b3a1e838d68a02a2110153"
---
