# **Emergency Drone Delivery System**

## Project 목적
1Kg 미만의 물체를 반경 5Km 이내의 거리에 위치한 지점에 안전하게 배달을 한다.

## 동기

## 조원
석한울, 권성준, 최민창

## 금주 활동
- 목적과 방향성 재점검
- 프로토타입 드론의 Hardware Connection Digram 도출
- 프로토타입 드론의 조립
- 자세제어 알고리즘 조사
- ESC Firmware Upload

### 활동 사진
![assemble01](https://github.com/UniverseHan/delivery-drone/blob/master/assemble_01.jpeg)
![assemble02](https://github.com/UniverseHan/delivery-drone/blob/master/assemble_02.jpeg)
![assemble03](https://github.com/UniverseHan/delivery-drone/blob/master/assemble_03.jpeg)

## 차주 계획
- Flight Controller와 ESC간의 통신
- 프로토타입 드론의 비행
- 프로토타입 기체의 가벼운 물체 적제 테스트

## 목표
0. ~~프로토타이핑을 위한 사전조사~~
1. 프로토타입 드론의 수동 비행
2. 프로토타입 드론의 자동 경로 이동
3. 프로토타입 드론의 물체 적재
4. 프로토타입 드론의 물체를 적재한 상태에서 경로 이동
5. 실재 기체에 수화물을 적재한 상태에서 이륙 및 착륙
6. 실재 기체에 수화물을 적재한 상태에서의 100m 이내의 경로 이동
7. 통신거리를 100m이상으로 확장.
8. 경로 상의 미리 정해진 위치에 존재하는 물체의 장애물 회피
9. 정적인 장애물 회피
10. 동적인 장애물 회피
11. 통신두절 상황에서의 미션 수행
12. 베터리가 불충분한 상황에서의 미션 수행
13. 복귀 문제
14. 추락 대비


## 프로토타입 드론의 수동 비행
### 해결해야할 문제들
* 모터의 구동
* 센서 칼리브레이션
* 이륙
* 비행
* 착륙
* 준비
* 조종

### 해결한 문제들
* 프로토타입 드론의 규격 선정
* 프로토타입 드론의 물품 구입
* 프로토타입 드론의 조립
* Motor Control
* ESC(Electric Speed Controller)의 Interfacing

## 프로토타이핑
긴급 운송용 드론의 프로토타입의 목적은 다음과 같다.  
- 드론제작에 필요한 Flight Controller 주요 센서 및 부품들의 사용법을 익힌다.
- Flight Controller와 컴포넌트들 간의 인터페이싱을 학습한다.
- 실재 경로 계획을 활용한 비행을 학습한다.
- 물건을 적재함에 있어 발생되는 문제들을 도출한다.
- 실재 물건을 적재하여서 목적을 달성하기위한 목표 스팩을 얻어 낸다.

## 다음 다이어그램과 같은 기본적인 비행을 프로토타입 드론을 통해 실현한다.
[[https://github.com/UniverseHan/delivery-drone/blob/master/IMG_0702.JPG]]

### 고려사항
* 가격이 저렴해야함
* 재사용 가능한 모듈은 최대한 재사용 가능 해야한다.
* 최대한 간단하게 목적을 달성할 수 있어야 한다.
* 안전해야한다

### 부품 선정
* Flight Controller : pixhwak1
* ESC : BLHeli-s ESC 20A
* BLDC Motor : TAROT2204II
* GPS Module : Ublox M8N GPS Module with compass
* Battery : 3셀 리튬 폴리머 베터리팩
* Telemetry : FPV Radio Telemetry Ground/Air Module
* RC Module : TFR4 SB
* 프로펠러 : 5 X 4.5R
* Frame : 레이싱용 소형 드론 프레임
* Power Module : RC 드론용 파워 모듈

### **Flight Controller**
#### Processor
* 32bit STM32F427 Cortex M4 core with FPU
* 168 MHz
* 256 KB RAM
* 2 MB Flash
* 32 bit STM32F103 failsafe co-processor

#### **Sensors**
* ST Micro L3GD20H 16 bit gyroscope
* ST Micro LSM303D 14 bit accelerometer / magnetometer
* Invensense MPU 6000 3-axis accelerometer/gyroscope
* MEAS MS5611 barometer

### **Hardware Connection Digram**
#### Outter Connection Between FC and modules
[[https://raw.githubusercontent.com/UniverseHan/delivery-drone/master/IMG_0690.JPG]]

#### Drone Motor Connection
[[https://github.com/UniverseHan/delivery-drone/blob/master/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202016-10-05%20%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB%204.48.09.png]]

#### 내부 센서들 블록 선도
[[https://raw.githubusercontent.com/UniverseHan/delivery-drone/master/Sensor_Inner_Schematic.jpg]]


#### Power Module to FC power
![Bettery connection](https://pixhawk.org/_media/users/tutorials/connexions_attopilot-pixhawk.jpg)

## Software
Real Time OS : NuttX OS

### 대략적인 제어 소프트웨어 구성도
[[https://github.com/UniverseHan/delivery-drone/blob/master/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202016-10-05%20%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB%205.54.13.png]]

### 자세 제어 소프트웨어 구성도
[[https://github.com/UniverseHan/delivery-drone/blob/master/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202016-10-05%20%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB%205.54.31.png]]


## Core Algorithms
### 자세 추정(Attitude Estimation)
[[https://github.com/UniverseHan/delivery-drone/blob/master/IMG_0693.JPG]]
위에 인용한 대로, 보통 드론에서 사용되는 센서들은 일반적으로 자이로스코프와 3축 가속도센서로 이루어져 있는데, 이것들을 실제 자세를 측정하는것이 아니라 오직 선가속도와 각속도만 제공하기 때문에 적절한 자세 추정 알고리즘이 필요하다.

보통 오픈소스 프로젝트들에서 많이들 사용하는 자세추정 알고리즘은 일반적으로 EKF(Extended Kalman Filter)라고 불리는 확장된 칼만 필터에 근본을 두고 있다. 이에 더하여서 LCF 알고리즘을 확장한 SO(3) Group알고리즘을 사용한다.

### EKF, LCF and NCF on SO(3) group algorithm
[[https://github.com/UniverseHan/delivery-drone/blob/master/IMG_0694.JPG]]
[[https://github.com/UniverseHan/delivery-drone/blob/master/IMG_0695.JPG]]

### 자세 제어
자세 추정이 완료되면 원하는 자세로의 제어는 일반적인 PID알고리즘과 SAS를 더하여 사용하기로 하였다. 일반적인 PID 피드백 루프를 사용하게 되면 발생하게 되는 문제가 몇가지 있는데 이런 문제를 참조한 논문을 통해서 적용하기로 하였다.

[[https://github.com/UniverseHan/delivery-drone/blob/master/IMG_0696.JPG]]
[[https://github.com/UniverseHan/delivery-drone/blob/master/IMG_0697.JPG]]

### FlightController와 ESC간의 통신
### 경로 계획
planing algorithm이라는 서적을 통해 기본적인 개념을 학습할 예정

## GCS과의 통신이 끊어진 상황에서의 미션 수행
통신 상태가 좋지 않거나 통신 거리가 너무나 먼경우 GCS(Ground Control Station)과 Drone과의 통신이 단절 되는경우가 존재한다. 이를 해결하기 위해서는 드론 스스로의 상황을 판단하고 미션을 수행하여야 하는데 여기서 중요한 점은 상황 인식과 스스로가 얼마나 이동을 하였는지를 판단하여 미션을 수행하는 능력이다. 어느정로 리서치를 하던중 의미있는 논문을 발견하게 되었다.

[[https://github.com/UniverseHan/delivery-drone/blob/master/IMG_0698.JPG]]
[[https://github.com/UniverseHan/delivery-drone/blob/master/IMG_0699.JPG]]
[[https://github.com/UniverseHan/delivery-drone/blob/master/IMG_0700.JPG]]


