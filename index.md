---
title: Fire Chart 개인정보처리방침 · Privacy Policy
---

<a id="ko"></a>

# Fire Chart 개인정보처리방침

시행일: 2026년 12월 17일 · [English](#en)

Fire Chart(이하 "앱")는 개인 개발자 code_and_question이 배포하는 Windows용 차트
프로그램입니다. 이 방침은 Microsoft Store에서 받은 앱과, 같은 앱의 zip판·설치판에
적용됩니다.

## 1. 개인정보를 수집하지 않습니다

- 앱에는 회원 가입과 로그인이 없습니다.
- 앱은 사용 통계, 오류 보고, 광고를 어디로도 보내지 않습니다.
- 개발자는 사용자가 앱에 넣은 데이터나 만든 차트를 받지 않으며, 볼 수도 없습니다.

## 2. 앱이 사용자의 PC에 저장하는 것

앱이 저장하는 파일은 모두 사용자의 PC에 있으며, 사용자가 언제든 직접 지울 수 있습니다.

| 무엇 | 어디 |
| --- | --- |
| 작업 중인 차트와 설정의 자동 저장(올린 그림 포함), 창의 위치, AI 연결 설정(작업 폴더의 위치), 앱 안 AI 설정(Ollama 주소와 모델 이름), 시작 화면의 언어, 화면을 그리는 엔진(Chromium)의 작업 파일(캐시 등) | `%APPDATA%\Fire Chart` |
| AI 작업 폴더: AI 도구와 앱 안 AI가 차트를 만들 때 읽고 쓰는 표와 그림 | 기본값 `문서\Fire Chart AI`(사용자가 바꿀 수 있음) |
| 잠깐 쓰는 작업 폴더: AI 도구가 Fire Chart로 차트를 그리거나 앱 안 AI가 일할 때 쓰는 폴더. 실행 파일 하나로 된 판(포터블)은 실행할 때마다 프로그램 파일을 이곳에 풉니다 | Windows 임시 폴더(`%TEMP%`) |
| 외부 AI 도구에 등록한 Fire Chart: [연결]을 누르면 Claude Code나 Codex가 자기 설정 파일에 Fire Chart의 차트 도구를 기록하고, [해제]를 누르면 지웁니다 | 그 AI 도구의 설정 파일 |
| 사용자가 저장하거나 내보낸 파일 | 사용자가 고른 곳 |

Microsoft Store에서 받은 앱은 zip판이나 설치판이 만든 `%APPDATA%\Fire Chart` 폴더가
있으면 그 폴더를 씁니다. 없으면 Windows가 `%APPDATA%` 아래에 쓰는 파일을 앱 전용
폴더(`%LOCALAPPDATA%\Packages` 아래)에 대신 저장하고, 앱을 제거할 때 함께 지웁니다.
어느 경우에도 파일은 사용자의 PC에 있습니다.

## 3. 인터넷 연결

앱은 인터넷에 연결하지 않습니다. 앱의 화면은 앱에 들어 있는 파일만 불러오고, 바깥
주소로 가는 요청은 앱이 막습니다. 다만 다음 경우에는 사용자가 고른 프로그램이나
서비스가 관여합니다.

- **외부 AI 도구 연결(선택)**: 사용자가 [연결]을 누르면 앱은 Claude Code나 Codex에
  Fire Chart의 차트 도구를 등록합니다. 그 AI 도구가 차트 도구를 쓰면 Fire Chart는
  결과(차트 정보와 그림)를 그 도구에 돌려주고, 그 도구는 이 결과와 사용자의 요청을
  자기 서비스로 보낼 수 있습니다. 이 정보는 그 도구를 제공하는 회사(Anthropic,
  OpenAI)의 개인정보처리방침에 따라 처리됩니다. AI 도구는 Fire Chart를 통해서는
  사용자가 고른 작업 폴더 안의 파일만 읽고 쓸 수 있습니다.
- **앱 안의 AI(Ollama, 선택)**: 앱은 사용자의 PC에서 실행되는 Ollama(`localhost`,
  `127.0.0.1`, `[::1]`)에만 연결합니다. 다른 컴퓨터의 주소와 클라우드 모델은 거절합니다. 모델을 내려받는 일은
  Ollama가 하며, Ollama의 정책을 따릅니다.
- **Microsoft Store**: 앱의 설치와 업데이트는 Microsoft Store가 합니다. Microsoft는
  자기 개인정보처리방침에 따라 정보를 처리하며, 개발자에게 설치 수, 평점, 앱 오류 같은
  집계 정보를 제공할 수 있습니다.

## 4. 앱이 쓰는 권한

- **클립보드**
  - 쓰기: 사용자가 복사를 누를 때만 씁니다. 차트 그림, 그리고 AI 연결 화면의 예시
    요청 문장입니다.
  - 읽기: 사용자가 Ctrl+V로 붙여 넣을 때 붙여 넣은 내용을 읽습니다. 예를 들어
    [데이터 불러오기] 창에 엑셀에서 복사한 칸을 붙여 넣으면 그 글자를 표로 읽습니다. 앱이 스스로
    클립보드를 읽는 일은 없습니다.
- **PC 글꼴**: 사용자가 PC에 설치된 글꼴을 쓸 때 글꼴 목록과 글꼴 파일을 PC 안에서
  읽습니다. 밖으로 보내지 않습니다.
- 카메라, 마이크, 위치, 알림 같은 다른 권한은 쓰지 않습니다.

## 5. 방침의 변경

이 방침을 바꾸면 이 페이지에 새 시행일과 함께 게시합니다. 바뀐 내역은
[이 저장소의 기록](https://github.com/codeandquestion/fire-chart-privacy/commits/main)에서
볼 수 있습니다.

## 6. 문의

이 방침에 대한 문의는 Microsoft Store의 Fire Chart 페이지에 있는 지원 연락처나
[이 저장소의 Issues](https://github.com/codeandquestion/fire-chart-privacy/issues)로
보내 주십시오.

---

<a id="en"></a>

# Fire Chart Privacy Policy

Effective date: December 17, 2026 · [한국어](#ko)

Fire Chart (the "app") is a chart program for Windows distributed by the individual
developer code_and_question. This policy applies to the app from the Microsoft Store and
to the same app's zip and installer editions.

## 1. No personal information is collected

- The app has no sign-up and no sign-in.
- The app sends no usage statistics, error reports or advertising anywhere.
- The developer does not receive, and cannot see, the data you put into the app or the
  charts you make.

## 2. What the app stores on your PC

Everything the app stores is on your PC, and you can delete it yourself at any time.

| What | Where |
| --- | --- |
| Autosave of the chart in progress and its settings (pictures you added included); the window's position; AI connection settings (where the work folder is); settings of the AI inside the app (Ollama's address and the model's name); the start screen's language; working files of the engine that draws the screens (Chromium), such as caches | `%APPDATA%\Fire Chart` |
| The AI work folder: tables and pictures an AI tool or the AI inside the app reads and writes to make charts | `Documents\Fire Chart AI` by default (you can change it) |
| Short-lived working folders: used while an AI tool draws a chart with Fire Chart or the AI inside the app works. The single-file (portable) edition unpacks its program files here at every start | The Windows temporary folder (`%TEMP%`) |
| Fire Chart registered with an outside AI tool: when you press [Connect], Claude Code or Codex records Fire Chart's chart tools in its own settings file; [Disconnect] removes them | That AI tool's settings file |
| Files you save or export | Where you choose |

The app from the Microsoft Store uses the `%APPDATA%\Fire Chart` folder if the zip or
installer edition made one. Otherwise Windows stores what it writes under `%APPDATA%` in a
folder of the app's own (under `%LOCALAPPDATA%\Packages`) and deletes it when the app is
uninstalled. Either way, the files are on your PC.

## 3. Internet connections

The app does not connect to the internet. Its screens load only the files that come with
it, and the app blocks any request to an outside address. In these cases, a program or
service you choose takes part:

- **Connecting an outside AI tool (optional)**: when you press [Connect], the app
  registers Fire Chart's chart tools with Claude Code or Codex. When that AI tool uses
  them, Fire Chart returns the results (chart information and pictures) to the tool, which
  may send them, with your requests, to its own service. That information is handled
  under the privacy policy of the company that provides the tool (Anthropic, OpenAI).
  Through Fire Chart, an AI tool can read and write only files inside the work folder you
  chose.
- **The AI inside the app (Ollama, optional)**: the app connects only to Ollama running on
  your PC (`localhost`, `127.0.0.1`, `[::1]`). It refuses addresses of other computers and cloud models.
  Downloading models is done by Ollama, under Ollama's policies.
- **Microsoft Store**: the Microsoft Store installs and updates the app. Microsoft handles
  information under its own privacy statement and may give the developer aggregate
  information such as install counts, ratings and app errors.

## 4. Permissions the app uses

- **Clipboard**
  - Writing: only when you press to copy: a chart's picture, and the example requests on
    the AI connection screen.
  - Reading: when you paste with Ctrl+V, the app reads what you pasted. For example, cells
    copied from Excel and pasted into the [Import data] window are read as a table. The app
    never reads the clipboard on its own.
- **PC fonts**: when you use fonts installed on your PC, the app reads the font list and
  font files on your PC. It sends them nowhere.
- The app uses no other permission, such as the camera, microphone, location or
  notifications.

## 5. Changes to this policy

If this policy changes, the new version is posted on this page with a new effective date.
The changes can be seen in
[this repository's history](https://github.com/codeandquestion/fire-chart-privacy/commits/main).

## 6. Contact

Questions about this policy can be sent through the support contact on Fire Chart's
Microsoft Store page, or through
[this repository's Issues](https://github.com/codeandquestion/fire-chart-privacy/issues).
