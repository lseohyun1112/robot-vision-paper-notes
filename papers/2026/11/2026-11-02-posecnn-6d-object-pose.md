---
date: 2026-11-02
topic: "로봇이 물체를 집기 전에 알아야 할 것: PoseCNN으로 배우는 6D 물체 자세 추정"
core_paper: "PoseCNN: A Convolutional Neural Network for 6D Object Pose Estimation in Cluttered Scenes"
tags: [robot-vision, RSS, 6D-pose, object-pose, PoseCNN, symmetry, YCB-Video]
---

# 2026-11-02 · 로봇이 물체를 집기 전에 알아야 할 것: PoseCNN으로 배우는 6D 물체 자세 추정

> **초보자 한 줄 결론:** PoseCNN은 영상의 픽셀들이 가려진 물체 중심을 향해 투표하게 하고, 물체의 이동과 회전을 나누어 예측하며, 대칭 물체는 같은 모양을 만드는 여러 회전을 정답으로 인정한다.

## 선정 이유

지난 주에는 ORB-SLAM2로 **카메라 자체가 어디에 있는지** 추정했다. 이번 주에는 시점을 바꾸어, 카메라가 바라보는 **물체가 어디에 있고 어느 방향을 향하는지** 추정한다. 로봇이 컵 손잡이를 잡거나 공구의 끝을 작업점에 맞추려면 물체 종류와 2D 상자만 알아서는 부족하다. 물체 좌표계를 로봇이 사용하는 카메라 좌표계로 옮기는 3D 변환이 필요하다.

PoseCNN은 6D 물체 자세 추정의 핵심 난점인 가림(occlusion), 질감이 적은 물체, 회전 대칭을 한 논문에서 보여 주는 좋은 입문 자료다. 또한 2018년 Robotics: Science and Systems(RSS)에 발표된 로봇 비전의 기반 연구이며, 지금도 널리 쓰이는 YCB-Video 데이터셋을 함께 제안했다. 이전 글에서 배운 카메라 내부 파라미터, 강체 변환, 재투영, PnP와 이번 문제의 관계도 자연스럽게 이어진다.

## 선수지식

### 1. 6D 자세는 위치 3개와 회전 3개다

물체의 **6D 자세(6D pose)**는 카메라 좌표계에서 물체 좌표계의 원점이 있는 위치 `T = (Tx, Ty, Tz)`와 물체의 방향 `R`을 합친 것이다. 여기서 6D는 영상이 6차원이라는 뜻이 아니라, 이동의 세 자유도와 회전의 세 자유도를 말한다.

```text
P_camera = R P_object + T
```

물체 모델 위의 점 `P_object`에 회전 `R`과 이동 `T`를 적용하면 카메라 좌표의 점이 된다. 로봇 grasp pose를 물체 기준으로 정의해 두었다면, 이 변환과 카메라–로봇 변환을 연쇄해 실제 로봇 목표 자세를 계산할 수 있다.

### 2. 물체 자세와 카메라 자세는 같은 변환 문제다

SLAM은 세계 또는 지도에 대한 카메라 자세를 찾고, 물체 자세 추정은 카메라에 대한 물체 자세를 찾는다. 둘 다 `SE(3)` 강체 변환을 다룬다. 차이는 무엇을 고정된 기준으로 놓는지와 어떤 관측을 사용하는지다.

지난 주 ORB-SLAM2는 장면 특징의 3D 지도점과 현재 2D 특징을 연결했다. 전통적인 물체 자세 추정도 CAD 모델의 3D 점과 영상의 2D 점을 대응시켜 PnP로 자세를 구할 수 있다. 그러나 질감이 없는 물체나 심하게 가려진 물체에서는 안정적인 지역 특징 대응을 찾기 어렵다. PoseCNN은 이 대응 과정을 신경망의 의미 기반 예측으로 바꾼다.

### 3. 이동과 회전은 영상에서 다른 단서를 만든다

