---
title: "자율주행 HW 업데이트 (2026-12-14)"
date: 2026-12-14
category: autonomous-hw
items:
  - title: "스파이크로 라이다를 본다 — Valeo, 뉴로모픽 연산으로 BEV 인식 에너지를 3배 이상 줄이다"
    type: "논문"
    summary: "Valeo 연구팀이 라이다 포인트클라우드를 BEV로 인코딩-디코딩하는 과정 전체를 스파이킹 뉴럴넷(SNN)으로 대체한 연구로, KITTI 벤치마크에서 동급 CNN 대비 시냅스 연산 에너지를 3.33배 줄이면서도 검출 성능은 비슷하게 유지했다고 보고한다. 지금까지 뉴로모픽 접근은 주로 이벤트카메라 같은 특수 센서에 한정됐는데, 이 연구는 라이다처럼 이미 널리 쓰이는 센서의 인식 파이프라인에도 적용 가능하다는 걸 보여준다는 점에서, NPU 전력 예산이 늘 빠듯한 차량용 SoC 설계에 또 다른 선택지를 제시한다."
    source_url: "https://arxiv.org/abs/2605.25293"
  - title: "게이트웨이 없이 엣지까지 — 10BASE-T1S가 차량 존형(zonal) 아키텍처를 바꾸는 법"
    type: "개념정리"
    summary: "10BASE-T1S는 IEEE 802.3cg로 표준화된 10Mbps급 단일 꼬임쌍(single-pair) 이더넷으로, 기존 이더넷과 달리 최대 8개 이상의 노드가 하나의 버스에 멀티드롭으로 매달릴 수 있다는 점이 핵심이다. 센서 하나하나를 비싼 게이트웨이 없이 존(zone) 컨트롤러에 직접 연결할 수 있게 해주기 때문에, 자율주행차가 늘려야 하는 센서·ECU 수가 배선 복잡도와 비용을 그대로 끌어올리는 문제를 완화하는 아키텍처 차원의 해법으로 주목받고 있다. MIPI A-PHY나 TSN 같은 고속 백본 표준과는 반대편, 즉 '마지막 1미터' 연결을 담당한다는 맥락에서 이해하는 게 중요하다."
    source_url: "https://www.analog.com/en/resources/analog-dialogue/articles/how-10base-t1s-ethernet-simplifies-zonal-architectures.html"
  - title: "LOFIC으로 LED 깜빡임까지 잡는다 — OMNIVISION, 8MP 차량용 HDR 이미지센서 OX08D30 공개"
    type: "뉴스"
    summary: "OMNIVISION이 2.1마이크론 픽셀에 LOFIC(측면 오버플로우 적분 커패시터)과 듀얼 컨버전 게인 HDR을 결합한 8MP 전방 카메라용 센서를 공개했다. 단일 노출로 넓은 다이나믹레인지를 확보하는 방식이라 신호등·표지판의 LED 깜빡임(flicker) 왜곡을 줄이는 데 유리하다는 게 핵심 주장이다. HDR과 저조도 성능은 카메라 기반 인식이 라이다·레이더 없이도 신뢰성을 확보하려 할 때 가장 먼저 부딪히는 물리적 병목이라, 이런 픽셀 레벨 개선이 누적되는 방향을 지켜볼 가치가 있다."
    source_url: "https://secure.businesswire.com/news/home/20260921859070/en/OMNIVISION-Announces-New-TheiaCel-Image-Sensor-with-Industry-Leading-LED-Flicker-Mitigation-in-Exterior-Automotive-Cameras"
---
