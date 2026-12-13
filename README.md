# 어린이 놀이터 (kids-playground)

초등학생용 게임과 학습 자료를 한 사이트에 차곡차곡 추가하는 정적 웹 프로젝트입니다. 첫 게임으로 마방진 탐험대(1~6학년)가 포함되어 있습니다. 다른 게임은 아직 구현되지 않았습니다.

## Cursor에서 실행

1. ZIP을 풀고 Cursor의 Open Folder로 이 폴더를 엽니다.
2. 터미널에서 `python3 -m http.server 8000`을 실행합니다.
3. 브라우저에서 `http://localhost:8000`을 엽니다. 종료하려면 터미널에서 Ctrl+C를 누릅니다.

빌드, npm 설치, 서버 데이터베이스가 필요하지 않습니다. 게임 기록은 해당 브라우저의 localStorage에만 저장됩니다. 다른 기기와 자동 동기화하지 않습니다.

## GitHub Pages에 배포 (처음 한 번)

1. GitHub에서 `kids-playground` 저장소를 만듭니다. GitHub Free의 일반 Pages를 쓰려면 Public으로 선택합니다. 개인 정보는 저장소나 게임에 넣지 않습니다.
2. 이 폴더 **내부**의 파일 및 숨김 파일을 저장소의 루트에 넣습니다. 이미 README가 있는 저장소라면 clone한 후 파일을 복사하는 편이 안전합니다.
3. Cursor의 Git 기능으로 변경사항을 커밋하고 main 브랜치로 push합니다.
4. GitHub 저장소의 Settings → Pages → Build and deployment → Source: Deploy from a branch → main / (root) → Save.
5. Pages 화면에서 배포 성공 후 표시되는 URL을 확인합니다. 보통 `https://<GitHub-ID>.github.io/kids-playground/` 형태입니다.

이후에는 Cursor에서 파일을 수정한 뒤 commit/push하면 자동으로 배포됩니다. 실제 배포 URL과 성공 여부는 GitHub에서 확인해야 합니다. GitHub Pages는 기본적으로 인터넷에 공개됩니다.

공식 안내: https://docs.github.com/ko/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## 새 게임 추가

`games/<game-name>/index.html`에 새 게임을 추가하고 루트 `index.html`에 링크를 연결하세요. 기존 게임 파일은 수정 요청이 없으면 유지합니다.

예시 Cursor 요청: “기존 사이트 구조를 유지하면서 수식 신호등 게임을 games/math-traffic-light/에 추가해 줘. 초등 1~6학년 난이도를 만들고 아이패드에서 터치로 조작할 수 있게 해 줘. 홈 화면에 링크를 연결하고 기존 마방진의 동작이 바뀌지 않았는지 확인해 줘.”
