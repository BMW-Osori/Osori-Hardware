# Osori-Hardware

[오!소리(OSORI)](https://github.com/BMW-Osori)의 보행자용 진동 디바이스 자료 저장소입니다. 시연 영상, 제작 사진, 3D 프린트 파일을 모아 두었습니다.

> 동작하는 시제품(프로토타입)입니다. 양산 설계나 안전 인증을 거친 제품이 아니며, 특허는 출원하지 않았습니다.

[![시연 영상](media/osori-demo-thumb.jpg)](media/osori-demo.mp4)

위 이미지를 누르면 시연 영상(23초)이 열립니다. 디바이스와 자동차 모형이 나옵니다.

## 개요

전기차처럼 소리가 작은 차량이 가까이 오면, 보행자가 소리 대신 진동으로 알아차릴 수 있게 돕는 장치입니다. 디바이스(ESP32-C3)가 비콘(Minew MWB01)의 BLE 신호 세기(RSSI)를 읽어 거리를 가늠하고, 가까워질수록 진동을 약하게에서 강하게로 바꿉니다. 시연에서는 비콘을 자동차 모형 안에 넣었습니다. 같은 판단을 BLE로 폰 앱([Osori-FE](https://github.com/BMW-Osori/Osori-FE))에도 보냅니다.

## 구성 부품

| 부품 | 쓰임 |
| --- | --- |
| ESP32-C3 SuperMini | BLE 스캔, 진동 제어 |
| 3V 코인 진동 모터 | 진동 |
| 2N7000 MOSFET, 100Ω·10kΩ 저항 | 모터 구동 회로 |
| TP4056 충전 보드, 380mAh 배터리, 슬라이드 스위치 | 전원과 충전 |
| 3D 프린트 케이스 (68 x 38 x 21mm), 전시용 스탠드 | 외형 |

## 사진

| | |
| --- | --- |
| ![내부](media/device-internals.jpg) | ![ESP32-C3 SuperMini](media/esp32-c3-supermini.jpg) |
| 케이스 내부: ESP32-C3와 직접 납땜한 만능기판 | ESP32-C3 SuperMini |

![부품 배치](media/parts-layout.jpg)

## 폴더

- `media/`: 시연 영상과 제작 사진
- `3d-print/`: 케이스·뚜껑·스탠드 STL, v5 슬라이싱 파일(`.3mf`), 배치 미리보기

## 3D 프린트

`bottom_case.stl`(케이스), `top_lid.stl`(뚜껑), `display_stand.stl`(스탠드)를 출력합니다. `BMW_OSORI_v5_sliced.gcode.3mf`는 v5 모델의 슬라이싱 파일이고 `plate_preview.png`는 출력판 배치 미리보기입니다.

## 펌웨어와 배선

펌웨어(Arduino, NimBLE-Arduino 1.4.3)와 배선, RSSI 문턱값은 [Osori-FE/device/osori_badge](https://github.com/BMW-Osori/Osori-FE/tree/main/device/osori_badge)에 있습니다.

## 한계

- 한 벌만 제작했고 장시간 시험은 하지 않았습니다.
- RSSI로 거리를 대략 가늠하는 방식이라 정확한 거리는 알 수 없습니다.

## 함께 쓰는 저장소

| 저장소 | 역할 |
| --- | --- |
| [Osori-Hardware](https://github.com/BMW-Osori/Osori-Hardware) | 디바이스 자료 (이 저장소) |
| [Osori-FE](https://github.com/BMW-Osori/Osori-FE) | 앱 (Flutter), 디바이스 펌웨어 |
| [Osori-BE](https://github.com/BMW-Osori/Osori-BE) | 백엔드 (Spring Boot, PostgreSQL) |
| [Osori-Presentation](https://github.com/BMW-Osori/Osori-Presentation) | 시연 사이트와 AI 서비스 |
| [Osori-QWEN](https://github.com/BMW-Osori/Osori-QWEN) | 채팅 모델 튜닝 (Qwen2.5-3B) |

프로젝트 소개와 진행 과정은 [BMW-Osori 조직 페이지](https://github.com/BMW-Osori)에 있습니다.
