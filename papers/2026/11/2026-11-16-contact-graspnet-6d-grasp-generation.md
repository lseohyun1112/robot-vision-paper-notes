---
date: 2026-11-16
topic: "물체 자세에서 실제 집기 동작으로: Contact-GraspNet의 6-DoF grasp 생성"
core_paper: "Contact-GraspNet: Efficient 6-DoF Grasp Generation in Cluttered Scenes"
tags: [robot-vision, ICRA, robotic-grasping, point-cloud, 6DoF-grasp, sim-to-real]
---

# 2026-11-16 · 물체 자세에서 실제 집기 동작으로: Contact-GraspNet의 6-DoF grasp 생성

> **초보자 한 줄 결론:** Contact-GraspNet은 깊이 카메라 점군의 표면점을 손가락 접촉 후보로 보고, 그 점에서 가능한 그리퍼 방향·폭·성공도를 예측해 처음 보는 물체도 6자유도로 집게 한다.

## 선정 이유

지난 글의 PoseCNN은 알려진 물체의 6D 자세를 구했다. 하지만 로봇의 최종 목표는 물체 좌표를 알아내는 데서 끝나지 않는다. 어디에 손가락을 대고, 어떤 방향으로 접근하며, 그리퍼를 얼마나 벌릴지 정해야 한다. 하나의 물체 자세에도 위·옆·손잡이 등 여러 grasp가 가능하고, 주변 물체와 로봇 관절 제한에 따라 실행 가능한 답이 달라진다.

ICRA 2021 논문 Contact-GraspNet은 장면의 부분 점군(partial point cloud)에서 다양한 6-DoF 평행 그리퍼 grasp를 직접 생성한다. 물체의 이름이나 완전한 CAD 모델보다 **관측된 표면의 접촉 가능성**을 표현의 중심에 놓는다. 이전 주의 물체 pose 추정에서 이번 주의 행동 가능한 grasp pose 생성으로 넘어가며, 시각 표현이 로봇 행동에 연결되는 방식을 배우기 좋다.

## 선수지식

### 1. Object pose와 grasp pose는 다르다

Object pose는 물체 좌표계가 카메라 좌표계에서 어디에 있는지를 나타낸다. Grasp pose는 그리퍼 좌표계가 취해야 할 자세다. 하나의 물체 pose에도 여러 grasp pose가 존재한다.

```text
T_base_grasp = T_base_camera · T_camera_grasp
```

카메라 좌표의 grasp를 카메라–로봇 보정값으로 로봇 베이스 좌표로 바꾼 뒤, 역기구학(inverse kinematics)과 경로 계획이 관절 명령을 만든다. 좋은 접촉 자세라도 로봇이 도달하지 못하거나 접근 경로가 충돌하면 실행할 수 없다.

### 2. 평행 그리퍼의 6-DoF grasp

두 손가락이 평행하게 닫히는 parallel-jaw gripper의 grasp는 3D 위치, 3D 회전, 손가락 폭(width)으로 표현한다. 회전은 물체로 들어가는 접근축, 두 손가락 사이의 baseline축, 두 축에 수직인 축으로 이해할 수 있다.

탑다운 2D grasp는 이미지 평면의 중심·각도·폭만 다루어 단순하지만 옆으로 접근하거나 기울어진 물체를 집는 능력이 제한된다. 6-DoF grasp는 공간의 여러 방향을 사용할 수 있는 대신 후보 공간과 충돌 검사가 훨씬 복잡하다.

### 3. Depth image에서 point cloud 만들기

깊이 영상의 픽셀 `(u, v)`와 깊이 `z`, 카메라 내부 파라미터가 있으면 3D 점으로 역투영할 수 있다.

```text
x = (u - cx) z / fx
y = (v - cy) z / fy
z = depth(u, v)
```

이 점들의 집합이 point cloud다. 표면의 3D 기하를 직접 담지만 카메라 반대쪽 면은 보이지 않고 센서 잡음과 구멍도 포함한다. Contact-GraspNet은 완전한 물체 모델 대신 이 부분 관측을 입력으로 쓴다.

