###### 🏆 성신여대 ToI 4기 컨퍼런스 대상

# AI·V2I 기반 스쿨존 사각지대 보완 시스템


  <img width="1672" height="941" alt="모형 사진" src="https://github.com/user-attachments/assets/c5108056-7396-4e99-8b06-ec1abd6e83c0" />



<br>
<br>

---


## 프로젝트 개요

어린이 보호구역 내 불법 주정차 차량은 운전자의 시야를 제한하고, 사각지대에서 발생하는 보행자 사고의 위험을 높인다. 기존 차량 중심의 위험 감지 방식은 운전자의 시야와 차량 센서의 감지 범위에 의존한다는 한계가 있다.

이에 본 프로젝트는 도로 인프라(RSU)가 보행자의 접근과 불법 주정차를 감지하고, 차량 단말기(OBU)에 위험 정보를 전달하는 V2I 기반 사각지대 보완 시스템을 제안한다.

초음파 센서로 직접 수집한 거리 시계열 데이터를 기반으로 1D-CNN 보행자 행동 분류 모델을 구축하고, Raspberry Pi 4와 Arduino UNO를 활용하여 위험 판단부터 차량 감속 및 정지까지의 과정을 미니어처 환경에서 구현하였다.

<br>

<img src="assets/demo.gif" height="230" alt="시연 GIF">

<br>

---

## 주요 기능


<br>

- **어린이 보호구역 진입 감지** — RGB 센서로 구역 진입을 감지해 차량 자동 감속
- **보행자 거리 수집** — 초음파 센서로 보행자 거리 시계열 데이터를 실시간 수집
- **보행자 행동 분류** — 1D-CNN 모델로 보행자 행동을 정지 / 접근 / 이탈로 분류
- **불법 주정차 감지** — 초음파 센서로 불법 주정차 차량 감지
- **위험 판단** — 보행자 접근 및 불법 주정차 정보를 결합해 위험 상황 판단
- **실시간 위험 신호 전달** — V2I 무선 통신으로 위험 신호를 차량에 전달
- **운전자 위험 안내** — OLED 디스플레이와 음성으로 운전자에게 위험 안내
- **차량 자동 정지** — 위험 신호 수신 시 차량 자동 정지

<br>

---

## 하드웨어 구성

<br>


<table>
  <tbody>
    <tr align="center">
      <td><img width="300" height="250" alt="인프라" src="https://github.com/user-attachments/assets/491c2162-b986-428f-b9f8-db05c7cb0d53" /></td>
      <td><img width="300" height="250" alt="단말기" src="https://github.com/user-attachments/assets/ba6a9cd2-fb04-4dd9-8ea9-e47c693d969c" /></td>
      <td><img width="300" height="250" alt="RC카" src="https://github.com/user-attachments/assets/7a882f06-5f2d-476b-80cd-7b3d0dfdf1ff" /></td>
    </tr>
    <tr align="center">
      <td><b>도로 인프라 (INFRA)</b></td>
      <td><b>차량 단말기 (OBU)</b></td>
      <td><b>RC카 (Vehicle)</b></td>
    </tr>
    <tr align="center">
      <td>보행자 행동 분류 및 위험 판단</td>
      <td>위험 신호 수신 및 운전자 안내</td>
      <td>보호구역 인식 및 차량 제어</td>
    </tr>
  </tbody>
</table>


<br>

---

## 시스템 구조

<br>

![시스템 구조도](assets/architecture.png)

<br>

---

## 동작 흐름

<br>


1. RGB 센서를 통해 어린이 보호구역 진입 감지
2. RC카 자동 감속 및 차량 단말기 보호구역 진입 안내
3. 도로 인프라의 초음파 센서를 통해 보행자 거리 데이터 수집
4. 1D-CNN 모델을 활용한 보행자 행동 분류
5. 별도의 초음파 센서를 활용한 불법 주정차 감지
6. 보행자 접근 및 불법 주정차 조건을 결합한 위험 판단
7. HC-12 무선 통신을 통한 차량 단말기 위험 신호 전달
8. 차량 단말기 음성 및 화면 경고, RC카 자동 정지

<br>


| 불법 주정차 | 보행자 행동 | 위험 판단 | 전송 신호 |
|:---:|:---:|:---:|:---:|
| 미감지 | 전체 | 정상 | `N` |
| 감지 | 정지 | 정상 | `N` |
| 감지 | 이탈 | 정상 | `N` |
| 감지 | 접근 | 위험 | `D` |


