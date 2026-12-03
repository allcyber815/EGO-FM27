# Extended Graphics Options (EGO) — FM27

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md)

EGO는 Football Manager 27의 기본 그래픽 설정을 확장하여 고급 그래픽 및 성능 조절 기능을 제공하는 모드입니다. 이 저장소는 **바이너리 릴리스만 제공**하며, 소스 코드나 게임 파일은 포함하지 않습니다.

## 설치 방법

1. Football Manager 27을 종료하세요.
2. 아직 설치하지 않았다면 호환되는 BepInEx IL2CPP 로더를 설치하세요.
3. [최신 릴리스](https://github.com/allcyber815/EGO-FM27/releases/latest)에서 ZIP 파일을 다운로드하고 게임 설치 폴더에 압축을 해제하세요.
4. 평소처럼 FM을 실행하세요. 기존 버전에서의 이전 및 롤백 방법은 ZIP 파일에 포함된 INSTALL.txt를 참고하세요.

최초 릴리스는 Windows x64, FM 27.1.1+2511875(Steam 빌드 26797085), BepInEx 6.0.0-be.793 환경을 기준으로 호환성을 검증했습니다.

## 업데이트

EGO 업데이터는 BepInEx 시작 시 본체 모드가 로드되기 전에 한 번만 업데이트를 확인합니다. update.json의 ECDSA P-256 서명, DLL의 정확한 파일 크기와 SHA-256 해시, 지원하는 게임 및 로더의 식별 정보를 검증합니다. 게임 플레이 중에는 주기적으로 네트워크에 접속하지 않습니다. 검증에 실패하면 설치된 DLL은 변경되지 않습니다. 업데이트 옵션 및 이전 버전 복구 기능은 EGO의 모드 설정에서 이용할 수 있습니다.

[릴리스 다운로드](https://github.com/allcyber815/EGO-FM27/releases) · [최신 서명된 업데이트 매니페스트](https://github.com/allcyber815/EGO-FM27/releases/latest/download/update.json)

EGO는 비공식 모드이며 Sports Interactive 또는 SEGA와 관련이 없습니다.
