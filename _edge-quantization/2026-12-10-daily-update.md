---
title: "Edge Device 양자화 / 모델 경량화 업데이트 (2026-12-10)"
date: 2026-12-10
category: edge-quantization
items:
  - title: "증류가 좋은 모델을 만든다는 설명은 틀렸다 — SGD 최적화 지형으로 지식 증류를 다시 증명하다"
    type: "논문"
    summary: "지식 증류(knowledge distillation)가 왜 작동하는지에 대해서는 '다크 날리지', '결정 경계 재구성' 같은 정성적 설명이 많았지만, 이 논문은 SGD로 학습하는 일반화 선형모델과 랭크-1 행렬근사라는 단순한 수학적 설정에서 분석해 다른 결론을 내놓는다: teacher의 soft label이 student를 더 잘 일반화하게 만드는 게 아니라, student의 최적화 지형을 더 매끄럽게 만들어 SGD가 더 빠르게 좋은 해에 도달하게 할 뿐이라는 것이다. edge 배포에서 증류를 pruning·양자화와 당연하게 묶어 쓰는 경우가 많은데, 그 효과의 본질이 '일반화 개선'이 아니라 '최적화 가속'이라는 걸 알면 증류를 언제·어떻게 적용해야 효과적인지 판단하는 기준이 달라진다."
    source_url: "https://arxiv.org/abs/2611.17230"
  - title: "이상치를 버리는 게 아니라 가려낸다 — InlierQ, EM으로 분리한 '정상 픽셀'만 기준으로 2D/3D 탐지 모델을 4비트로 낮추다"
    type: "논문"
    summary: "객체 탐지 모델의 PTQ(post-training quantization)는 몇몇 극단적 활성값(outlier) 때문에 양자화 구간 전체가 망가지는 문제가 있는데, ICLR 2026에 채택된 InlierQ는 이를 무작정 걷어내는 대신 복셀/픽셀 단위로 gradient 기반 saliency 점수를 매긴 뒤 EM으로 '정상치'와 '이상치' 두 그룹으로 나누고, 정상치 그룹만 기준으로 양자화 범위를 정한다. 레이블 없이 캘리브레이션 샘플 64장만으로 W4A4(INT4) 양자화에서 nuScenes 3D 탐지 mAP을 최대 +3.2%p 끌어올렸다고 보고하는데, 자율주행 3D 인식처럼 이상치가 흔한 포인트클라우드·카메라 데이터에서 '어디를 포기하고 어디를 지킬지'를 통계적으로 정하는 방법을 보여준다."
    source_url: "https://arxiv.org/abs/2602.03472"
---