물체의 이동 `T`는 영상에서 중심 위치와 보이는 크기에 강하게 영향을 준다. 물체가 카메라에서 멀어질수록 작게 보이며, 좌우·상하 이동은 투영 중심을 바꾼다. 반면 회전 `R`은 물체 표면과 윤곽이 보이는 모양을 바꾼다.

PoseCNN은 이 차이를 이용해 이동과 회전을 한 벡터로 직접 회귀하지 않는다. 이동은 **영상 중심 + 깊이**, 회전은 물체 영역의 시각 특징으로 따로 예측한다. 복잡한 문제를 관측 특성이 다른 하위 문제로 나누는 설계다.

### 4. 이미지 중심과 3D 이동의 관계

카메라 내부 파라미터 `fx, fy, px, py`를 알고, 물체 원점의 픽셀 좌표 `(cx, cy)`와 깊이 `Tz`를 알면 이동을 복원할 수 있다.

```text
Tx = (cx - px) Tz / fx
Ty = (cy - py) Tz / fy
Tz = 예측한 물체 중심의 깊이
```

즉 네트워크가 세 이동값을 무작정 외우기보다 영상에서 물체 중심을 찾고 거리를 예측하면, 나머지는 카메라 기하로 계산할 수 있다. 카메라 캘리브레이션이 틀리면 이 이동 추정도 함께 틀어진다.

### 5. Hough voting과 가림에 대한 강인성

물체 중심이 다른 물체에 가려져 직접 보이지 않을 수 있다. PoseCNN은 물체로 분류된 각 픽셀에서 중심을 향하는 2D 단위 벡터와 깊이를 예측한다. 여러 픽셀이 자신이 생각하는 중심 방향으로 표를 던지면 표가 모이는 위치를 중심으로 선택한다.

이 **Hough voting** 방식에서는 물체 일부만 보여도 남아 있는 여러 픽셀이 같은 중심을 지지할 수 있다. 한 개의 bounding box 회귀값에 모든 정보를 몰아넣는 것보다 가림에 견디기 쉽다. 다만 segmentation이 크게 틀리거나 보이는 부분이 너무 작으면 투표 자체가 잘못될 수 있다.

### 6. 쿼터니언으로 회전을 표현하기

3D 회전은 회전 행렬, Euler angle, axis-angle, quaternion 등으로 표현할 수 있다. PoseCNN은 네 개의 수로 이루어진 단위 **쿼터니언(quaternion)**을 회귀한다. Euler angle의 특정 자세에서 발생하는 특이점 문제를 피하면서 회전을 비교적 간결하게 표현할 수 있다.

쿼터니언 `q`와 `-q`가 같은 회전을 나타낸다는 점, 네트워크 출력이 단위 길이가 되도록 정규화해야 한다는 점은 주의해야 한다. 더 근본적인 문제는 물체 자체가 대칭이면 서로 다른 회전이 영상과 3D 형상에서 구분되지 않을 수 있다는 것이다.

### 7. 대칭 물체와 ShapeMatch-Loss

완전히 둥근 그릇을 중심축 주위로 돌려도 외형이 같다면 정답 회전은 하나가 아니다. 라벨에 적힌 회전과 예측 회전이 숫자로 다르다는 이유만으로 큰 손실을 주면, 네트워크는 시각적으로 구분 불가능한 답들 사이에서 모순된 학습 신호를 받는다.

PoseCNN의 **ShapeMatch-Loss**는 쿼터니언 숫자를 직접 비교하는 대신, 예측 자세와 정답 자세로 변환한 물체 모델 점들이 얼마나 잘 겹치는지 측정한다. 대칭 물체에서는 각 예측 점에 가장 가까운 정답 점을 대응시키므로, 동일한 형상을 만드는 회전을 같은 답으로 받아들일 수 있다.

### 8. ADD와 ADD-S 평가 지표

**ADD(Average Distance of Model Points)**는 예측 자세와 정답 자세로 변환한 동일한 3D 모델 점 사이의 평균 거리를 측정한다.

```text
ADD = (1/m) Σ ||(R_hat x + T_hat) - (R x + T)||
```

