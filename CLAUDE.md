# 악양RUN!!

초등 3~6학년용 웹 게임. 이 폴더의 모든 작업은 아래 규칙을 따른다.

## 작업 규칙

### 파일 구성
- `index.html` 파일 하나에 HTML, CSS, JavaScript를 모두 넣는다.
- 외부 라이브러리, 이미지 파일, 웹 폰트는 쓰지 않는다.
- 그림은 모두 Canvas로 직접 그린다.
- 예외: 캐릭터 스프라이트(달리기 `Character_running_animation_loop_c271570f.mp4` 영상에서 뽑은 10장, 점프 `charater(run4).png`, 미끄럼 `charater(sliding).png`, 비행 `charater(fly).png`), 엔딩 악양루 그림(`akyangru.png`), 메기 메롱이 그림(`megi.png`), 봄·여름·가을 배경 그림(`spring1.png`~`spring4.png`, 봄 흰 계단과 문 `sky door.png`, `summer1.png`~`summer4.png`, `fall1.png`~`fall4.png`), 데크 계단 그림(`deku1.png`~`deku3.png`, 꼭대기 기다림의 종 `bell2.png`, 달 모양 의자 `moon bench.png`), 하늘길 배경 그림(`sky1.png`~`sky3.png`, `sky1.png`에 그려진 구름은 지우고 씀), 하늘길 흰 구름·꽃잎 구름(`sky clouds.png`, 블렌더 `sky clouds.blend`에서 뽑음), 엔딩 배경 그림(`ending1.png`~`ending2.png`), 꽃 그림(`poppy flower.png`, `lotus.png`, `cosmos.png`, `pink muhly.png`), OX 관문 그림(`gateDeck.png`, `springO.png`·`springX.png`, `summerO.png`·`summerX.png`, `fallO.png`·`fallX.png`), 첫 화면 그림(`title.png`, `logo.png`), 뱃노래 리듬 구간 그림(노래비 `boat girl1.png`, 배 `boat girl2.png`, 핑크뮬리 배경 `boat girl3.png`), 달리기 놀거리 그림(악양 아이템 `power items.png.png`(바람개비는 지우고 방울만 씀), 바람개비 회전 `pinwheel spin.png`(블렌더 `pinwheel.blend`에서 뽑은 24장), 글자 금화 회전 `letter coin spin.png`(블렌더 `letter coin.blend`에서 뽑은 16장×4글자), 꽃바람 발판 `flower pad.png.png`, 꽃잎 구름 `petal cloud.png.png`, 메롱이 물줄기 `water jet.png.png`, 허수아비 `scarecrow.png.png`, 짚단 `straw bale.png.png`, 나뭇가지 `branch.png.png`, 백로 `heron.png.png`)은 줄여서 `index.html` 맨 아래 `<script>` 안에 data URL로 넣어 쓴다. 게임은 PNG 파일 없이 `index.html` 하나로 돌아가야 한다. 그림을 불러오기 전에는 Canvas로 그린 예전 그림을 쓴다.
- 예외: 게임 글꼴은 배민 한나체 11년(`BMHANNA_11yrs_ttf.ttf`)을 WOFF로 줄여 `index.html` 맨 아래 `<script>` 안에 data URL로 넣어 쓴다. 인터넷에서 글꼴을 불러오지 않는다. 글꼴을 불러오기 전에는 기기 기본 글꼴로 보인다.
- 예외: 엔딩 영상(`ending.mp4`)은 960×540으로 줄여 `index.html` 맨 아래 `<script>` 안에 data URL로 넣고, 악양루 도착 장면 다음·결과 화면 전에 Canvas에 그려 한 번 튼다. 영상을 틀 수 없으면 바로 결과 화면으로 넘어간다.

### 화면
- Canvas 기준 크기는 **960×540**이다.
- 화면 크기에 맞게 비율을 유지하며 확대·축소한다.

### 움직임
- `requestAnimationFrame`과 프레임 시간(delta) 기준으로 계산한다. (컴퓨터 속도와 관계없이 같은 빠르기로 움직여야 한다.)

### 입력
- `pointerdown`: 터치·마우스
- `keydown`: 스페이스, 위 화살표(ArrowUp), P(일시정지), 아래 화살표(ArrowDown: 봄·여름·가을 달리기 구간은 미끄럼, 뱃노래 리듬 구간은 아래쪽 줄), 데크 계단 구간에서만 왼쪽·오른쪽 화살표(ArrowLeft, ArrowRight)
- 봄·여름·가을 달리기 구간의 터치·마우스는 화면 오른쪽 절반 = 점프, 왼쪽 절반을 누르고 있는 동안 = 미끄럼으로 받는다.
- 데크 계단 구간의 터치·마우스는 화면 왼쪽 절반 / 오른쪽 절반으로 나눠 받는다.
- 뱃노래 리듬 구간 '보통'은 화면 왼쪽 절반 = 위쪽 줄(↑), 오른쪽 절반 = 아래쪽 줄(↓·스페이스)로 받는다. '쉬움'은 한 줄이라 아무 곳이나 누른다.

### 퀴즈
- 퀴즈 문제는 `<script>` 맨 위의 `QUIZ` 배열에 모아 둔다.
- 선생님이 코드를 몰라도 문제·보기·정답을 쉽게 고칠 수 있게, 형식을 단순하게 하고 사용법 주석을 붙인다.

### 개인정보
- 학생 이름 등 개인정보는 저장하지 않는다.
- `localStorage`에는 **최고 점수만** 저장한다.

### 진행 방식
- 한 번에 요청한 단계만 만든다. 요청하지 않은 기능은 미리 만들지 않는다.
- 작업이 끝나면 무엇을 바꿨는지 쉬운 말로 **3줄 이내**로 알려 준다.

## 기획 내용

> 아직 채워지지 않음. 기획 문서의 '게임 개요'부터 '화면·캐릭터·소리와 기술 사양'까지를 이 아래에 붙여 넣는다.
