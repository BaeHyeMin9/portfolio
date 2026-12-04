# 배혜민의 프로젝트 기록

웹 프로그래밍 수업에서 만든 프로젝트를 모았습니다. 처음에는 HTML과 CSS로 자기소개 페이지를 만들었고, 이후에는 JavaScript로 직접 눌러 보고 플레이할 수 있는 앱과 게임을 만들었습니다.

**[포트폴리오 열기](https://portfolio-seven-theta-58.vercel.app/)** · [한 줄 회고 읽기](https://portfolio-seven-theta-58.vercel.app/#retro)

## 프로젝트

포트폴리오에서 웹사이트·게임·앱 버튼을 누르면 해당 분류의 카드만 볼 수 있습니다. 아래 프로젝트 이름을 누르면 각 결과물이 열립니다.

| 프로젝트 | 분류 | 구현하며 배운 점 |
| --- | --- | --- |
| [자기소개서](https://baehyemin9.github.io/Cover_letter/) | 웹사이트 | 시맨틱 태그로 자기소개 글의 구조를 잡고 CSS로 꾸몄습니다. |
| [스터디 모집](https://baehyemin9.github.io/Study_Group/) | 웹사이트 | 스터디 신청 폼을 구성하고 입력 이벤트를 처리했습니다. |
| [카페 랜딩 페이지](https://baehyemin9.github.io/cafe_ondo/) | 웹사이트 | 메뉴 가격표와 신청 폼을 한 페이지에 배치하고, 상단 메뉴로 원하는 구역에 이동하도록 했습니다. |
| [숫자 맞추기 게임](https://baehyemin9.github.io/random-number-guessing-game/) | 게임 | 1부터 100 사이의 수를 뽑고, 추측할 때마다 남은 기회를 한 번씩 줄였습니다. |
| [할 일 목록](https://baehyemin9.github.io/todo-list/) | 앱 | 할 일을 배열로 관리하고, 항목을 추가하거나 완료하면 남은 개수를 갱신했습니다. |
| [퀴즈 게임](https://baehyemin9.github.io/quiz-game/) | 게임 | 문제와 정답을 객체 배열에 담고, 선택한 답을 정답과 비교했습니다. |
| [카페 키오스크](https://baehyemin9.github.io/cafe-kiosk/) | 앱 | 장바구니에 담은 메뉴의 수량과 총금액을 계산했습니다. |
| [행운 뽑기](https://baehyemin9.github.io/lucky-draw/) | 앱 | 버튼을 누르면 무작위로 뽑은 결과를 화면에 표시했습니다. |
| [명함 만들기](https://baehyemin9.github.io/business-card-maker/) | 웹사이트 | 입력한 정보를 명함 형태로 배치하는 연습을 했습니다. |
| [행맨 게임](https://baehyemin9.github.io/hangman-game/) | 게임 | 입력한 글자가 단어에 포함되어 있는지 확인하는 로직을 작성했습니다. |
| [포트폴리오](https://portfolio-seven-theta-58.vercel.app/) | 웹사이트 | 프로젝트 정보를 카드로 표시하고, 분류별로 골라 볼 수 있게 했습니다. |

## 포트폴리오를 만든 방법

- [index.html](./index.html)에 소개, 프로젝트 목록, 회고를 담았습니다.
- [css/style.css](./css/style.css)에서 파스텔 색상과 굵은 테두리로 카드를 구분했습니다. 화면이 좁아지면 소개와 회고가 한 열로 배치됩니다.
- [js/script.js](./js/script.js)의 `projects` 배열을 읽어 카드와 분류 버튼을 만듭니다. 배열에 프로젝트를 추가하면 카드와 분류별 개수도 함께 갱신됩니다.

## 내 컴퓨터에서 열기

1. 저장소 상단에서 **Code → Download ZIP**을 선택하고 압축을 풉니다.
2. 압축을 푼 폴더에서 **index.html**을 브라우저로 엽니다. 별도로 설치할 패키지나 빌드 명령은 없습니다.

공개 사이트는 이 저장소의 `main` 브랜치를 Vercel에 연결해 배포합니다.
