# 🚌 버스ON (BusON) - PWA 지원 GitHub Pages 배포 패키지

실시간 버스 도착 정보, 좌석 혼잡도 및 인터랙티브 벡터 노선 지도를 제공하는 **프로그레시브 웹 앱(PWA)** 패키지입니다.

## 📦 패키지 구조

```text
bus-on-pwa/
├── index.html                        # 메인 웹 애플리케이션 (PWA 메타태그 및 설치 버튼 포함)
├── manifest.webmanifest              # 웹 앱 매니페스트 (홈 화면 설치 및 아이콘 설정)
├── sw.js                             # 서비스 워커 (오프라인 캐싱 및 정적 리소스 관리)
├── .nojekyll                         # GitHub Pages Jekyll 빌드 우회 설정
├── icons/
│   ├── icon-192.png                  # 안드로이드/웹 표준 앱 아이콘 (192x192)
│   ├── icon-512.png                  # 스플래시/고해상도 앱 아이콘 (512x512)
│   ├── icon-maskable-512.png         # 적응형 마스크 지원 아이콘 (512x512)
│   └── apple-touch-icon.png          # iOS Safari 홈 화면 추가용 아이콘 (180x180)
└── .github/
    └── workflows/
        └── deploy-pages.yml          # GitHub Actions 자동 배포 워크플로우
```

## 🚀 GitHub Pages 배포 방법

1. GitHub에서 새 저장소(Repository)를 생성합니다. (예: `bus-on-pwa`)
2. 이 압축 파일의 **모든 파일과 폴더**(`.github`, `icons`, `index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`)를 저장소 루트에 업로드(Push)합니다.
3. 저장소의 **Settings > Pages** 메뉴로 이동합니다.
4. **Build and deployment > Source**에서 **GitHub Actions** (또는 `Deploy from a branch` → `main` / `/ (root)`)를 선택합니다.
5. 배포가 완료되면 발급된 HTTPS 주소(`https://<아이디>.github.io/<저장소명>/`)로 접속합니다.
6. 브라우저 상단의 **[앱 설치]** 버튼이나 모바일 브라우저의 **[홈 화면에 추가]**를 눌러 네이티브 앱처럼 사용할 수 있습니다.
