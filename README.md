# 음악 영수증 메이커 v4

스트리밍 감상 기록을 영수증 모양 이미지로 만들어 주는 웹 앱입니다. 파일 하나(`index.html`)로 동작하며, 설치 없이 브라우저에서 바로 씁니다.

- 사용 주소: https://salong24cat.github.io/music-receipt/

## 기능

- Apple Music 개인정보 CSV, Spotify 확장 기록 JSON, Last.fm CSV, YouTube 시청기록 JSON, ArchiveTune 백업(.backup) 등에서 감상 목록 읽기
- 스크린샷 OCR 보조 읽기, 직접 붙여넣기
- 상위 5/10/20곡, 58mm·80mm 폭, 카페 영수증/심플 스타일
- 영수증 PNG 저장, 인쇄

## 개인정보

모든 처리는 브라우저 안에서만 이루어집니다. 올린 파일이 서버로 전송되지 않으며, 목록은 브라우저 저장소(localStorage)에만 남습니다. OCR·백업 읽기에 쓰는 라이브러리(jsDelivr CDN)만 인터넷에서 불러옵니다.