### 4. 접촉점과 안정적인 grasp

평행 그리퍼는 두 손가락이 물체의 마주 보는 면을 누르고 접촉력이 외란을 견딜 수 있어야 한다. 단순화된 antipodal grasp는 접촉점의 표면 법선과 마찰 원뿔을 이용해 미끄러지지 않는 구성을 찾는다.

실제 성공에는 재질, 무게중심, 마찰, 패드 변형과 제어 오차도 영향을 준다. 합성 데이터의 기하학적 성공 label은 좋은 출발점이지만 현실의 모든 접촉 물리를 포함하지는 않는다.

### 5. 6-DoF 문제를 4-DoF 예측으로 줄이기

일반 grasp 위치는 3개의 연속값을 새로 예측해야 한다. Contact-GraspNet은 입력 점군의 점 `c` 하나를 관측된 손가락 접촉점으로 정한다. 그러면 grasp 위치가 장면 표면에 묶여 별도의 3D translation 회귀가 줄어든다.

네트워크는 그 접촉점에서 3-DoF 회전과 1-DoF 손가락 폭을 예측한다. `rotation 3 + width 1`의 4-DoF 문제를 풀고, 접촉점과 그리퍼 기하를 이용해 전체 6-DoF pose를 복원한다. 관측 기하를 출력 표현에 넣는 inductive bias다.

### 6. PointNet++와 점별 특징

점군은 순서가 없는 점들의 집합이다. PointNet++ 계열 네트워크는 점 주변의 이웃을 여러 크기로 모아 평면, 모서리, 곡면 같은 국소 기하 특징을 만든다.

Contact-GraspNet은 각 입력점이 유효한 접촉점인지, 어떤 방향과 폭이 가능한지 예측한다. 장면을 하나의 벡터로 압축하지 않고 여러 표면점에 분산된 grasp distribution을 출력하므로 다양한 후보를 한 번에 만들 수 있다.

### 7. Quality, diversity, feasibility

Grasp quality는 후보가 물체를 안정적으로 들 가능성을 뜻한다. 그러나 최고 점수 후보가 로봇 관절 제한이나 장애물 때문에 실행 불가능할 수 있다. 서로 다른 접근 방향을 가진 다양한 후보가 필요하다.

네트워크 점수는 전체 로봇 팔의 도달 가능성을 보장하지 않는다. 실제 시스템은 장면과 그리퍼의 충돌, 작업공간, 역기구학 성공 여부, 접근 경로를 별도로 검사해야 한다.

### 8. Sim-to-real과 센서 한계

수백만 실제 grasp를 수집하는 대신 시뮬레이션에서 다양한 물체와 안정적 grasp를 생성한다. 깊이 잡음, 가림, 배치와 시점을 변화시키면 네트워크가 외형보다 3D 기하에 집중하도록 유도할 수 있다.

투명·반사 표면처럼 깊이 센서가 실패하거나 매우 얇아 점이 부족한 물체에서는 입력 표현 자체가 깨진다. Sim-to-real은 학습 일반화뿐 아니라 센서의 관측 가능성 문제이기도 하다.

## 핵심 논문

