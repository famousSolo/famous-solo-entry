# 나무랄 데 없는 사람

지인 롤링페이퍼 기반 소셜 디스커버리 웹 서비스 **‘나무’랄 데 없는 사람**을 소개하고, 베타 체험판으로 들어가는 랜딩 페이지입니다.

- 서비스 개요와 핵심 기능 소개
- 휴대폰 화면을 딤 처리하고 단계별로 강조해 숲 · 나의 나무 · 대화 화면 사용법 안내
- 시즌 운영(크리스마스 첫 시즌, 봄·여름·가을 추후 공개), 일정, 안전 장치 안내
- 12월 24일 0시까지 카운트다운

## 실행

빌드 과정 없이 `index.html` 하나로 동작합니다. 브라우저로 바로 열거나 GitHub Pages 같은 정적 호스팅에 올리면 됩니다.

## 기술

- HTML, CSS, 바닐라 JavaScript (단일 파일)
- 폰트: [Pretendard](https://github.com/orioncactus/pretendard) (jsDelivr CDN)

## 배포 (Vercel)

빌드 설정 없이 정적 사이트로 배포됩니다. Vercel에서 이 저장소를 Import하고 Framework Preset은 Other, Build Command와 Output Directory는 비워 두면 됩니다.