<br>

---

## 데이터 수집 및 전처리

<br>

###  1. 데이터 수집 환경

| 항목 | 내용 |
|---|---|
| 수집 센서 | 초음파 센서 |
| 수집 방식 | 실제 물체 이동 기반 거리 측정 |
| 시나리오 수 | 100개 |
| 시나리오 길이 | 20초 |
| 샘플링 주파수 | 20Hz |
| 샘플링 간격 | 0.05초 |
| 시나리오당 샘플 수 | 400개 |
| 측정 범위 | 3~150cm |
| 이동 단위 | 25cm |
| 이동 속도 기준 | 메트로놈 120BPM |

<br>

###  2. 행동별 데이터 수집 기준

| 행동 | 라벨 | 수집 기준 |
|:---:|:---:|---|
| 정지 | 1 | 물체의 위치 유지 |
| 걷기 | 2 | 25cm당 3초 (6박) |
| 뛰기 | 3 | 25cm당 1초 (2박) |
| 이탈 | 4 | 센서로부터 멀어지는 방향으로 이동 |

<br>

###  3. 데이터 전처리

- 시나리오별 거리 시계열 및 행동 라벨 저장
- 거리 측정값 정규화
- 40샘플(2초) 단위 시계열 윈도우 구성
- 유효 샘플과 패딩을 구분하기 위한 마스크 채널 추가
- 걷기와 뛰기 클래스를 접근 클래스로 통합
- 최종 3클래스 분류 데이터 구성 (정지 / 접근 / 이탈)

<br>


---

## 모델 구조

<br>

### 1. 1D-CNN

| 항목 | 내용 |
|---|---|
| 모델 | 1D-CNN |
| 입력 크기 | (Batch, 2, 40) |
| 입력 채널 | 거리 시계열, 유효 샘플 마스크 |
| 윈도우 크기 | 40샘플 (20Hz, 2초) |
| 출력 클래스 | 정지(0), 접근(1), 이탈(2) |
| 추론 환경 | Raspberry Pi 4 (CPU) |

<br>

### 2. Network Architecture

| Layer | Configuration |
|---|---|
| Input | 2 × 40 |
| Conv1d | 2 → 32, Kernel Size = 5 |
| Activation | ReLU |
| Conv1d | 32 → 64, Kernel Size = 5 |
| Activation | ReLU |
| Pooling | AdaptiveAvgPool1d(1) |
| Flatten | 64 |
| Dropout | 0.3 |
| Linear | 64 → 3 |

<br>

---

## 모델 성능


<br>

<table width="100%">
  <tr>
    <th width="220">Metric</th>
    <th width="130">Score</th>
    <td width="30" rowspan="6">&nbsp;</td>
    <th width="180">실제 / 예측</th>
    <th width="110">정지</th>
    <th width="110">접근</th>
    <th width="110">이탈</th>
    <th width="110">Recall</th>
  </tr>
  <tr align="center">
    <td>Accuracy</td>
    <td>87.4%</td>
    <td>정지</td>
    <td><b>2246</b></td>
    <td>259</td>
    <td>65</td>
    <td>87.4%</td>
  </tr>
  <tr align="center">
    <td>Approach Recall</td>
    <td>88.9%</td>
    <td>접근</td>
    <td>258</td>
    <td><b>2061</b></td>
    <td>0</td>
    <td>88.9%</td>
  </tr>
  <tr align="center">
    <td>Macro F1-score</td>
    <td>87.6%</td>
    <td>이탈</td>
    <td>47</td>
    <td>112</td>
    <td><b>847</b></td>
    <td>84.2%</td>
  </tr>
  <tr align="center">
    <td colspan="2"></td>
    <td>Precision</td>
    <td>88.0%</td>
    <td>84.7%</td>
    <td>92.9%</td>
    <td>-</td>
  </tr>
  <tr>
    <th colspan="2" align="center">성능 평가</th>
    <th colspan="5" align="center">Confusion Matrix</th>
  </tr>
</table>

<br>

---

## 기술 스택

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)

<br>

---

## 부록
[AI,V2I 기반 스쿨존 안전 시스템.pdf](https://github.com/user-attachments/files/36567443/AI.V2I.pdf)



