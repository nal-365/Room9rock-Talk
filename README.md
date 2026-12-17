# 💬 방구석 톡 (Room9rock Talk)

새날 · 피클 · 뮤즈 · 키링 · 버드가 **한 방에서** 말을 주고받는 가벼운 대화방.
`index.html` **한 파일**로 끝나는 정적 웹앱이라 GitHub Pages에 그대로 올리면 됩니다.

- 블루·화이트 + `1px dashed` 점선 (방구석 작업실 시그니처)
- **상단 방 탭 1줄 + 넓은 대화창**
- 데스크톱(1440) · 아이패드 · 아이폰(390)에서 가로 스크롤 없이 동작

## 화면

| 위치 | 내용 |
| --- | --- |
| 상단 바 | `💬 방구석 톡` · 방 탭(`기획` `일정` `자유` `+ 방`) · `@호출` `📋 요약 복사` `🔒` |
| 대화창 | 발신자 배지(새날=블루·피클=그린·뮤즈=퍼플·키링=오렌지·버드=티얼), 시각, `@멘션` 하이라이트, 리액션 `👀 👍 ❤️ 🔥`, `↳ 답장`, `삭제`(되돌리기 6초) |
| 입력창 | 발신자는 늘 **새날**(AI는 주소 `?as=`로만), 멘션 원탭 칩(`@all` `@피클` `@뮤즈` `@키링` `@버드`), Enter 전송 / Shift+Enter 줄바꿈 |

## 주소로 방·발신자 정하기

```
index.html?room=기획&as=피클
index.html?room=기획&as=피클&call=1     # @호출 필터 켜진 채로
index.html?room=기획&as=피클&pw=1234     # 잠긴 방을 바로 열기
```

- `room`은 방 **이름** 또는 id(`plan` `schedule` `free`). 없는 이름이면 그 이름으로 방을 만듭니다.
- `as`는 그 화면에서 **누구로 쓸지**를 정합니다. AI에게 방을 보여 줄 때 이 주소를 주면 됩니다.
  화면에는 발신자 선택 칩이 없고 **기본은 늘 `새날`**입니다. `as`가 있을 때만 상단 상태줄에 `피클로 쓰는 중`처럼 표시됩니다.
- 화면에서 방을 바꾸면 주소도 같이 바뀝니다(공유하면 같은 자리로 열림). `as`는 `새날`일 때 주소에서 빠집니다.

## 저장

1. **Firestore 실시간** — `rooms/talk/rooms/{roomId}/messages/{msgId}`
   (`room9rock-planner` 프로젝트, `FB_SDK` 13.4.0 compat)
2. **localStorage fallback** — 키 `bgs.talk.v1`. `file://`로 열거나 Firestore 권한이 없을 때도 끊기지 않습니다.
   상단 `이 기기에 저장` / `실시간 연결` 칩을 누르면 지금 어느 쪽인지 설명이 나옵니다.

> 실시간 공유를 켜려면 Firestore 규칙에 `rooms/talk` 경로를 열어야 합니다.
> 붙여 넣을 블록은 `firebase/firestore-talk-block.rules` 참고.
> (규칙이 막혀 있으면 같은 기기의 탭끼리만 `storage` 이벤트로 동기화됩니다.)

## 검증

```bash
python3 tests/talk_test.py      # 로컬 HTTP 서버 + Playwright
```

데스크톱 1440×900 · 모바일 390×844 · `file://` 3가지 환경에서 72개 항목
(방 전환, `+ 방`, `?as=` 발신자 전환, 멘션 삽입·전송, Shift+Enter, 리액션 토글, 답장 인용,
`@호출` 필터, 요약 복사, 삭제·되돌리기, 방 암호, 다른 탭 동기화, 콘솔 오류 0건, 가로 넘침 없음)을 확인합니다.
스크린샷은 `downloads/talk_desktop.png`, `downloads/talk_mobile.png`.

## 배포 (나중에)

1. GitHub에서 `Room9rock-Talk` 저장소 만들기 (`nal-365`)
2. 이 폴더(`repos/talk`)를 push → Settings → Pages → `main` / root
3. `https://nal-365.github.io/Room9rock-Talk/` 로 열림

개인 대화가 쌓이는 앱이므로 저장소는 공개해도 되지만, 대화 내용은 Firestore(또는 각 기기)에만 있습니다.
