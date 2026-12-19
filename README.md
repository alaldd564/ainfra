# AI_n_fra — 시각장애인을 위한 음성 내비게이션 앱

시각장애인이 화면을 보지 않고도 음성으로 길안내를 받고, 위급할 때 보호자에게 바로 알릴 수 있도록 만든 Flutter 앱입니다. 5인 팀 프로젝트입니다. (2025.04–06)

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 음성 길안내 | 지도 API로 경로를 받고, LLM이 거리·방향·주변 랜드마크·장애물 경고를 담은 짧은 안내 문장을 만들어 TTS로 읽어 줌 |
| 음성 입력 | 목적지를 말로 입력 (speech_to_text) |
| SOS | 긴급 신호 전송, 보호자 앱에 푸시 알림 |
| 보호자 연동 | 보호자가 시각장애인 고유번호를 등록해 연결, 긴급 신호 수신 |
| 화면 접근성 | 저시력 사용자를 위한 고대비 색상 테마와 밝기 설정 |
| 택시 호출 | 현재 위치를 받아 택시 호출 연결 |

홈 화면에서 상·하·좌·우로 스와이프하면 택시·길안내·SOS·설정 화면으로 이동하도록 해, 작은 버튼을 찾지 않아도 쓸 수 있게 설계했습니다.

## 기술

- Flutter (Dart), Provider 상태 관리
- Firebase Auth · Cloud Firestore · Cloud Messaging(푸시) · Storage
- 지도·위치: flutter_naver_map, geolocator, Tmap API
- 음성: flutter_tts, speech_to_text
- LLM 음성 안내 문장 생성 실험 (Python)

## 실행 방법

```bash
flutter pub get
flutter run
```

Firebase 프로젝트 설정 파일(`google-services.json` 등)과 지도·LLM API 키가 필요합니다.

## 담당 (김보련)

- 고대비 색상 테마·밝기 설정 화면 구현 (`lib/screens/right_settings_screen.dart`, `brightness_settings.dart`)
- LLM 기반 음성 안내 프롬프트 설계·테스트: 거리는 미터 단위, 방향 전환 시 랜드마크 언급, 계단·공사 구간 사전 경고, 2~3문장 이내 등 시각장애인 안내 원칙을 프롬프트로 정리 (`lib/llm/`)
