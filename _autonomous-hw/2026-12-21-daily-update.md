---
title: "자율주행 HW 업데이트 (2026-12-21)"
date: 2026-12-21
category: autonomous-hw
items:
  - title: "레이더 프레임을 나노초 단위로 맞춘다 — 자동차용 이더넷 PHY에 내장된 하드웨어 PTP 동기화"
    type: "개념정리"
    summary: "TI의 차량용 100BASE-T1 이더넷 PHY인 DP83TC817S-Q1은 PTP(IEEE 1588v2)/gPTP(802.1AS) 타임스탬핑 엔진을 칩 안에 내장해, 소프트웨어 스택을 거치지 않고 PHY 레벨에서 그랜드마스터 클럭을 복원하고 여러 레이더의 프레임 시작 트리거를 ±5ns 수준으로 정렬한다. 레이더뿐 아니라 라이다용 1PPS, V2X용 동기 클럭까지 같은 칩에서 뽑아내는데, 이는 '센서가 각자 타임스탬프를 찍고 나중에 소프트웨어로 보정'하는 방식과 달리 지터 자체를 하드웨어로 차단한다는 점에서 중요하다. 카메라 노출, 레이더 처프(chirp), 라이다 회전이 같은 순간을 보고 있다는 전제가 깨지면 융합 알고리즘이 아무리 정교해도 오차가 쌓이기 때문에, 센서 동기화는 퓨전 SW 이전에 해결돼야 하는 HW 전제조건이라는 점을 잘 보여주는 사례다."
    source_url: "https://ti.com/document-viewer/lit/html/ssztd40"
  - title: "레이더에 카메라 퓨전까지 얹은 단일 칩 — NXP SAF8444가 보여주는 '탈중앙화' 센서 아키텍처"
    type: "뉴스"
    summary: "NXP가 공개한 77GHz 레이더 SoC SAF8444는 Arm Cortex-A53 애플리케이션 코어와 전용 레이더 가속기를 한 칩에 통합해, 카메라-레이더 퓨전과 L2/L2+ 수준의 인지 처리를 레이더 센서 자체에서 끝내도록 설계됐다. 이는 최근 흐름인 '센서는 가공 없이 raw 데이터만 중앙 ADC/컴퓨트로 스트리밍'하는 중앙집중형 아키텍처(예: 최근 다뤘던 Infineon의 raw ADC 스트리밍 레이더)와는 정반대 방향으로, 레이더 자체에 퍼셉션을 분산시켜 중앙 컴퓨트의 대역폭·발열·설계 복잡도 부담을 줄이려는 시도다. 두 접근 모두 양산 사례가 늘고 있어, '원시 신호를 중앙에 몰아줄 것이냐 vs. 센서 단에서 1차 가공할 것이냐'가 자율주행 HW 아키텍처의 핵심 트레이드오프로 자리잡고 있음을 보여준다. 다만 아직 양산 전(pre-production) 단계로 ASIL-B 지원, AEC-Q100 Grade 1 인증을 목표로 리드 고객 대상 개발 지원이 진행 중이다."
    source_url: "https://www.nxp.com/company/about-nxp/newsroom/NW-NXP-LATEST-SINGLE-CHIP-RADAR-SENSOR-L2-ADAS"
  - title: "MIPI A-PHY, '표준은 있는데 서로 안 맞는' 문제를 풀기 위한 공식 호환성 인증 프로그램 출범"
    type: "뉴스"
    summary: "MIPI Alliance가 자동차용 장거리 SerDes 표준인 A-PHY를 대상으로 업계 최초의 공식 호환성(compliance) 인증 프로그램을 출범시켰다. 1단계는 물리계층(PMD) 전기적 특성 검증에 초점을 맞추며, BitifEye가 첫 공인시험기관(ATL)으로 지정됐고 통과 제품은 공개 레지스트리에 등재된다. 센서-SoC 연결에 GMSL 같은 폐쇄형 SerDes 대신 A-PHY 같은 개방 표준을 쓰는 이유는 복수 벤더 부품을 섞어 쓸 수 있다는 것인데, '표준 문서가 같다'는 것과 '실제 칩들이 전기적으로 서로 맞물려 동작한다'는 것은 다른 문제다. 안전·EMI에 민감한 자율주행 센서 링크에서 상호운용성을 제3자가 검증해주는 절차가 생겼다는 것은, A-PHY가 특정 벤더의 레퍼런스 디자인 수준을 넘어 진짜 멀티벤더 생태계로 넘어가는 단계에 들어섰다는 신호로 볼 수 있다."
    source_url: "https://www.mipi.org/press-releases/mipi-alliance-launches-compliance-program-to-strengthen-a-phy-automotive-ecosystem"
---
