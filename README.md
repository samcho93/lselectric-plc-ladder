# LS ELECTRIC PLC Ladder AI Agent & 2D Simulator (PWA)

Gemini API 키를 입력하여 LS산전(LS ELECTRIC, XGB / XGK / XGT) PLC 래더 다이어그램과 XG5000 니모닉(IL) 코드를 자동 생성하고, 2D 제어반(푸시버튼, 셀렉터 스위치, 센서, 파일럿 램프) 및 설비 씬(컨베이어/실린더, 3상 모터, 급수 탱크)에서 즉시 테스트할 수 있는 PWA 웹 애플리케이션입니다.

## 포함 파일
- `index.html`: 메인 애플리케이션 (LS산전 래더 에이전트 + 실시간 PLC 스캔 엔진 + 2D 시뮬레이터)
- `manifest.json`: PWA 앱 설치 매니페스트
- `sw.js`: 오프라인 캐싱용 Service Worker
- `icon.svg`: PWA 벡터 앱 아이콘

## 실행 및 배포 방법
1. **로컬 실행**: VS Code의 `Live Server` 확장 프로그램이나 Python 간이 서버(`python -m http.server 8080`)로 폴더를 열면 PWA 설치 및 모든 기능이 정상 동작합니다.
2. **웹 호스팅 / GitHub Pages**: 압축을 푼 4개 파일을 저장소 루트에 업로드하면 HTTPS 환경에서 즉시 데스크톱/모바일 앱으로 설치할 수 있습니다.
