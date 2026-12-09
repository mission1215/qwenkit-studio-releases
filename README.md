# QwenKit Studio

내 컴퓨터의 Qwen 모델(Ollama)로 동작하는 데스크톱 AI 앱입니다. 채팅, 코드 작업, 커넥터(MCP), 스킬, 예약 작업을 지원하고, 클라우드 API를 쓰지 않습니다.

이 저장소에는 **설치 파일만** 있어요. [Releases](https://github.com/mission1215/qwenkit-studio-releases/releases/latest)에서 받으세요.

## 설치

| OS | 파일 |
|-|-|
| macOS (Apple 실리콘) | `QwenKit.Studio_<버전>_aarch64.dmg` |
| Windows (64비트) | `QwenKit.Studio_<버전>_x64-setup.exe` 또는 `.msi` |

- **맥**: dmg를 열어 앱을 Applications로 끌어 놓습니다. 개발자 인증서 서명이 없어서 처음 한 번은 Finder에서 앱을 우클릭 → 열기를 눌러야 해요.
- **윈도우**: 처음 실행할 때 SmartScreen 경고가 나오면 "추가 정보" → "실행"을 누르세요.

## 필요한 것

- [Ollama](https://ollama.com) (맥: `brew install ollama`)
- 모델은 앱이 안내하는 대로 받습니다.

윈도우판은 채팅·코드·커넥터가 되고, 예약 작업의 "앱을 닫아도 실행", 맥 알림, 이미지 생성은 맥 전용입니다.
