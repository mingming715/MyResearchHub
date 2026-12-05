---
title: "자율주행 HW 업데이트 (2026-12-05)"
date: 2026-12-05
category: autonomous-hw
items:
  - title: "레이더 신호처리를 센서에서 떼어낸다 — NVIDIA, '로우 ADC' 데이터를 중앙 컴퓨트로 보내는 레이더 아키텍처"
    type: "뉴스"
    summary: "지금까지 차량용 레이더는 센서 모듈 안에서 신호처리(DSP)까지 끝낸 뒤 '포인트클라우드' 형태의 가공된 결과만 중앙 컴퓨터로 보내는 방식이 표준이었다. NVIDIA는 DRIVE 플랫폼에서 레이더의 RF 프런트엔드만 센서에 남기고, 변환되지 않은 로우(raw) ADC 샘플 전체를 중앙 컴퓨트의 PVA(Programmable Vision Accelerator) 기반 라이브러리로 스트리밍해 신호처리를 통째로 옮기는 아키텍처를 공개했다. 포인트클라우드는 피크로 검출된 신호만 담기 때문에 로우 ADC보다 정보량이 약 100배 적은데, 실제 파트너사 ChengTech의 5개 센서 구성에서는 로우 데이터 전송량이 초당 약 540MB로 집계돼 기존 포인트클라우드 방식(초당 약 4.8MB)과 거의 두 자릿수 차이가 났다. 이는 이 코너에서 다뤄온 '자동차 이더넷 백본'이나 '중앙집중형 컴퓨팅'이 단지 배선을 줄이는 문제가 아니라, 센서가 통째로 넘기는 원시 데이터를 받아낼 만큼의 대역폭과 연산력을 전제로 한다는 것을 구체적인 숫자로 보여주는 사례이며, 센서 모듈의 BOM 비용과 전력을 줄이는 대신 SoC 쪽 연산·메모리 부담을 늘리는 전형적인 트레이드오프를 드러낸다."
    source_url: "https://developer.nvidia.com/blog/how-centralized-radar-processing-on-nvidia-drive-enables-safer-smarter-level-4-autonomy/"
  - title: "록스텝이 안 통한다 — NPU/GPU처럼 병렬인 AI 가속기를 위한 '아키텍처 인지형' 기능안전"
    type: "개념정리"
    summary: "ISO 26262가 전제하는 전통적 기능안전 기법은 코어를 두 개 돌려 결과를 비교하는 듀얼코어 록스텝이나 주기적인 소프트웨어 자가진단인데, 이는 원래 순차적이고 결정적인 제어 로직을 염두에 둔 방법이다. Siemens EDA의 2026년 2월 백서는 수천 개의 연산 유닛이 동시에 돌아가는 NPU·GPU 같은 AI 가속기에 이 방식을 그대로 적용하면 면적·전력·성능 오버헤드가 감당하기 어려운 수준이 된다고 지적하고, 대신 가속기 자체의 병렬성을 안전 메커니즘으로 거꾸로 활용하는 '아키텍처 인지형(architecture-aware)' 접근을 제안한다. 구체적으로는 연산 유닛 일부만 선택적으로 이중화하는 선택적 리던던시, 런타임에 출력 분포를 감시하는 통계적 모니터링, 오류 발생 시 성능을 낮춰서라도 동작을 지속하는 그레이스풀 디그레이데이션을 결합해 고수준·RTL 모델과 에뮬레이션(Veloce)으로 정량 평가한다. 이는 자동차 SoC/NPU가 '연산 효율·전력·안전 인증' 세 축에서 서로를 깎아먹는 트레이드오프 관계에 있다는 걸 가장 구조적으로 짚은 논의로, 왜 ASIL-D 인증을 받은 NPU가 드물고 비싼지를 설명해주는 배경이기도 하다."
    source_url: "https://blogs.sw.siemens.com/eda-consulting-services/2026/02/02/functional-safety-whitepaper-developing-safety-architectures-for-ai-accelerators/"
  - title: "모두 '존형'으로 간다지만 한 번에는 못 간다 — SAE가 정리한 차량 E/E 아키텍처 전환의 단계별 경로"
    type: "논문"
    summary: "분산형·도메인형 전기전자(E/E) 아키텍처에서 존(zonal) 아키텍처로의 전환은 업계가 방향성에는 합의했지만, 실제로는 고속 자동차 이더넷과 고성능 중앙 컴퓨트 플랫폼 같은 핵심 기술이 아직 성숙·산업화 중이라는 현실적 제약이 있다. 2026년 SAE 논문(2026-01-0071)은 이 전환을 한 번의 아키텍처 교체가 아니라 여러 중간 단계를 거치는 과정으로 정의하는 통합 프레임워크를 제시하고, 각 단계에서 어떤 기술이 성숙해야 다음 단계로 넘어갈 수 있는지를 체계적으로 짚으며 단계적 전환 경로를 권고한다. 이 프레임워크는 이 코너에서 다룬 GM의 2028년 중앙집중형 아키텍처 목표나 10BASE-T1S 같은 '엣지까지 확장되는 이더넷'이 왜 하나의 완성된 그림이 아니라 과도기의 서로 다른 조각들인지를 설명해주는 상위 구조로 읽을 수 있어, 개별 벤더 발표들을 꿰는 데 유용하다."
    source_url: "https://saemobilus.sae.org/papers/evolutionary-paths-toward-vehicle-zonal-e-e-architecture-a-unified-architectural-framework-2026-01-0071"
---
