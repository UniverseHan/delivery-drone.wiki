# 긴급한 상황에서의 운송 시스템

## Project 목적
1Kg 미만의 물체를 반경 5Km 이내의 거리에 위치한 지점에 안전하게 배달을 한다.

## 동기

## 조원
석한울, 권성준, 최민창

## 해결할 문제들
* 모터의 구동
* 비행
* 1 Kg 물체 들기
* 이동
* 경로 계획
* 이동 가능한 거리 측정하기
* 장애물 회피
* 드론과의 통신 두절시 드론의 의사 결정 해결하기
* GPS의 위치 오류시에도 위치를 올바르게 찾아 가기
* 1차 프로토타입 버젼의 드론 조립 및 비행

## 해결한 문제들
* 전원 구성
* Motor Control
* 드론의 조립
* Flight Controller 선정
* ESC(Electric Speed Controller)의 선정
* 프로토타입용 모터의 선정

## Hardware Connection Digram

## Software Diagram

## Details
### FlightController와 ESC간의 통신
### 경로 계획
#### Algorthms
* A-star 알고리즘
* Raycasting Algorithm

### Flight Control Hardward
Pixhawk

### Flight Control Software
Ardupilot
