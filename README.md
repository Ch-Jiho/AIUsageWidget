<a id="korean"></a>

# AI 사용량 위젯 (AIUsageWidget)

**한국어** | [English](#english)

Windows 작업표시줄 위에 AI 서비스 사용량과 PC 상태를 항상 띄워 두는 작은 위젯이에요.
배경화면처럼 마우스 클릭이 그대로 통과해서, 아래에 있는 버튼이나 창을 평소처럼 쓸 수 있어요.

### [⬇ 최신 버전 다운로드 (AIUsageWidget.exe)](https://github.com/Ch-Jiho/AIUsageWidget/releases/latest/download/AIUsageWidget.exe)

[모든 버전 보기](https://github.com/Ch-Jiho/AIUsageWidget/releases)

![작업표시줄 위의 위젯 (어두운 작업표시줄)](images/widget-dark.png)

<sub>위 화면은 예시 데이터예요. 밝은 작업표시줄에서는 글자가 어둡게 바뀌어요.</sub>

![작업표시줄 위의 위젯 (밝은 작업표시줄)](images/widget-light.png)

<table>
  <tr>
    <td align="center"><img src="images/settings-accounts.png" width="300" alt="설정 - 계정 탭 (다크 모드)"><br><sub>계정 탭 (다크 모드)</sub></td>
    <td align="center"><img src="images/settings-design.png" width="300" alt="설정 - 디자인 탭 (기본)"><br><sub>디자인 탭 (기본)</sub></td>
    <td align="center"><img src="images/add-account.png" width="270" alt="계정 추가"><br><sub>계정 추가</sub></td>
  </tr>
</table>

---

## 목차

- [주요 기능](#주요-기능)
- [지원하는 AI 서비스](#지원하는-ai-서비스)
- [설치](#설치)
- [사용 방법](#사용-방법)
- [업데이트](#업데이트)
- [제거](#제거)
- [개인정보와 보안](#개인정보와-보안)
- [자주 묻는 질문](#자주-묻는-질문)

## 주요 기능

- **AI 사용량 표시**: 연결한 계정마다 사용률(%)과 리셋 시각(HH:mm)을 보여줘요.
- **PC 모니터링**: CPU, 메모리, GPU, 디스크, 네트워크, 배터리를 항목별로 켜고 끌 수 있어요.
- **클릭 통과**: 위젯 위를 눌러도 아래 창이 눌려요. 전체 화면 앱(영상, 게임)을 쓰는 동안에는 자동으로 숨어요.
- **여러 계정**: 서비스마다 계정을 여러 개 연결하고, 위젯에 보일 이름을 바꿀 수 있어요.
- **멀티 모니터**: 모니터마다 위젯을 켜고 끌 수 있어요.
- **순서 변경**: 표시 순서를 끌어서 놓기(드래그 앤 드롭)로 바꿀 수 있어요.
- **디자인**: 위치(작업표시줄 왼쪽, 화면 왼쪽 위, 화면 오른쪽 위), 로고/이름 표시, 글자 크기, 배경 불투명도, 진행 막대, 사용률 색상을 고를 수 있어요.
- **테마**: 시스템 설정(기본값), 기본, 다크 모드. 시스템 설정을 고르면 Windows 테마가 바뀔 때 자동으로 따라가요.
- **자동 업데이트 확인**: 새 버전이 나오면 알려주고, 버튼 하나로 업데이트해요.

## 지원하는 AI 서비스

| 서비스 | 표시하는 사용량 | 계정 연결 방법 |
|---|---|---|
| Claude | 5시간 한도, 주간 한도, 추가 사용 | Claude Code 로그인 (브라우저) |
| ChatGPT Codex | 5시간 한도, 주간 한도 | Codex CLI 로그인 (브라우저) |
| GitHub Copilot | 프리미엄 요청, 채팅, 코드 완성 (월간) | GitHub 로그인 코드 입력 |
| Cursor | 월간 사용량, 추가 사용 | cursor.com 로그인 (브라우저) |

- Claude 계정을 추가하려면 [Claude Code](https://docs.claude.com/en/docs/claude-code)가 설치되어 있어야 해요.
- Codex 계정을 추가하려면 Codex CLI가 필요해요. 없으면 위젯이 설치 버튼(`npm install -g @openai/codex`)을 보여줘요.
- Gemini는 아직 계정 추가를 지원하지 않아요.

## 설치

1. 위의 **최신 버전 다운로드**를 눌러 `AIUsageWidget.exe`를 받아요.
2. 받은 파일을 실행하면 바로 설치되고 위젯이 켜져요.
   - 설치 위치: `%LOCALAPPDATA%\Programs\AIUsageWidget`
   - Windows 시작 시 자동 실행과 Windows 설정 → 앱 목록에 등록돼요.
3. 작업표시줄 오른쪽 트레이에 위젯 아이콘이 생겨요.

> **"Windows의 PC 보호" 창이 뜨면**
> 코드 서명이 없는 프로그램이라 SmartScreen 경고가 나올 수 있어요. **추가 정보 → 실행**을 누르면 설치돼요.

**요구 사항**: Windows 10 / 11 (64비트). .NET 같은 별도 설치는 필요 없어요.

## 사용 방법

- **설정 열기**: 트레이 아이콘을 **더블 클릭**하세요. 오른쪽 클릭하면 메뉴(설정, 업데이트, 지금 새로고침, 종료)가 나와요.
- **계정 연결**: 설정 → **계정** 탭 → **+ 계정 추가** → 서비스 선택 → 열리는 공식 로그인 화면에서 로그인하면 연결돼요.
- **이름 바꾸기**: 계정 탭에서 **이름 변경**을 누르면 위젯에 보일 이름을 정할 수 있어요.
- 설정 창은 **계정 · 표시 순서 · PC 모니터링 · 모니터 · 디자인 · 일반** 탭으로 나뉘어 있어요. 바꾼 내용은 바로 저장되고 적용돼요.

## 업데이트

- 하루에 한 번 새 버전을 확인하고, 있으면 트레이 알림으로 알려줘요. 자동으로 설치하지는 않아요.
- 설정 → **일반** → **업데이트 확인**을 누르면 바로 확인하고 업데이트할 수 있어요.
- 새 exe를 직접 받아 실행해도 기존 설치를 교체하는 방식으로 업데이트돼요. 설정과 연결한 계정은 그대로 남아요.

## 제거

- Windows 설정 → **앱** → **AI 사용량 위젯** → 제거, 또는
- 위젯 설정 → **일반** → **프로그램 제거…**

제거할 때 설정과 연결한 계정 정보까지 지울지 물어봐요.

## 개인정보와 보안

- 비밀번호는 위젯에 저장하지 않아요. 로그인은 각 서비스의 공식 로그인 화면에서 해요.
- 로그인 정보는 이 PC에만 저장돼요 (`%LOCALAPPDATA%\AIUsageWidget`).
  - GitHub Copilot, Cursor 토큰은 Windows 사용자 계정으로 암호화(DPAPI)해서 저장해요.
  - Claude, Codex 로그인은 각 CLI가 쓰는 형식 그대로 계정별 폴더에 저장돼요.
- 위젯이 통신하는 곳은 각 AI 서비스의 사용량 확인 주소와, 업데이트 확인용 GitHub 릴리스뿐이에요.

## 자주 묻는 질문

**사용량이 안 보이거나 "HH:mm 기준"으로 나와요.**
서비스 서버가 잠시 응답하지 않거나 요청이 너무 많다고(429) 거절하면, 마지막으로 받은 값을 "HH:mm 기준"으로 보여줘요. 잠시 뒤 자동으로 다시 시도해요. 자주 그렇다면 설정 → 일반에서 갱신 주기를 2~5분으로 늘려 보세요.

**위젯이 사라졌어요.**
전체 화면 앱을 쓰는 중이거나 PC가 잠겨 있으면 위젯이 숨어요. 설정 → 모니터에서 해당 모니터가 켜져 있는지도 확인해 보세요.

**공식 프로그램인가요?**
아니요. 각 서비스와 관계없는 개인 프로젝트예요. 서비스가 사용량 확인 방식을 바꾸면 일부 항목이 잠시 안 보일 수 있어요.

<br>

---

<a id="english"></a>

# AI Usage Widget (AIUsageWidget)

[한국어](#korean) | **English**

A small always-on widget that shows your AI service usage and PC status on top of the Windows taskbar.
Mouse clicks pass straight through it, like wallpaper, so the buttons and windows underneath keep working as usual.

### [⬇ Download the latest version (AIUsageWidget.exe)](https://github.com/Ch-Jiho/AIUsageWidget/releases/latest/download/AIUsageWidget.exe)

[All releases](https://github.com/Ch-Jiho/AIUsageWidget/releases)

![The widget on a dark taskbar](images/widget-dark.png)

<sub>Sample data. On a light taskbar the text turns dark.</sub>

![The widget on a light taskbar](images/widget-light.png)

<table>
  <tr>
    <td align="center"><img src="images/settings-accounts.png" width="300" alt="Settings - Accounts tab (dark)"><br><sub>Accounts tab (dark)</sub></td>
    <td align="center"><img src="images/settings-design.png" width="300" alt="Settings - Design tab (light)"><br><sub>Design tab (light)</sub></td>
    <td align="center"><img src="images/add-account.png" width="270" alt="Add account"><br><sub>Add account</sub></td>
  </tr>
</table>

---

## Contents

- [Features](#features)
- [Supported AI services](#supported-ai-services)
- [Installation](#installation)
- [Usage](#usage)
- [Updates](#updates)
- [Uninstall](#uninstall)
- [Privacy and security](#privacy-and-security)
- [FAQ](#faq)

## Features

- **AI usage**: shows the usage (%) and reset time (HH:mm) of every connected account.
- **PC monitoring**: CPU, memory, GPU, disk, network and battery, each with its own on/off switch.
- **Click-through**: clicks on the widget reach the window below. It hides itself while a full-screen app (video, game) is in front.
- **Multiple accounts**: connect several accounts per service and give each a display name.
- **Multi-monitor**: turn the widget on or off for each monitor.
- **Ordering**: rearrange the blocks by drag and drop.
- **Design**: position (taskbar left, top-left, top-right), logo or name labels, font size, background opacity, progress bars, usage colors.
- **Themes**: System (default), Light, Dark. With System, it follows Windows when you switch between light and dark.
- **Update check**: tells you when a new version is out and updates with one button.

## Supported AI services

| Service | Usage shown | How an account is connected |
|---|---|---|
| Claude | 5-hour limit, weekly limit, extra usage | Claude Code sign-in (browser) |
| ChatGPT Codex | 5-hour limit, weekly limit | Codex CLI sign-in (browser) |
| GitHub Copilot | Premium requests, chat, code completions (monthly) | GitHub device code |
| Cursor | Monthly usage, extra usage | cursor.com sign-in (browser) |

- Adding a Claude account needs [Claude Code](https://docs.claude.com/en/docs/claude-code) installed.
- Adding a Codex account needs the Codex CLI. If it is missing, the widget offers an install button (`npm install -g @openai/codex`).
- Gemini accounts cannot be added yet.

## Installation

1. Click **Download the latest version** above to get `AIUsageWidget.exe`.
2. Run it. It installs itself and starts the widget.
   - Install folder: `%LOCALAPPDATA%\Programs\AIUsageWidget`
   - It starts with Windows and appears in Windows Settings → Apps.
3. The widget's icon appears in the system tray.

> **If "Windows protected your PC" appears**
> The program is not code-signed, so SmartScreen may warn you. Click **More info → Run anyway** to install.

**Requirements**: Windows 10 / 11 (64-bit). Nothing else to install (no .NET needed).

## Usage

- **Open the settings**: **double-click** the tray icon. Right-click it for the menu (Settings, Update, Refresh now, Exit).
- **Connect an account**: Settings → **Accounts** tab → **+ Add account** → pick a service → sign in on the service's own page.
- **Rename**: in the Accounts tab, **Rename** sets the name shown on the widget.
- The settings are split into **Accounts · Order · PC monitoring · Monitors · Design · General** tabs. Every change is saved and applied at once.
- The app's interface is in Korean.

## Updates

- Once a day the widget checks for a new version and shows a tray notification if there is one. It never installs by itself.
- Settings → **General** → **Check for updates** checks and updates right away.
- Running a newer exe also updates the installed copy. Your settings and accounts are kept.

## Uninstall

- Windows Settings → **Apps** → **AI 사용량 위젯** → Uninstall, or
- Widget settings → **General** → **Uninstall…**

You will be asked whether to delete your settings and connected accounts as well.

## Privacy and security

- The widget never stores passwords. You sign in on each service's own sign-in page.
- Sign-ins are stored on this PC only (`%LOCALAPPDATA%\AIUsageWidget`).
  - GitHub Copilot and Cursor tokens are encrypted for your Windows user (DPAPI).
  - Claude and Codex sign-ins are kept per account in the format their CLIs use.
- The widget only talks to each AI service's usage endpoint and to GitHub Releases for update checks.

## FAQ

**Usage is missing or shows "as of HH:mm".**
When a service does not answer, or refuses because of too many requests (429), the widget shows the last values it received as "as of HH:mm" and tries again later. If it happens often, raise the refresh interval to 2–5 minutes in Settings → General.

**The widget disappeared.**
It hides while a full-screen app is in front or the PC is locked. Also check that the monitor is switched on in Settings → Monitors.

**Is this an official program?**
No. It is a personal project, not affiliated with any of the services. If a service changes how usage is reported, some items may be missing for a while.

[↑ 한국어로 돌아가기](#korean)
