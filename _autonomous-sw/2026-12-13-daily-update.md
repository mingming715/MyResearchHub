---
title: "자율주행 SW / AI 모델 업데이트 (2026-12-13)"
date: 2026-12-13
category: autonomous-sw
items:
  - title: "BEV 인식의 안전성 진화: SafeBEV 1.0→3.0, 단일 센서에서 다중 에이전트 협력까지"
    type: "개념정리"
    summary: "이 서베이는 자율주행 BEV 인식의 발전을 벤치마크 성능이 아니라 '안전성' 축으로 재구성한다. 차량 단일 센서(SafeBEV 1.0) → 멀티모달 퓨전(SafeBEV 2.0) → 차량-인프라 협력 인식(SafeBEV 3.0)의 3단계로 나누고, 각 단계에서 오픈셋 인식 실패, 센서 열화, 에이전트 간 통신 지연 같은 '실제 도로에서 왜 무너지는가'를 핵심 문제로 다룬다. BEVFusion·PointPillars류 알고리즘들이 애초에 어떤 실패 시나리오를 풀기 위해 설계되는지 구조적으로 이해하고 싶을 때 좋은 지도 역할을 한다."
    source_url: "https://arxiv.org/abs/2508.07560"
  - title: "오픈소스 자율주행 스택의 선택: Autoware 2.0, 규칙기반과 E2E AI를 한 아키텍처에 통합"
    type: "뉴스"
    summary: "TIER IV와 Autoware Foundation이 2026년 11월 공개한 Autoware 2.0은 기존 규칙 기반 모듈형 스택을 걷어내는 대신, 엔드투엔드 AI와 하이브리드 주행 로직을 동일 아키텍처 안에 공존시키는 'Autoware Reference Design'을 제시했다. Arm, Renesas, AWS, NVIDIA(Alpamayo 2 Edge 통합) 등과의 협력까지 겹쳐, '모듈형이냐 E2E냐'는 양자택일 논쟁과 달리 실제 양산급 오픈소스 스택이 두 패러다임을 어떻게 한 지붕 아래 공존시키려 하는지 보여주는 드문 실증 사례라서, SW 아키텍처 설계 철학을 추적하는 사람에게 참고 가치가 크다."
    source_url: "https://www.automotiveworld.com/news/tier-iv-leads-autoware-2-0-push-towards-ai-based-driving/"
  - title: "가상에서 실도로까지: 자율주행 합성데이터·디지털트윈·Sim2Real 트렌드 총정리"
    type: "논문"
    summary: "2026년 3월 공개돼 IEEE Transactions on Intelligent Transportation Systems 게재가 확정된 이 서베이는 자율주행 학습 방법론을 ①인식·플래닝용 합성데이터, ②시스템 검증용 디지털트윈 시뮬레이션, ③합성-실제 데이터 간 도메인 적응이라는 세 축으로 정리한다. 실도로 주행 데이터 수집이 안전·비용 제약에 부딪히는 상황에서 시뮬레이션 기반 학습이 왜 선택이 아니라 필수가 되어가는지, 그리고 Sim2Real 격차와 확장 가능한 안전성 검증이 왜 여전히 미해결 과제로 남는지를 한눈에 조망할 수 있다."
    source_url: "https://arxiv.org/abs/2603.17714"
  - title: "완전자율주행으로 가는 길: AI가 여는 기회와 아직 풀리지 않은 질문들"
    type: "개념정리"
    summary: "2026년 1월 IEEE Access에 게재된 이 논문은 'AI 기반 접근법이 고전적 규칙 기반 접근법보다 더 높은 자율주행 레벨에 도달할 수 있다'는 전제 아래, 완전자율주행 실현을 가로막는 기술적·안전적 한계를 정리하고 가까운 미래에 등장할 기술 방향을 전망한다. 특정 알고리즘의 성능 수치보다 'AI 기반 자율주행 SW가 앞으로 어떤 질문에 답해야 하는가'라는 상위 설계 철학을 정리한 자료로, 벤치마크 중심 뉴스에 지친 사람에게 유용한 나침반 역할을 한다."
    source_url: "https://arxiv.org/abs/2601.22927"
---
