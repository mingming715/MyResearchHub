---
title: "자율주행 안전·규제 업데이트 (2026-12-12)"
date: 2026-12-12
category: safety-regulation
items:
  - title: "AI 자율성 안전사례, '완벽한 증명'이 아니라 '성찰적 프로세스'로 가야 한다"
    type: "논문"
    summary: "York대 Assuring Autonomy 센터의 Simon Burton 교수 등이 2026 Safety-Critical Systems Symposium(SSS26)에서 발표한 논문. AI 기반 자율주행 시스템은 환경·시스템 복잡성 때문에 안전주장(assurance argument)에 불확실성이 '구조적으로' 남을 수밖에 없다고 전제하고, 기존 안전사례(safety case) 방법론을 확장해 지속적으로 재검토·갱신하는 '성찰적(reflective) 어슈어런스' 프로세스를 제안한다. 자율주행을 예시로 들지만 해상 선박·산업용 로봇 등 다른 AI 자율 시스템에도 동일 원칙이 적용된다고 주장한다. '안전을 한 번에 증명'하는 기존 ISO 26262식 사고와 달리, AI 시스템은 배치 이후에도 지속 감시·갱신이 필요하다는 점을 규제 논의(UN R185의 '배치 후 지속 성능 모니터링' 요구 등)와 연결해 이해하면 좋다."
    source_url: "https://eprints.whiterose.ac.uk/id/eprint/238701/1/Burton_-_SSS_26_Burton_Camera_Ready.pdf"
  - title: "'AI 가속기는 원래 ASIL-D와 같이 설계되지 않았다' — 자동차 반도체 업계의 솔직한 고백"
    type: "개념정리"
    summary: "반도체 IP 업체 Arteris의 분석 글은 자동차 AI 반도체 업계의 핵심 딜레마를 짚는다. ISO 26262 ASIL-D는 결정론적이고 예측 가능한 고장 모드를 전제로 만들어진 표준인데, AI 추론 엔진은 본질적으로 확률적(probabilistic)이어서 이 틀에 맞지 않는다는 것이다. 그 결과 현재 업계 관행은 AI 가속기 자체를 최고 안전등급(ASIL-D) 경계 밖에 두고, 별도의 '안전 섬(safety island)'이 AI 출력을 사후 검증하는 구조를 취한다. 즉 'AI를 ASIL-D로 인증'하는 보편적 모델은 아직 없고, 우회적으로 감시·검증 레이어를 덧붙이는 임시방편이 업계 표준처럼 자리잡았다는 점이 핵심이다. ISO/PAS 8800이 이 공백을 메우려는 시도로 이해하면, SOTIF·어슈어런스 케이스 논의가 왜 HW 설계에도 영향을 주는지 연결된다."
    source_url: "https://www.arteris.com/blog/achieving-asil-compliance-in-automotive-ai-systems/"
  - title: "AV 테스트, '커버리지만 채우면 안전하다'는 가정이 틀렸다"
    type: "논문"
    summary: "자율주행 테스트에서 흔히 쓰는 커버리지 기준(도로 구조, 장애물 분포 등을 얼마나 다뤘는지)은 암묵적으로 '결정론적 제어 정책'을 가정한다. 즉 어떤 상태에서 기동(maneuver)을 통과하면 그 중간 상태 전부에서도 통과한다고 전제하는데, 실제 학습 기반 컨트롤러는 이 전제가 깨진다. 저자들(formal verification 분야의 대표 학자 Joseph Sifakis 등 포함)은 기존 ADS 테스트 방법론이 파편화되어 있고 '무엇이 정말 중요한 테스트인지'에 대한 합의된 기술적 평가 기준이 없다고 지적하며, 투명하고 객관적이며 재현 가능한 테스트 기준을 요구한다. SW 검증 방법론의 근본 가정을 재검토하는 논문으로, V&V 표준화 논의의 기초 자료로 가치가 있다."
    source_url: "https://arxiv.org/abs/2507.13661"
  - title: "르네사스, ISSCC 2026서 ASIL-D 칩렛 SoC 공개 — 'AI 처리와 기능안전은 왜 같은 칩에서 충돌하는가'"
    type: "뉴스"
    summary: "르네사스가 ISSCC 2026에서 차량용 멀티도메인 ECU를 위한 SoC 기술 3종을 발표했다. 핵심은 ① 칩렛(chiplet) 구성에서도 ASIL-D를 지원하는 독자 아키텍처(UCIe 다이-투-다이 링크), ② NPU 성능을 끌어올리면서도 자동차급 품질을 유지하기 위해 클럭 생성기를 서브모듈 단위로 분할한 3nm AI SoC, ③ 독립 전원 스위치를 가진 듀얼코어 lock-step 기반 전력 제어다. AI 연산(NPU)이 커질수록 타이밍·전력 안정성이 깨지기 쉬운데, 이를 ASIL-D 요구 수준(하드웨어 랜덤 고장률 등)에 맞추기 위해 하드웨어 아키텍처 자체를 분할·이중화하는 구체적 설계 해법을 보여준다. SW 표준(SOTIF, ISO/PAS 8800) 논의가 많았던 최근 흐름 대비, 'AI 추론을 실제로 ASIL-D 칩에 넣으려면 무엇을 바꿔야 하는가'라는 HW 제약 쪽 드문 사례다. (수치는 업체 발표 기준이며 제3자 검증은 아님)"
    source_url: "https://www.businesswire.com/news/home/20260218380401/en/Renesas-Develops-SoC-Technologies-for-Automotive-Multi-Domain-ECUs-Essential-for-the-SDV-Era"
---
