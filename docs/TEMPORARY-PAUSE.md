# DREX 교육 공유 주소 일시 중단

- 적용 요청일: 2026-11-23
- 대상: https://drex-disaster-training.vercel.app/
- 변경 전 main: 42a426ce610893fa116ac44e82e4dbbd0f60172c
- 방식: vercel.json의 첫 번째 경로 규칙으로 대상 호스트의 모든 경로를 maintenance.html로 보내고 HTTP 503 반환.
- 범위: 홈페이지, command-map.html, practical 하위 경로, api 하위 경로를 포함한 대상 호스트의 요청.
- 다른 프로젝트/배포 호스트는 해당 호스트 조건에 일치하지 않으므로 원래 경로 규칙 사용.
- 원본 훈련 HTML/JavaScript, API 구현, 데이터베이스는 변경하지 않음.
- 캐시 금지 및 검색엔진 noindex 헤더 적용. 기존에 내려받은 복사본·열린 화면을 회수하거나 GitHub 저장소를 비공개로 전환하는 조치는 아님.

## 다시 공개

vercel.json에서 has.type이 host이고 value가 drex-disaster-training\\.vercel\\.app인 첫 번째 유지보수 규칙만 삭제하여 커밋한다. 이후 Vercel 배포 성공과 공개 주소의 정상 응답을 확인한다. 기존 라우팅 규칙은 그대로 보존되어 있으며 maintenance.html은 그대로 두어도 훈련 운영에 영향이 없다. 후속 작업을 보존하기 위해 브랜치 강제 초기화나 전체 프로젝트 삭제를 하지 않는다.