- **제목:** Contact-GraspNet: Efficient 6-DoF Grasp Generation in Cluttered Scenes
- **저자:** Martin Sundermeyer, Arsalan Mousavian, Rudolph Triebel, Dieter Fox
- **발표처·연도:** IEEE International Conference on Robotics and Automation (**ICRA 2021**)
- **공식 연구 페이지:** [NVIDIA Research](https://research.nvidia.com/publication/2021-03_contact-graspnet-efficient-6-dof-grasp-generation-cluttered-scenes)
- **원문:** [arXiv:2103.14127](https://arxiv.org/abs/2103.14127)
- **공식 코드:** [NVlabs/contact_graspnet](https://github.com/NVlabs/contact_graspnet)
- **학회 DOI:** [10.1109/ICRA48506.2021.9561877](https://doi.org/10.1109/ICRA48506.2021.9561877)

## 논문의 전반적인 흐름 요약

### 1. 문제 제기: 처음 보는 물체를 clutter 속에서 빠르게 집기

기존 6-DoF grasp 파이프라인은 물체 분할, 형상 완성, grasp sampling, 후보 평가와 collision checking을 여러 단계로 나누곤 했다. 각 단계가 느리거나 틀리면 뒤 단계도 실패해 closed-loop grasping에 사용하기 어렵다.

저자들은 단일 깊이 관측에서 장면 점군을 만들고, 여기서 다수의 평행 그리퍼 grasp를 직접 생성한다. 특정 물체 클래스나 CAD 모델 대신 처음 보는 물체의 관측된 표면에서 집을 수 있는 접촉을 찾는다.

### 2. 모든 관측점을 잠재적 contact로 본다

가장 중요한 선택은 점군의 각 점을 potential contact로 보는 것이다. 실행 가능한 평행 그리퍼 grasp에서는 적어도 한쪽 손가락이 닿는 표면점이 카메라에서 보일 가능성이 있다는 가정을 사용한다.

Contact `c`가 정해지면 grasp translation이 관측점에 의해 고정된다. 네트워크는 접촉 주변 특징으로 rotation, gripper width와 confidence를 예측한다. 전체 3D 공간에서 임의 자세를 샘플링하는 것보다 탐색 공간이 작다.

### 3. 방향 벡터로 유효한 회전을 만든다

회전 행렬 9개 값을 독립적으로 회귀하면 축의 직교성과 단위 길이를 만족하기 어렵다. 논문은 접근 방향과 gripper baseline을 구성하는 벡터를 예측하고 정규화·직교화해 회전 행렬을 만든다.

이 표현은 rotation 제약을 네트워크 구조에 넣는다. 다만 국소 형상이 대칭이면 한 contact에서도 여러 회전이 동등할 수 있으므로 단일 숫자 정답만 강제해서는 안 된다.

### 4. PointNet++가 장면과 접촉 주변을 읽는다

입력 점군은 계층적 PointNet++ backbone을 거쳐 point-wise feature가 된다. 넓은 문맥은 테이블과 물체, 주변 장애물을 구분하는 데 도움을 주고, 국소 문맥은 표면 방향과 필요한 gripper width를 알려 준다.

출력 head들은 점별 grasp confidence, 회전 요소와 width를 예측한다. 높은 점수를 가진 여러 점과 방향을 선택하면 하나의 답이 아니라 grasp distribution을 얻는다. 다양성은 로봇 조건에 맞는 후보를 고를 여지를 준다.

### 5. 합성 grasp를 scene contact label로 바꾼다

다양한 3D 물체에 대해 계산된 grasp 집합을 테이블 장면 속 물체에 배치하고, 각 grasp를 관측 가능한 contact point와 연결해 점별 supervision으로 만든다.

논문은 약 1,700만 개의 합성 grasp로 class-agnostic 모델을 학습한다. RGB texture나 물체 이름 대신 depth geometry를 입력으로 사용해 학습 때 보지 않은 실제 물체로의 전이를 노린다.

### 6. Gripper 형상 loss가 동등한 pose를 다룬다

같은 contact에서도 손가락을 뒤집거나 대칭적으로 배치해 비슷한 grasp를 만들 수 있다. 회전 파라미터 숫자만 비교하면 실제로 같은 그리퍼 배치를 큰 오차로 취급할 수 있다.

예측·정답 pose로 변환한 gripper control point 집합 사이의 거리를 이용하면 형상 기준으로 grasp를 비교할 수 있다. 지난 주 PoseCNN의 ADD-S와 연결되지만, 이번에는 물체 점이 아니라 gripper 점의 정합을 본다.

### 7. 전체 장면 추론과 object-wise 추론

모델은 raw scene point cloud에서도 grasp 분포를 예측한다. 배경 grasp를 줄이고 특정 물체별 후보를 얻으려면 unknown-object segmentation으로 지역 점군을 잘라 추론하고, 예측 contact가 해당 segment에 있는지 filtering할 수 있다.

Segmentation은 유용한 선택적 보조 모듈이지만 오류가 유효한 표면을 잘라낼 수도 있다. End-to-end 모델도 실제 로봇의 motion planning과 안전 검사를 대신하지는 않는다.

### 8. 실제 로봇 실험과 실패 원인

논문은 합성 장면뿐 아니라 실제 깊이 카메라와 로봇으로 처음 보는 생활 물체를 구조화된 clutter에서 집는 실험을 수행한다. 공식 요약에 따르면 실제 로봇 연구에서 90% 이상의 성공률을 기록하고 당시 비교 방법보다 실패율을 절반 수준으로 줄였다.

중요한 것은 숫자뿐 아니라 실패 원인이다. 깊이 누락, 주변 충돌, 미끄러운 접촉, 도달 불가능한 pose가 전체 성능을 제한한다. Perception success와 execution success를 구분해야 한다.

### 9. 기여와 한계

핵심 기여는 6-DoF grasp를 관측 contact에 anchor해 학습 공간을 줄이고, 장면 점군에서 다양한 후보를 효율적으로 생성한 것이다. 합성 데이터로 학습한 class-agnostic 모델을 처음 보는 실제 물체에 적용한 점도 중요하다.

한계는 depth sensor와 parallel-jaw gripper를 전제로 하며 물체 용도나 다음 작업을 고려하지 않는 task-agnostic grasp라는 점이다. 안정적으로 들 수 있어도 칼날을 잡거나 컵 입구를 막는 grasp는 부적합할 수 있다. 보이지 않는 형상, 재질, 무게중심과 전체 팔 동역학도 직접 모델링하지 않는다.

## 반드시 이해할 그림·표·수식

1. **Figure 1:** clutter 속에서 하나의 물체에 여러 접근 방향이 필요한 이유를 본다.
2. **Grasp representation:** contact `c`, 접근축, baseline축과 width가 전체 pose를 정하는 방식을 그린다.
3. **자유도 축소:** contact가 translation을 대신해 6-DoF pose를 4-DoF 예측으로 바꾸는 의미를 확인한다.
4. **네트워크 구조:** PointNet++ feature에서 confidence, rotation, width가 나뉘는 흐름을 따른다.
5. **Gripper point loss:** PoseCNN의 ADD-S와 비교해 물체 대칭과 gripper 대칭을 구분한다.
6. **Ablation:** local region과 filtering이 coverage·성공에 미치는 영향을 본다.
7. **실제 로봇 결과:** perception은 맞았지만 실행이 실패한 사례의 원인을 분류한다.

## 읽으며 답할 질문

1. 물체 pose를 먼저 추정하지 않아도 grasp pose를 생성할 수 있는 이유는 무엇인가?
2. Contact를 고정하면 사라지는 자유도와 남는 자유도는 무엇인가?
3. Grasp score가 높아도 실제 실행에 실패하는 경우는 언제인가?
4. Object segmentation을 추가하면 좋아지는 점과 새 실패 지점은 무엇인가?
5. Task-oriented grasp로 확장하려면 어떤 의미 정보가 더 필요한가?

## 2~3시간 학습 계획

### 0–35분: 좌표계와 grasp 조건 정리

- Object pose와 gripper pose를 다른 색으로 그린다.
- `camera → robot base → end effector` 변환 순서를 적는다.
- 접촉 안정성, 도달 가능성, 충돌 없음의 차이를 표로 만든다.

### 35–90분: Contact representation 이해

- `c`, 회전축과 width를 다시 그린다.
- Contact anchor가 어떤 변수를 대체하는지 계산한다.
- 한 표면점에서 가능한 여러 grasp 방향을 스케치한다.

### 90–135분: 학습과 sim-to-real 읽기

- PointNet++와 출력 head의 역할을 나눈다.
- Object grasp가 scene contact label로 바뀌는 과정을 따른다.
- Sensor noise와 partial view가 학습에 필요한 이유를 적는다.

### 135–180분: Point-cloud 미니 실습

- 작은 합성 점군을 표시한다.
- 표면점 하나를 contact로 고르고 접근축과 baseline축을 만든다.
- 여러 width와 방향의 gripper control point를 그려 충돌 후보를 제거한다.

## 작은 실습 또는 재현 과제

### 목표

네트워크를 학습하지 않고 contact-anchored grasp와 간단한 collision filtering을 구현한다.

### 절차

1. 상자와 원통을 나타내는 3D 점군을 만든다.
2. 표면점 20개를 contact 후보로 뽑는다.
3. 각 점의 근방에서 표면 법선을 근사한다.
4. 법선 반대 방향을 접근축으로 두고 baseline축을 여러 각도로 회전한다.
5. 두 축을 직교화해 rotation matrix를 만든다.
6. Gripper control point가 물체·테이블과 겹치는 후보를 제거한다.
7. 남은 후보의 방향 다양성과 contact 분포를 시각화한다.

### 기록할 결과

```text
초기 contact 후보 수:
생성한 grasp 수:
충돌 제거 후 grasp 수:
gripper width 범위:
표면 법선 오차에 민감했던 사례:
부분 관측으로 잘못 판단한 사례:
도달 가능성 검사가 필요한 후보:
```

## 선택 논문

- **FoundationGrasp: Generalizable Task-Oriented Grasping with Foundation Models** — Chao Tang, Dehao Huang, Wenlong Dong, Ruinian Xu, Hong Zhang, arXiv 2024
- [arXiv:2404.10399](https://arxiv.org/abs/2404.10399)
- [공식 프로젝트·코드·데이터](https://sites.google.com/view/foundationgrasp)

Contact-GraspNet은 “안정적으로 집을 수 있는가?”를 묻는 task-agnostic grasping에 가깝다. FoundationGrasp는 언어로 주어진 후속 작업까지 고려해 “그 작업을 하려면 어디를 어떻게 잡아야 하는가?”를 평가한다. 이번 주에는 기하 기반 후보 생성을 먼저 이해하고, 선택 논문에서는 semantic knowledge와 geometric knowledge가 후보 순위를 어떻게 바꾸는지 비교한다.

## 다음 주 예고

다음 단계는 **imitation learning과 behavior cloning**이다. 지금까지는 grasp pose라는 중간 목표를 만들고 planner가 실행했다. 다음에는 사람이 보여 준 관측–행동 쌍에서 policy가 카메라 입력을 행동으로 직접 매핑하는 기본 흐름과 distribution shift 문제를 공부한다.

## 그래서 이 논문의 요점과 중요한 점은?

### 핵심 요점

Contact-GraspNet은 관측된 점을 손가락 contact 후보로 사용해 무한한 3D grasp 탐색을 표면에 묶는다. 각 contact에서 rotation, width와 confidence를 예측하면 전체 6-DoF grasp를 복원할 수 있고, 한 번의 추론에서 다양한 후보를 만든다.

### 반드시 기억할 세 가지

1. **Grasp pose는 object pose와 다르다.** 하나의 물체에도 여러 grasp가 있다.
2. **좋은 표현은 학습 공간을 줄인다.** Contact anchor가 translation 회귀를 관측 기하로 대체한다.
3. **Perception score는 실행 가능성을 보장하지 않는다.** 충돌, 역기구학, 재질과 센서 누락을 별도로 점검해야 한다.

### 로봇 비전에서 왜 중요한가

조작용 비전은 장면을 설명하는 데 그치지 않고 행동 가능한 좌표와 방향을 만들어야 한다. Contact-GraspNet은 point-cloud feature를 실제 손가락 접촉과 gripper pose에 직접 연결한다. 동시에 안정적인 집기와 목적에 맞는 집기는 다르다는 한계를 보여 주며, 이후 imitation learning과 vision-language manipulation으로 이어지는 출발점이 된다.
