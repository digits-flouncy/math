# 수학 탐험대 🧮

초등 3·4학년 수학 활동 모음입니다(큰딸용 중학 일차식 활동도 하나 있음). 아이패드 13인치 가로에서 스크롤 없이 한 화면에 보이도록 만들고, 맥과 아이폰도 지원합니다. GitHub Pages로 서비스됩니다: https://digits-flouncy.github.io/math/

## 폴더 구조

```
index.html                       메인 페이지 (활동 카드 목록)
3-2/                             3학년 2학기
  01-multiplication/             1단원 곱셈
    animal-legs.html             다리가 몇 개? (돼지와 오리)
  02-division/                   2단원 나눗셈
    division.html                ?t=tens 두 자리 수 나누기 · ?t=rem 나머지 나눗셈 · ?t=three 세 자리 수 나누기
  04-capacity-weight/            4단원 들이와 무게
    measure.html                 ?t=convert 단위 바꾸기 · ?t=calc 들이와 무게 계산 · ?t=unit 알맞은 단위
  05-fractions/                  5단원 분수
    fraction-pizza.html          분수 탐험 (피자)
    fraction-part-whole.html     개구리 묶음 분수
    fraction-more.html           ?t=length 분수만큼의 길이 · ?t=kinds 가분수와 대분수 · ?t=compare 분수 크기 비교
  06-picture-graphs/             6단원 그림그래프
    picture-graph.html           ?t=read 읽기(알아보기) · ?t=make 그리기(나타내기) · ?t=use 해석하기 · ?t=table 표 완성하기
4-1/                             4학년 1학기
  01-angles/angle.html           1단원 각도: ?t=measure 각도기로 재기 · kind 예각과 둔각 · calc 합과 차 · tri 삼각형의 모르는 각 · quad 사각형의 모르는 각
  02-big-numbers/big.html        2단원 큰 수: ?t=man 만 알아보기 · place 자릿값 · read 큰 수 읽기 · skip 뛰어 세기 · compare 크기 비교
  03-moving-shapes/move.html     3단원 평면도형의 이동: ?t=point 점의 이동 · slide 밀기 · flip 뒤집기 · turn 돌리기 · combo 뒤집고 돌리기
  04-multiply-divide/muldiv.html 4단원 곱셈과 나눗셈: ?t=tens 곱하기 몇십 · mul 곱하기 몇십몇 · divtens 몇십으로 나누기 · div1 몫이 한 자리 · div2 몫이 두 자리
  05-patterns/pattern.html       5단원 규칙 찾기: ?t=shape 모양의 배열 · table 수 배열표 · eq 등호가 있는 식 · calc 계산식의 배열 · calendar 달력과 계산기
  06-bar-graphs/bar.html         6단원 막대그래프: ?t=parts 알기 · read 읽기 · compare 막대 비교 · draw 그리기 · table 표 완성하기
middle/
  01-distributive/distribute.html  중학 일차식 분배법칙 괄호 풀기 (공통 틀을 쓰지 않는 독립 페이지)
shared/
  tamheom.css                    모든 활동이 같이 쓰는 모양 (색, 버튼, 키패드, 연잎 진행 표시)
  tamheom.js                     모든 활동이 같이 쓰는 진행 틀 (아래 참고)
docs/
  autism-teaching-guide.md       활동을 만들 때 따르는 교육 가이드
  plan.md                        계획: 끝난 것, 지금 있는 활동, 정해진 규칙, 다음 할 일
src/                             옛 주소 → 새 주소로 자동 이동하는 페이지만 있음 (지우지 마세요)
```

폴더 이름은 `<학년>-<학기>/<단원 번호 두 자리>-<주제>/` 입니다. 다음 학기는 `4-2/01-.../` 처럼 이어 붙입니다. 활동 하나에 여러 문제 종류가 있으면 주소 끝 `?t=` 로 고릅니다.

## 새 활동 추가하기

1. 단원 폴더(`<학년>-<학기>/<번호>-<주제>/`)에 HTML 파일 하나로 만듭니다. 새 단원이면 폴더를 새로 만듭니다.
2. 경로는 항상 **상대 경로**로 씁니다. 활동 페이지에서 메인으로 가는 링크는 `../../index.html` 입니다.
   (`/`로 시작하는 절대 경로는 Pages 주소 `/math/` 아래에서 깨집니다.)
3. 공통 틀을 씁니다: `<link rel="stylesheet" href="../../shared/tamheom.css">`, `<script src="../../shared/tamheom.js"></script>` 다음에 `Tamheom.activity({...})`. 기존 활동이 예시입니다. `shared/` 파일을 고치면 모든 활동 페이지의 `?v=` 숫자(지금 23)를 하나 올려 주세요. 아이패드가 예전 파일을 기억하지 않고 새 파일을 받습니다.
4. `index.html`의 `COURSES` 목록에서 해당 단원의 `acts`에 활동을 추가합니다. 메인은 학기 → 단원 → 활동 순서로 고릅니다.
5. 파일을 옮길 때는 옛 위치에 `src/` 안의 파일처럼 자동 이동 페이지를 남겨 둡니다.

## 공통 틀 (shared/tamheom.js)

`docs/autism-teaching-guide.md`를 모든 활동에 똑같이 적용하는 틀입니다.

- **같은 순서:** 시작 화면 → 짧은 설명(예시 1개) → 문제 → 끝 화면(개구리 스티커)
- **연잎 진행 표시:** 몇 문제 남았는지 항상 보이고, 맞히면 개구리가 다음 연잎으로 뜀
- **음성 칭찬:** 정답이면 "잘했어!", "훌륭해!", "대단해!" 중 무작위로 브라우저 기본 목소리가 말함. 가끔 무엇을 잘했는지도 말함
- **개구리 친구:** 문제 화면 왼쪽 아래 연잎 위 개구리. 안내·칭찬은 개구리 말풍선으로 잠깐 뜨고, 정답이면 웃으며 폴짝, 틀리면 놀란 얼굴
- **틀렸을 때:** 빨간 X나 "땡" 대신 차분한 문구와 힌트. 두 번째에는 풀이를 그림으로 보여 주고 직접 맞히고 넘어감
- **난이도 3단계:** 어른 설정에서 시작 단계를 고름. 바로 3번 맞히면 한 단계 올라가고, 한 문제를 2번 틀리면 다음 문제가 한 단계 내려감 (둘 다 끌 수 있음)
- **복습:** 틀린 문제는 1일 → 3일 → 7일 뒤 다음 시작 때 먼저 나옴
- **화면 키패드:** 아이패드 키보드가 화면을 가리지 않음. 시간 제한 없음
- **어른 설정(⚙️, 시작 화면):** 시작 단계, 문제 수, 설명 보기, 힌트 대기 시간, 소리, 활동별 선택(예: 문제 종류), 날짜별 기록

설정과 기록은 그 기기의 브라우저에만 저장됩니다. 칭찬 녹음 파일도 어른 설정에서 기기에만 넣고 저장소에는 올리지 않습니다.

계획과 정해진 화면 규칙은 `docs/plan.md`에 있습니다.
