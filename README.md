# koolunkle-dev-instagram

Instagram [@koolunkle.dev](https://www.instagram.com/koolunkle.dev/) 카드뉴스·릴스 원고와 렌더러입니다.
개발하며 배우고 겪은 것을 1080×1350 카드와 1080×1920 릴스로 만듭니다.

26번까지는 부트캠프 과제 PR 회고([gangnam3-java-oop](https://github.com/SurvivalCodingCampus/gangnam3-java-oop/pulls?q=is%3Apr+state%3Aclosed+author%3Akoolunkle), [gangnam3-android](https://github.com/SurvivalCodingCampus/gangnam3-android/pulls?q=is%3Apr+state%3Aclosed+author%3Akoolunkle))를 바탕으로 했습니다.

![예시 카드](out/keycat/01.png)

## 구조

```
content/series.js     카드 원고 (데이터)
template/card.html    카드 템플릿
template/reel.html    릴스 오버레이 템플릿 (원고 포함)
render.mjs            PNG 렌더러 → out/<id>/NN.png
out/                  렌더 결과 (게시용, 커밋함). 릴스는 out/reels/<id>.mp4
legacy/               원고 없이 PNG만 남은 초기 카드 (01, 03, 04, 05)
assets/characters/    캐릭터 투명 PNG와 추출 스크립트
assets/reels/         릴스에 쓰는 앱 화면 스크린샷
```

## 사용법

```bash
node render.mjs          # 전체
node render.mjs 07 08    # 일부만
```

- Node.js 18+ 와 Chrome(또는 Edge)이 필요합니다. 다른 경로면 `CHROME` 환경 변수로 지정합니다.
- 브라우저 미리보기: `template/card.html?s=07&p=1` (`&c=keycat-smile`로 캐릭터만 바꿔 보기)
- 글꼴(Pretendard, Tossface, JetBrains Mono)은 CDN에서 불러오므로 렌더할 때 인터넷이 필요합니다.

### 새 카드 추가

1. `content/series.js`에 `{ id, badge, slides: [...] }` 추가. 출처가 PR이면 `pr`도 적는다 (블록 종류는 파일 상단 주석과 `card.html`의 `blocks` 참고)
2. `node render.mjs <id>` 후 `out/<id>/` 확인
3. 아래 표에 한 줄 추가

### 릴스

1. 앱 화면은 휴대폰에서 실행해 `adb shell screenrecord`로 녹화하거나 `screencap`으로 캡처 (20~26번 레시피 앱은 gangnam3-android의 로컬 `demo/reels` 브랜치, debug 전용 `DemoActivity` 사용)
2. `template/reel.html`의 `REELS`에 프레임 원고 추가 → Chrome headless로 1080×1920 PNG 렌더 (`?r=<id>&f=<프레임>`)
3. ffmpeg로 녹화본 + 오버레이 합성, 장면 사이는 `xfade`. 출력은 반드시 `-pix_fmt yuv420p` (아니면 재생 안 됨)
4. 위 250px·아래 350px은 인스타 UI에 가려지므로 비워 둔다. 남의 디자인이 들어간 화면이면 디자인 출처를 표기 (레시피 앱: Jega-Jnr, Figma Community "Food Recipe App")

#### 프레임 종류 (`template/reel.html`)

| 종류 | 원고 키 | 앱 화면 자리 | 오버레이 배경 |
|---|---|---|---|
| 가로 창 | `t`, `cap`, `chip` | 960×760, 위치 (60, 560) | 투명 `00000000` |
| 세로 폰 | `t`, `sub`, `shots: [{ vid: true }]` | 515×1040, 위치 (282, 490) | 투명 `00000000` |
| 스크린샷 | `t`, `sub`, `shots: [{ src, boxes }]` | 없음 (PNG 안에 포함) | `171C22FF` |
| 글자 장면 | `end: true`, `lb`, `t`, `p`, `c` | 없음 | `171C22FF` |

#### 명령 (Git Bash 기준)

```bash
F=ffmpeg; T=$(cygpath -m $PWD/template/reel.html)
CHROME="/c/Program Files/Google/Chrome/Application/chrome.exe"
ENC="-c:v libx264 -profile:v high -pix_fmt yuv420p -colorspace bt709 -color_primaries bt709 -color_trc bt709 -r 30 -crf 18 -an"

# 1) 녹화 (Git Bash가 /sdcard 경로를 바꾸지 않게 MSYS_NO_PATHCONV=1)
export MSYS_NO_PATHCONV=1
adb shell cmd statusbar collapse
adb shell screenrecord --time-limit 20 /sdcard/rec.mp4   # 그동안 adb shell input tap x y 로 조작
adb pull /sdcard/rec.mp4 rec.mp4 && adb shell rm /sdcard/rec.mp4
unset MSYS_NO_PATHCONV

# 2) 오버레이 PNG (앱 화면이 깔리는 프레임은 투명 배경, 글자 장면은 171C22FF)
"$CHROME" --headless=new --disable-gpu --hide-scrollbars --force-device-scale-factor=1   --window-size=1080,1920 --default-background-color=00000000 --virtual-time-budget=4000   --screenshot="$(cygpath -w $PWD/o_nav.png)" "file:///$T?r=26&f=nav0"

# 3-a) 세로 폰 장면: 상태 표시줄을 잘라 515×1040에 맞춤 (D초, 마지막 프레임은 tpad로 유지)
D=8
"$F" -y -i rec.mp4 -i o_nav.png -filter_complex "[0]fps=30,trim=1.0,setpts=PTS-STARTPTS,tpad=stop_mode=clone:stop_duration=2,trim=0:$D,crop=1062:2145:0:118,scale=515:1040[p];color=c=0x171C22:s=1080x1920:r=30:d=$D[bg];[bg][p]overlay=282:490[o];[o][1]overlay,settb=1/30,format=yuv420p" -t $D $ENC sA.mp4

# 3-b) 가로 창 장면: 화면 위쪽 일부를 960×760에 맞춤
"$F" -y -i rec.mp4 -i o_win.png -filter_complex "[0]fps=30,trim=1.0,setpts=PTS-STARTPTS,tpad=stop_mode=clone:stop_duration=2,trim=0:$D,crop=1080:855:0:488,scale=960:760[v];color=c=0x171C22:s=1080x1920:r=30:d=$D[bg];[bg][v]overlay=60:560[b];[b][1]overlay,settb=1/30,format=yuv420p" -t $D $ENC sB.mp4

# 3-c) 글자 장면: PNG 한 장을 d초 영상으로
"$F" -y -loop 1 -t 4 -i o_end.png -vf "fps=30,format=yuv420p,settb=1/30" $ENC sC.mp4

# 4) 이어 붙이기: offset = 앞 장면들 길이 합 - 0.4 × 전환 횟수
"$F" -y -i sA.mp4 -i sB.mp4 -i sC.mp4 -filter_complex "[0]settb=1/30[a];[1]settb=1/30[b];[2]settb=1/30[c];[a][b]xfade=duration=0.4:offset=7.6[x1];[x1][c]xfade=duration=0.4:offset=15.2,format=yuv420p" $ENC -movflags +faststart out/reels/<id>.mp4

# 5) 커버: 대표 장면의 한 프레임
"$F" -y -ss 3 -i sA.mp4 -frames:v 1 out/reels/<id>-cover.png
```

- 프레임 원고 하나에 자막만 바꿔 여러 장 렌더한 뒤 `overlay=enable='between(t,a,b)'`를 이어 걸면 장면 중간에 자막을 바꿀 수 있다 (26번 backStack 자막).
- `screenrecord`는 화면이 바뀔 때만 프레임을 남기는 가변 프레임레이트라 `fps=30`으로 고정하고, 녹화가 일찍 끝나면 `tpad`로 마지막 화면을 늘린다.
- 크롭 경계에 걸친 UI(옆 카드 끝, 버튼 아래 끝, 갤럭시 엣지 패널 손잡이)는 크롭 범위를 옮기거나 `drawbox=...:color=0xFFFFFF@1:t=fill:enable='between(t,a,b)'`로 앱 배경색을 덮어 가린다. 홈 배경은 `#FFFFFF`(탭 화면) 또는 `#FAFAFA`.
- 합성 후 `-ss <초>`로 장면마다 한 프레임씩 뽑아 잘린 곳이 없는지 확인한다.

## 캐릭터

| | 파일 | 사용 |
|---|---|---|
| keycat | `keycat-{smile,angry,anxious,healing}.png` | 09~ (현재) |
| K 키캡 | `{smile,angry,anxious,healing}.png` | 01~08 (은퇴) |

- keycat: `python -I assets/characters/split_keycats.py assets/characters` — `keycat.png` + `keycats.png`(3컷)에서 분리
- K 키캡: `python assets/characters/extract.py` — `legacy/` 카드에서 추출
- 스크립트 의존성: `pip install pillow numpy opencv-python`

## 작성 규칙

- 내용은 원본(PR, 커밋, 메모 등)과 일치시킨다. 원본에서 고치지 않은 리뷰 지적은 해결된 것처럼 쓰지 않는다.
- "리뷰 봇한테 혼난 썰" 시리즈는 봇의 지적 장면을 직접 보여준다.
- 다음 콘텐츠를 약속하는 문구("다음은 ~")는 쓰지 않는다.
- 갑작스러운 "범인은~" 전개 대신 앞 장면에서 자연스럽게 이어지게 한다.
- 회고 장(`오늘의 회고`)은 원본에 적힌 회고 문장 기준. 원문이 아니면 `오늘의 교훈`으로 표기한다.
- 코드 한 줄은 고정폭 44~48자 이내.

### 캡션 형식

```
훅 한 줄 + 이모지

개념 설명 (2~4줄)
내 실수/경험

맥락 한 줄                    ← 예: 부트캠프 N일차 (N은 PR 제목의 일차)

💬 댓글 질문                   ← 카드뉴스는 마지막 카드 질문과 같게

UI 디자인: ...                 ← 남의 디자인이 들어간 화면이 나올 때만

#개발자 #코딩공부 #자바 #코틀린 #개발자일상 #데브스타그램 #코딩생존기 (#부트캠프) #주제1 #주제2
```

- 해시태그는 고정 7개 + 주제 2개. 부트캠프 콘텐츠면 `#부트캠프`를 더한다 (26번까지는 모두 포함).
- 릴스 캡션은 같은 폴더의 카드뉴스 캡션과 따로 쓴다. 훅·댓글 질문·주제 해시태그를 다르게 하고, 영상에 담긴 장면 위주로 설명한다.
- 원본 이후 따로 해 본 측정이나 실험은 "추가 실험"으로 표기해 원본 내용과 구분한다.
- 확인하지 않은 동작은 단정하지 않는다. 폰에서 직접 확인한 것만 "~된다"로 쓴다.

## 폴더 ↔ 출처

`#N`은 [gangnam3-java-oop](https://github.com/SurvivalCodingCampus/gangnam3-java-oop), `android#N`은 [gangnam3-android](https://github.com/SurvivalCodingCampus/gangnam3-android)의 PR 번호입니다. PR이 아닌 출처는 저장소나 링크를 적습니다.


| 폴더 | 출처 | 시리즈 | 비고 |
|---|---|---|---|
| legacy/01 | #30 | AI가 또 거짓말함 #1 | PNG만 있음 |
| legacy/03 | #70 | 리뷰 봇한테 혼난 썰 #1 | PNG만 있음 |
| legacy/04 | #42 | 생존 일지 #1 | PNG만 있음 |
| legacy/05 | #102 | 일상 비유로 배우는 개념 #1 | PNG만 있음 |
| 06 | #65 | 리뷰 봇한테 혼난 썰 #2 | 재구성 |
| 07 | #5 | 생존 일지 #2 | 테스트 중심으로 재구성 |
| 08 | #13 | 생존 일지 #3 | 경계값+가드 중심으로 재구성 (리뷰 봇 일화 제외) |
| keycat | - | 새 마스코트 소개 | 08과 09 사이에 게시 |
| 09 | #23 | 리뷰 봇한테 혼난 썰 #3 | |
| 10 | #47 | 리뷰 봇한테 혼난 썰 #4 | |
| 11 | #55 | 일상 비유로 배우는 개념 #2 | |
| 12 | #61 | 일상 비유로 배우는 개념 #3 | |
| 13 | #75 | 리뷰 봇한테 혼난 썰 #5 | File 경로 → resources + ClassLoader 한 줄기로 재구성 (toInt 일화 제외) |
| 14 | #80 | 일상 비유로 배우는 개념 #4 | 식당 비유 → 내 과제(DataSource) 중심 (미반영 리뷰 봇 지적 제외) |
| 15 | #85 | 일상 비유로 배우는 개념 #5 | 대역 비유 → 실제 Fake DataSource·Repository 테스트 (미반영 리뷰 봇 지적 제외) |
| 16 | #90 | 리뷰 봇한테 혼난 썰 #6 | 과제 코드·고친 TIL을 PR 실제 내용으로 |
| 17 | #93 | 생존 일지 #4 | 솔직 후기+회고 통합, 코드는 PR 실제 주입 방식 |
| 18 | #98 | 일상 비유로 배우는 개념 #6 | 미반영 타임아웃 지적 → Mapper 테스트로 교체 |
| 19 | #106 | AI가 또 거짓말함 #2 | 오타 일화를 "검증은 나에게도"로 연결, 회고는 PR 원문 기준 |
| 20 | android#1 | 생존 일지 #5 | Android 파트 첫 편. 상태 없는 컴포저블 + Modifier (미반영 접근성 지적 제외) |
| 21 | android#8 | 생존 일지 #6 | 컴포넌트 역할 분담 (Dialog는 부르는 쪽이 감싸기). 리뷰 봇 일화 제외 |
| 22 | android#12 | 일상 비유로 배우는 개념 #7 | debounce(엘리베이터 문) + flowOn. 로그인·회원가입 화면과 회고는 제외 |
| 23 | android#16 | 생존 일지 #7 | Stability 경고를 receiver로 숨겼다가 AI 검토 후 되돌림. 리뷰 봇 일화 제외 |
| 24 | android#22 | 생존 일지 #8 | 검색어는 debounce, 필터는 즉시 combine. Dinner 칩 별 회고. 7장 @Immutable 리컴포지션 측정(검색·필터)은 PR 이후 추가 실험 |
| 25 | android#27 | 생존 일지 #9 | enum은 값만, 라벨은 UI 계층 확장 함수(toLabelRes). 지난 PR의 enum(@StringRes label)과 비교. 리뷰 봇 일화 제외 |
| 26 | android#28 | 생존 일지 #10 | Navigation3 back stack = 화면 키 리스트. replace(맨 위 교체), 로그인 시 clear+add, 탭 전용 스택. PR 회고의 개인 인사·리뷰 봇 일화 제외 |

### 릴스

| 파일 | 출처 | 내용 |
|---|---|---|
| reels/20.mp4 | android#1 | 고정 value vs 부르는 쪽 상태 입력창, Modifier 순서 실험 |
| reels/21.mp4 | android#8 | 버튼 3종 눌림 색, 별점 다이얼로그 |
| reels/22.mp4 | android#12 | 로그인·회원가입 화면, 반복된 입력칸 6개 |
| reels/23.mp4 | android#16 | 스플래시, 저장한 레시피 목록, Stability 경고 |
| reels/24.mp4 | android#22 | 검색 debounce, Rate 필터 즉시 반영, Dinner 칩 별, @Immutable 리컴포지션 추가 실험 |
| reels/25.mp4 | android#27 | 홈 카테고리 선택, 북마크 토글, enum 문자열 리소스 분리 |
| reels/26.mp4 | android#28 | Splash → 로그인 ↔ 회원가입 → 탭 이동 녹화 + backStack 변화 자막, 뒤로 가기 = 앱 종료 |

## 라이선스

- 코드(`render.mjs`, `template/`, `assets/characters/*.py`): [MIT](LICENSE)
- 콘텐츠(원고, 카드 이미지, 릴스, 캐릭터): © koolunkle, All rights reserved. 무단 사용·재배포 금지
- 릴스 속 앱 UI 디자인: Jega-Jnr, Figma Community "Food Recipe App" — 디자인 저작권은 원작자에게 있음
- 글꼴: Pretendard, Tossface — SIL Open Font License 1.1 (CDN 로드, 저장소에 포함하지 않음)