대칭 물체에서는 동일한 점 번호를 강제하면 실제로 같은 모양인 자세도 오답이 된다. **ADD-S**는 각 예측 점과 가장 가까운 정답 점의 거리를 사용한다. 평가 지표가 물체의 관측 가능성과 대칭성을 반영해야 학습 방법을 공정하게 비교할 수 있다.

## 핵심 논문

- **제목:** PoseCNN: A Convolutional Neural Network for 6D Object Pose Estimation in Cluttered Scenes
- **저자:** Yu Xiang, Tanner Schmidt, Venkatraman Narayanan, Dieter Fox
- **발표처·연도:** Robotics: Science and Systems (**RSS 2018**)
- **공식 연구 페이지:** [NVIDIA Seattle Robotics Lab](https://research.nvidia.com/labs/srl/publication/xiang-2018-pose-cnn/)
- **원문:** [arXiv:1711.00199](https://arxiv.org/abs/1711.00199)
- **공식 프로젝트·코드·데이터:** [PoseCNN 프로젝트](https://rse-lab.cs.washington.edu/projects/posecnn/)

## 논문의 전반적인 흐름 요약

### 1. 문제 제기: 가려지고 질감 없는 물체의 자세를 어떻게 찾을까?

전통적인 특징 기반 방법은 영상 특징과 3D 모델 특징을 대응시킨 뒤 기하 알고리즘으로 자세를 구한다. 이 방식은 설명 가능하고 정확하지만, 물체 표면에 반복해서 찾을 질감이 부족하거나 대부분 가려지면 대응점이 모이지 않는다. 템플릿 기반 방법도 가림 때문에 전체 모양이 달라지면 점수가 크게 낮아진다.

PoseCNN은 픽셀 단위의 물체 인식과 물체 단위의 자세 회귀를 하나의 네트워크 안에서 결합한다. 핵심 생각은 6D 자세를 한 번에 직접 내지 않고, semantic labeling, 3D translation, 3D rotation이라는 세 작업으로 나누는 것이다.

### 2. 공유 특징 뒤에서 세 갈래로 나뉜다

입력 RGB 영상은 공통 convolutional backbone을 통과해 여러 해상도의 특징맵이 된다. 그 뒤 첫 번째 branch는 각 픽셀이 어느 물체 클래스인지 분류한다. 두 번째 branch는 픽셀마다 해당 물체 중심을 향하는 방향과 중심 깊이를 예측한다. 세 번째 branch는 검출된 물체 영역의 특징을 모아 회전 quaternion을 회귀한다.

공통 backbone은 저수준 시각 특징을 재사용하고, task-specific branch는 각 출력에 필요한 표현을 학습한다. segmentation은 단순한 부가 결과가 아니라 어떤 픽셀이 중심 투표에 참여할지 정하고, rotation branch가 사용할 물체 영역도 제공한다.

### 3. 픽셀들이 보이지 않는 중심을 복원한다

translation branch는 각 물체 픽셀에 대해 중심 방향 벡터와 깊이를 낸다. 의미 분할로 같은 물체에 속한 픽셀만 모은 뒤, Hough voting으로 가장 많은 지지를 받는 2D 중심을 찾는다. 여러 동일 클래스 인스턴스가 있으면 투표 공간의 여러 peak를 non-maximum suppression으로 분리한다.

중심에 투표한 inlier 픽셀들의 깊이 예측을 평균해 `Tz`를 구하고, 알려진 카메라 내부 파라미터와 중심 픽셀로 `Tx, Ty`를 계산한다. 물체 중심 자체가 가려져도 보이는 표면 픽셀들이 중심 방향을 학습했다면 translation을 복원할 수 있다는 것이 중요한 장점이다.

### 4. 물체 영역에서 회전을 따로 회귀한다

중심 투표에 참여한 픽셀들은 물체의 2D bounding box도 만든다. Rotation branch는 RoI pooling으로 이 영역의 특징을 고정 크기로 모으고, fully connected layers를 거쳐 클래스별 quaternion을 출력한다.

이 설계는 translation이 영상 내 절대 위치에 민감한 반면 rotation은 물체 중심으로 정렬된 외형에 더 의존한다는 가정을 반영한다. 하지만 rotation을 RGB appearance에서 직접 회귀하므로, 학습하지 않은 물체에는 바로 일반화되지 않으며 비슷하게 생긴 클래스끼리 혼동할 수 있다.

### 5. ShapeMatch-Loss가 대칭을 학습 문제 안으로 가져온다

비대칭 물체는 예측·정답 회전으로 변환한 같은 모델 점끼리 거리를 계산한다. 대칭 물체는 예측된 각 점과 정답 형상의 가장 가까운 점을 연결한다. 따라서 숫자상 다른 회전이라도 3D 형상이 겹치면 손실이 작다.

논문의 회전 오차 분석에서는 나무 블록과 clamp 같은 대칭 물체에서 ShapeMatch-Loss가 일반적인 자세 손실보다 일관된 학습을 돕는 모습을 제시한다. 저자들은 동시에 최근접점 대응 때문에 ICP와 비슷한 local minimum이 생길 수 있다는 한계도 밝힌다.

### 6. RGB 예측 뒤에 깊이 기반 ICP를 선택적으로 붙인다

PoseCNN 자체는 RGB만으로 6D 자세를 출력할 수 있다. RGB-D 입력을 사용할 수 있을 때는 예측 자세를 초기값으로 두고 **ICP(Iterative Closest Point)**로 관측 깊이 점군과 CAD 모델을 정렬해 자세를 정제한다.

ICP는 초기값이 나쁘면 잘못된 local minimum으로 갈 수 있다. 따라서 학습 모델과 기하 정제는 경쟁 관계가 아니다. PoseCNN이 가림 속에서도 좋은 초기 자세를 만들고, ICP가 깊이 관측을 이용해 미세한 오차를 줄이는 역할 분담이다.

### 7. YCB-Video 데이터셋을 함께 제안한다

논문은 YCB 물체 21개가 등장하는 RGB-D 영상 92개, 총 133,827프레임의 YCB-Video 데이터셋을 공개했다. 물체들은 여러 배치와 자세로 놓이며 서로 심하게 가려진다. 80개 영상은 학습, 나머지 12개 영상에서 뽑은 2,949개 key frame은 평가에 사용한다.

이 데이터셋은 일상 물체 CAD 모델, RGB-D 영상, 6D pose annotation을 함께 제공해 로봇 조작 연구의 공통 기준이 되었다. 다만 저자들은 rolling shutter, RGB와 depth의 시간차, 모델·카메라 캘리브레이션 오차 때문에 annotation도 완벽하지 않다고 설명한다.

### 8. 실험에서 무엇이 좋아졌는가?

YCB-Video 실험에서 저자들은 RGB만 사용한 PoseCNN이 비교용 3D object-coordinate regression보다 좋은 결과를 보였다고 보고한다. 중심 투표가 가려진 물체의 translation을 제한해, 일부 좌표 회귀 오류가 전체 자세를 멀리 밀어내는 문제를 줄인다. Depth를 사용하는 ICP 정제를 추가하면 성능이 더 좋아진다.

OccludedLINEMOD에서는 심한 가림 아래의 RGB 및 RGB-D 설정을 평가한다. 저자들의 실험에서 PoseCNN+ICP는 비교 방법보다 높은 평균 정확도를 보였고, 특히 대칭 물체인 eggbox와 glue에서 ShapeMatch-Loss의 이점이 크게 나타났다. 반면 작은 물체, 질감이 약한 물체, 서로 모양이 매우 비슷한 clamp 클래스는 여전히 어렵다.

### 9. 기여와 한계

가장 중요한 기여는 6D 자세를 semantic label, 중심 투표 기반 translation, quaternion rotation으로 분해하고, 대칭성을 학습 손실에 포함한 것이다. YCB-Video는 방법 자체를 넘어 이후 연구가 공유하는 평가 기반을 만들었다.

한계는 알려진 21개 물체 클래스와 CAD 모델을 전제로 한 **instance-level** 방법이라는 점이다. 새 물체마다 학습 데이터와 재학습이 필요하고, segmentation이 무너지면 뒤의 pose도 함께 흔들린다. RGB-only 자세는 로봇 조작에 필요한 밀리미터 수준 정밀도에 부족할 수 있어 depth refinement가 중요하다. 최신 방법은 test-time novel object generalization을 목표로 이 제약을 줄인다.

## 반드시 이해할 그림·표·수식

1. **Figure 1 — 세 작업으로 분해:** semantic labeling, translation, rotation이 최종 6D pose로 합쳐지는 흐름을 본다.
2. **Figure 2 — 네트워크 구조:** 공유 backbone과 세 branch가 어떤 정보를 공유하고 어디에서 분리되는지 따라간다.
3. **Figure 3·4 — 중심 투표:** 픽셀 방향과 깊이가 어떻게 `Tx, Ty, Tz`가 되는지 카메라 투영식과 연결한다.
4. **ShapeMatch-Loss 수식:** 비대칭 물체의 동일점 대응과 대칭 물체의 최근접점 대응이 왜 다른지 확인한다.
5. **Figure 5 — YCB 물체와 대칭:** bowl, wood block, clamp의 자세가 왜 하나로 결정되지 않는지 생각한다.
6. **Figure 7 — 회전 손실 비교:** 대칭 물체에서 ShapeMatch-Loss가 오차 분포를 어떻게 바꾸는지 본다.
7. **Table II·III — YCB-Video와 OccludedLINEMOD:** RGB-only 결과와 ICP refinement 결과를 구분해 읽는다.

## 읽으며 답할 질문

1. 6D 자세를 translation과 rotation으로 분리하면 학습이 쉬워지는 이유는 무엇인가?
2. 물체 중심이 보이지 않아도 Hough voting으로 중심을 찾을 수 있는 조건은 무엇인가?
3. 카메라 내부 파라미터 오차는 translation의 어느 성분에 어떻게 전파되는가?
4. 대칭 물체에서 숫자로 된 단일 rotation label을 강제하면 왜 모순된 학습 신호가 생기는가?
5. PoseCNN의 RGB 예측과 ICP refinement가 각각 잘하는 일과 실패하는 조건은 무엇인가?

## 2~3시간 학습 계획

### 0–35분: 좌표계와 6D pose 복습

- 물체 좌표, 카메라 좌표, 로봇 베이스 좌표를 그린다.
- `T_camera_object`와 그 역변환의 의미를 문장으로 적는다.
- 물체 기준 grasp pose가 로봇 목표 pose로 변환되는 순서를 써 본다.

### 35–90분: PoseCNN의 세 branch 읽기

- Figure 1과 Figure 2를 먼저 본다.
- 각 branch의 입력, 출력, loss, 실패가 전파되는 다음 단계를 표로 정리한다.
- 중심 픽셀과 깊이로 3D translation을 복원하는 식을 직접 유도한다.

### 90–135분: 대칭과 평가 이해하기

- Figure 5에서 대칭 물체의 가능한 회전을 표시한다.
- 일반 ADD와 ADD-S를 작은 점 집합으로 손계산한다.
- Figure 7과 Table II에서 ShapeMatch-Loss의 효과를 찾는다.

### 135–180분: 자세 투영 미니 실습

- 간단한 직육면체 3D 모델과 카메라 내부 행렬을 정한다.
- 임의의 `R, T`로 3D 꼭짓점을 영상에 투영한다.
- rotation 또는 translation을 조금씩 틀리게 하고 2D 축과 상자가 어떻게 움직이는지 비교한다.

## 작은 실습 또는 재현 과제

### 목표

전체 PoseCNN을 학습하기보다 6D pose가 영상과 로봇 좌표에 어떤 변화를 만드는지 시각적으로 이해한다.

### 절차

1. OpenCV 또는 NumPy로 직육면체 꼭짓점 8개를 만든다.
2. 카메라 내부 행렬 `K`와 물체 자세 `R, T`를 정한다.
3. `projectPoints`로 3D 꼭짓점과 좌표축을 빈 이미지에 투영한다.
4. `Tz`만 바꾸어 물체 크기의 변화를 본다.
5. `Tx, Ty`를 바꾸어 중심 픽셀 이동을 본다.
6. 세 축 회전을 각각 바꾸어 윤곽 변화와 대칭 모호성을 기록한다.
7. 예측 자세와 정답 자세 사이의 ADD를 계산한다.

### 기록할 결과

```text
카메라 내부 파라미터:
정답 R, T:
변경한 pose 성분:
2D 투영에서 보인 변화:
ADD 또는 ADD-S:
대칭으로 구분하기 어려운 회전:
로봇 grasp에 가장 위험할 것 같은 오차:
```

## 선택 논문

- **FoundationPose: Unified 6D Pose Estimation and Tracking of Novel Objects** — Bowen Wen, Wei Yang, Jan Kautz, Stan Birchfield, CVPR 2024 Highlight
- [NVIDIA 공식 연구 페이지](https://research.nvidia.com/labs/lpr/publication/wen2024fpose/)
- [공식 프로젝트](https://nvlabs.github.io/FoundationPose/)
- [arXiv:2312.08344](https://arxiv.org/abs/2312.08344)
- [공식 코드](https://github.com/NVlabs/FoundationPose)

PoseCNN은 미리 정한 물체 클래스별로 학습하는 instance-level 방식이다. FoundationPose는 CAD 모델이 있거나 소수의 reference image만 있으면 별도 fine-tuning 없이 새로운 물체의 자세 추정과 추적을 수행하는 방향을 제시한다. 이번 주에는 구현 세부보다 `known trained objects → novel objects`, `단일 프레임 추정 → 추적`, `직접 회귀 → 후보 자세의 refinement와 scoring`이라는 연구 질문의 변화를 비교한다.

## 다음 주 예고

다음 주에는 6D pose를 실제 조작으로 연결하는 **시각 표현과 grasping**을 공부한다. 물체의 정확한 CAD pose를 먼저 구하는 방식과, RGB-D 관측에서 바로 grasp 후보나 조작에 유용한 표현을 학습하는 방식이 어떤 차이를 갖는지 살펴본다.

## 그래서 이 논문의 요점과 중요한 점은?

### 핵심 요점

PoseCNN은 6D 자세를 하나의 숫자 벡터로 바로 회귀하지 않는다. 픽셀 단위 semantic labeling으로 물체 영역을 찾고, 여러 픽셀의 중심 투표와 깊이로 translation을 구하며, 물체 영역 특징으로 rotation을 예측한다. 대칭 물체는 모델 점의 형상 일치를 기준으로 학습해 시각적으로 구분 불가능한 회전을 같은 답으로 다룬다.

### 반드시 기억할 세 가지

1. **6D pose는 좌표계 사이의 강체 변환이다.** 물체 pose를 알아야 인식 결과를 로봇의 grasp와 motion으로 연결할 수 있다.
2. **가림에는 분산된 증거를 모으는 전략이 유리하다.** 중심이 안 보여도 여러 표면 픽셀이 같은 위치에 투표할 수 있다.
3. **대칭은 단순한 데이터 부족이 아니라 관측 불가능성이다.** loss와 metric이 여러 동등한 자세를 인정해야 한다.

### 로봇 비전에서 왜 중요한가

로봇 조작은 “이것은 머그컵이다”에서 끝나지 않는다. 손잡이의 방향, 물체까지의 거리, 장애물과의 상대 위치를 알아야 충돌 없이 잡을 수 있다. PoseCNN은 학습 기반 인식, 카메라 기하, 3D 모델 정합을 모듈로 결합하고, 실제 로봇 환경의 가림과 대칭을 문제 정의 안에 넣었다. 최신 novel-object pose 모델을 이해할 때도 무엇이 일반화되었고 어떤 기하 제약이 남아 있는지 비교하는 출발점이 된다.
