---
title: "자율주행 HW 업데이트 (2026-12-20)"
date: 2026-12-20
category: autonomous-hw
items:
  - title: "GM, 차량 전기전자 아키텍처를 '이더넷 백본'으로 통째로 갈아엎다 — TSN이 푸는 결정적 지연시간 문제"
    type: "뉴스"
    summary: "GM이 도메인형 배선 대신 자동차용 이더넷을 백본으로 삼는 존형(zonal) 아키텍처로 전환하면서, TSN(Time-Sensitive Networking)으로 패킷의 지연·지터를 묶어 마치 전용 점대점 배선처럼 동작하게 만든다는 설계 의도를 공개했다. 센서·컴퓨트가 늘어나는 SDV(소프트웨어 정의 차량)에서 공유 네트워크가 실시간성을 어떻게 보장하는지 보여주는 사례로, 자동차용 이더넷이 '더 빠른 버스'가 아니라 구조 자체를 바꾸는 이유를 이해하는 데 좋은 참고가 된다."
    source_url: "https://news.gm.com/home.detail.html/Pages/news/us/en/engineering/2026/jul/0722-ethernet-backbone-reshapes-vehicle-architecture.html"
  - title: "안전 섬(Safety Island)이란 무엇인가 — Arm Cortex-R82AE와 Zena CSS로 보는 SoC 안전인증 분리 설계"
    type: "개념정리"
    summary: "Arm의 Zena 자동차 컴퓨트 서브시스템은 메인 애플리케이션 프로세서와 별도로 락스텝 Cortex-R82AE 클러스터를 '안전 섬'으로 두어 클럭·전압·리셋 관리와 고장 감지·대응을 전담시킨다. 메인 SoC가 고성능·고집적을 추구할수록 ASIL-D 인증을 통째로 받기 어려워지는데, 안전 섬 분리는 '빠르지만 검증이 어려운 영역'과 '느리지만 결정적으로 검증 가능한 영역'을 물리적으로 나눠 인증 부담을 국소화하는 전략이다. NPU 가속기 자체는 이 안전 섬의 감시 대상이지 안전 섬에 포함되지 않는다는 점이 SoC/NPU 설계의 핵심 트레이드오프를 보여준다."
    source_url: "https://developer.arm.com/community/arm-community-blogs/b/automotive-blog/posts/functional-safety-compute"
  - title: "카메라·라이다·레이더 융합, 결국 '어떤 하드웨어가 받쳐주느냐'의 문제다 — 멀티모달 센서 퓨전 리뷰"
    type: "논문"
    summary: "이 리뷰 논문은 자율주행 차량의 멀티모달 센서 퓨전을 다루면서, 알고리즘뿐 아니라 실시간·저전력 제약을 만족시키기 위한 전용 하드웨어 가속기와 이기종(heterogeneous) 자동차 SoC 설계까지 함께 조망한다. 센서 퓨전 연구가 점점 '어떤 모델을 쓰느냐'에서 '그 모델을 어떤 실리콘 위에서 어떻게 돌리느냐'로 무게중심이 옮겨가고 있음을 보여주는 자료로, HW 설계자 입장에서 SW 트렌드와 HW 제약이 맞물리는 지점을 이해하는 데 도움이 된다."
    source_url: "https://arxiv.org/html/2506.21885v1"
---
