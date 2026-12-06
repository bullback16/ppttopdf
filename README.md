#  PPT to PDF 변환기

PowerPoint 프레젠테이션 파일(`.ppt`, `.pptx`)을 원본 서식과 폰트를 고품질로 유지하며 깔끔한 PDF 문서로 변환해 주는 반응형 웹 애플리케이션입니다.

최대 100MB 크기의 대용량 프레젠테이션을 지원하며, Windows PC, 안드로이드(Android), 아이폰·아이패드(iOS) 등 모든 디바이스에서 브라우저를 통해 접속하여 즉시 이용할 수 있습니다.

---

##  핵심 기능

1. 대용량 파일 100MB 지원 & 실시간 진행률 표시
2. Windows, Android, iOS 지원
3. RFC 5987 표준 지원으로 한글 파일명이 깨지지 않고 다운로드됨
4. 변환 작업이 완료되면 서버의 임시 파일은 즉시 영구 삭제됨


ppttopdf2/
├── app.py                  # 백엔드 서버 (Flask, LibreOffice 연동, 100MB 처리, 멀티 IP)
├── requirements.txt        # 파이썬 의존성 (Flask, Werkzeug)
├── run.bat                 # 윈도우 원클릭 실행 배치 파일
├── run.ps1                 # PowerShell 실행 스크립트
├── install_libreoffice.bat # LibreOffice 설치 안내 도우미
├── README.md               # 프로젝트 안내 문서
└── static/
    ├── index.html          # 반응형 웹 UI (100MB 업로드 진행률, QR 모달, 미리보기)
    └── qrcode.min.js       # 오프라인 순수 JS QR 코드 생성기
```
