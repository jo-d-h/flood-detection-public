# AI 기반 지능형 침수 감지 및 도로 안전 관리 시스템

지하차도 카메라 사진을 AI가 **정상·주의·경고·위험**으로 판정하면, 관리자에게 경보를 보내고 대응까지 기록하는 시스템입니다.

> 4인 팀 캡스톤 · 2026년 2학기 · **조동현: 백엔드, DB, Azure 운영 담당**

![Java 17](https://img.shields.io/badge/Java%2017-B45309?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3F6212?style=flat-square&logo=springboot&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square) ![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)

[![개발 기록 velog](https://img.shields.io/badge/velog-%EA%B0%9C%EB%B0%9C%20%EA%B8%B0%EB%A1%9D-087F5B?style=flat-square&logo=velog&logoColor=white)](https://velog.io/@dhcho/series/Capstone-Project)

![수조에 물을 채우자 관제 화면의 단계가 주의, 경고, 위험으로 올라가는 모습](https://velog.velcdn.com/images/dhcho/post/3ca3f0e3-eda0-4c44-8772-b865078a4115/image.jpg)

수조에 물을 채우자 단계가 **주의 → 경고 → 위험**으로 차례로 확정된 화면입니다.

## 🏆 수상

| 대회 | 결과 | 상장 |
| :--- | :--- | :--- |
| 동의대학교 콜라보 프로젝트 경진대회 (전시부문) | **최우수상** · 2026.11.26 | [상장 보기](awards/award-collabo.jpg) |
| 2026학년도 캡스톤 디자인 경진대회 | **최우수상** · 2026.12.09 | [상장 보기](awards/award-capstone.jpg) |

팀원의 개인정보는 가렸습니다.

## 🗺️ 시스템 구조

![시스템 구조도](images/architecture.png)

1. 라즈베리파이가 약 3초마다 사진을 찍어 Azure로 보냅니다.
2. AI 서버가 사진마다 수위 단계를 판정합니다.
3. Spring Boot가 연속된 판정을 확인해 단계를 확정하고, 경보와 이메일을 만듭니다.
4. 관리자는 대시보드에서 영상과 경보를 보고 확인·차단 조치를 기록합니다.

## 🙋 담당한 일

| 구분 | 내용 |
| :--- | :--- |
| **단독** | 단계 확정·경보·이메일, DB 설계와 API, 라즈베리파이 → Azure 전송, 서버 배포·운영 |
| **공동** | 시연용 수조 제작, 카메라 설치, 학습 사진 촬영, 대시보드 API 연동·배포 |
| **팀원** | AI 판정 모델(YOLO·OpenCV), 대시보드 화면, LLM 보고서 생성 |

### 1. 사진 한 장을 그대로 믿지 않는 단계 확정

물결이나 반사 때문에 사진 한 장의 판정은 틀릴 수 있습니다.

- 같은 단계가 **상향 4장, 하향 5장 연속**일 때만 단계를 바꿉니다.
- 분석 실패, 신뢰도 0.6 미만, 촬영 후 10초가 지난 사진이 오면 세던 장수를 처음부터 다시 셉니다.
- 판단할 수 없을 때는 정상으로 되돌리지 않고, 마지막 확정 단계를 유지하면서 "영상 확인 필요"를 표시합니다.
- 사진 저장, 단계 판단, 경보 생성을 한 트랜잭션으로 묶고, 같은 시설의 판단은 순서대로 처리합니다.

![연속 판정으로 단계를 확정하는 방식](https://velog.velcdn.com/images/dhcho/post/3b78bc68-a667-487a-9f50-420c2e2bd13e/image.png)

### 2. 중요한 경보를 놓치지 않는 이메일

같은 메일이 반복되면 정작 중요한 경보를 놓치기 쉽습니다.

- 역할마다 받는 단계를 나눴습니다. 관리자는 주의부터, 현장 담당자는 경고부터, 유관 기관은 위험만 받습니다.
- 30분 안의 중복 발송을 막되, 새 사건의 첫 위험 경보는 예외로 보냅니다.
- 메일은 DB에 먼저 예약하고 별도 작업이 발송합니다. 메일 서버 문제가 단계 판단에 영향을 주지 않습니다.
- 운영 기록 기준 **발송 21건, 중복 억제 10건, 실패 0건**입니다. (2026.11.23 조회)

### 3. 판정부터 조치까지 이어지는 DB와 시설별 권한

- 판정 → 위험 평가 → 경보 → 조치 → 알림 이력을 하나의 사건으로 추적하도록 MySQL 스키마를 설계했습니다.
- 물리 센서를 빼고 카메라만 쓰기로 하면서 DB를 다시 설계했고, 변경 과정을 V001~V012 마이그레이션으로 남겼습니다.
- 사용자는 배정된 시설만 볼 수 있고, 차단 조치와 보고서 생성은 관리자만 할 수 있습니다.

### 4. 노트북 없이 돌아가는 전송과 운영

처음에는 사진이 노트북을 거쳐, 노트북이 꺼지거나 IP가 바뀌면 전송이 멈췄습니다.

- 라즈베리파이가 Azure에 직접 접속하도록 바꿔 노트북을 없앴습니다.
- 사진은 HTTPS와 장치별 인증으로, 영상은 SSH 터널로 보냅니다.
- systemd가 서비스를 다시 시작하고, 인터넷이 끊기면 다른 Wi-Fi로 자동 전환합니다.
- Wi-Fi 단절과 재부팅 후 사람 손 없이 복구되는 것을 확인했습니다.

## 📷 전시 모습

![경진대회 전시: 지하차도를 대신한 수조, 카메라와 라즈베리파이, 관제 화면](https://velog.velcdn.com/images/dhcho/post/a70e1daf-f04b-4fa6-bf7f-cd6622e611b8/image.jpg)

왼쪽부터 지하차도를 대신한 수조, 카메라와 라즈베리파이, 관제 화면입니다.

> 팀 프로젝트라 소스 코드는 비공개이며, 이 저장소에는 프로젝트 소개와 담당 내용만 정리했습니다.
