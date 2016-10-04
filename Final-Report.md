# 긴급한 상황에서의 운송 시스템

## Project 목적
1Kg 미만의 물체를 반경 5Km 이내의 거리에 위치한 지점에 안전하게 배달을 한다.

## 동기

## 조원
석한울, 권성준, 최민창

## 목표
1. 프로토타입 드론의 수동 비행
2. 프로토타입 드론의 자동 경로 이동
3. 프로토타입 드론의 물체 적재
4. 프로토타입 드론의 물체를 적재한 상태에서 경로 이동
5. 실재 기체에 수화물을 적재한 상태에서 이륙 및 착륙
6. 실재 기체에 수화물을 적재한 상태에서의 100m 이내의 경로 이동
7. 실재 기체에 1kg의 수화물을 적재한 상황에서의 1Km이내의 경로 이동
8. 경로 상의 미리 정해진 위치에 존재하는 물체의 장애물 회피
9. 움직이지 않는 정적인 상태의 장애물 회피
10. 천천히 이동하는 동적인 장애물 회피
11. 빠르게 이동하는 장애물 회피
12. 이동하는 여러개의 장애물 회피
13. Ground Station과의 통신이 두절된 상황에서의 미션 수행
14. 베터리가 불충분한 상황에서의 미션 수행
15. 복귀 문제
16. 추락 대비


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
