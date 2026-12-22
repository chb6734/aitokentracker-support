---
title: AI Token Tracker — Privacy Policy
---

# Privacy Policy — AI Token Tracker

_Last updated: 2026-12-21_

AI Token Tracker is a macOS menu bar app that shows how much of your AI subscription quota is left. It is made by an individual developer (Hyunbin Cha). This policy explains what the app reads, where that data goes, and what it never does.

## What the app does not do

- It does **not** collect, transmit or store any data on servers run by the developer. There is no backend.
- It contains **no analytics, tracking, advertising or crash-reporting** SDKs. The app has no third-party dependencies.
- It never writes to the files of other apps or tools, and never changes your sign-in state in any AI tool.

## What the app reads on your Mac

The app runs inside the macOS App Sandbox. To find the AI accounts you are signed in to, it asks you once to allow read access to your home folder. With that permission it reads, **read-only**:

- the local sign-in files of AI command-line tools (for example `~/.claude`, `~/.codex`, `~/.gemini`, `~/.grok`, `~/.kimi`, `~/.qwen`, `~/.config/jev`). The app does not read other apps' Keychain items;
- those tools' local log folders, to show token totals and to refresh usage promptly while you work;
- only while Settings › Assistant is open: your macOS keyboard-shortcut preferences (`~/Library/Preferences/com.apple.symbolichotkeys.plist` and the App Shortcuts in your global preferences), to warn when an assistant shortcut is already used by the system or by one of your App Shortcuts. These are read locally, kept in memory only, and never sent anywhere.

You can revoke this permission at any time in Settings › Accounts. Without it, the app can only track accounts whose API key or token you paste in manually.

While its popover is open, the app also reads the **list of your own running processes** (names, executable paths, the script path of programs run by `node` or `python`, CPU time and memory) through the standard macOS interfaces, to show how much of your Mac's CPU and memory the AI tools you are running use. These readings stay in memory for a couple of seconds, are never stored or logged, and are not read while the popover is closed. Clicking the CPU / memory rings opens Activity Monitor.

## Signing in with the browser

For Claude, ChatGPT, Google and Grok you can also connect by signing in on the provider's own website ("Sign in with Browser"); for Claude this is the main way to connect. The provider then sends the app a sign-in token through a temporary listener on your Mac's loopback interface (not reachable from other computers). The token is stored in your Keychain and used only to ask that provider for your usage, exactly like a detected login.

## Where the data goes

- A sign-in credential is used for exactly one purpose: asking **the provider that issued it** (Anthropic, OpenAI, Google, xAI, Moonshot AI, Alibaba Cloud, Zhipu AI or TypeSafe) for your current usage. It is sent only to that provider's own servers over HTTPS, and never to anyone else.
- The app also polls the providers' public status pages (for example `status.claude.com`) to show service incidents. These requests carry no account data.
- Nothing is sent to the developer.

## On-screen assistant (optional, off by default)

If you turn on Settings › Assistant, you can ask questions in a floating window opened with a keyboard shortcut. Answers come from the AI provider and model **you** choose (Anthropic, OpenAI, Google Gemini or xAI), using **an API key you enter**; your subscription logins tracked by the app are not used for this.

- **Nothing is sent before you allow it.** The first time you ask a provider, or when you turn the assistant on, choose a provider or save a key, the app shows a permission prompt that names the provider and explains what is sent. "Don't Allow" sends nothing (your question stays in the input field). Your choice is remembered per provider and can be withdrawn at any time in Settings › Assistant ("Withdraw Consent"); after that, nothing is sent to that provider until you allow it again.
- When you allow it and ask, your question, the earlier messages of the current conversation and any screenshots you attached are sent **directly from your Mac to that provider** over HTTPS. Use of the provider's API is billed to your API account and governed by that provider's terms and privacy policy:
  - Anthropic (Claude API): <https://www.anthropic.com/legal/privacy>
  - OpenAI (OpenAI API): <https://openai.com/policies/privacy-policy/>
  - Google (Gemini API): <https://policies.google.com/privacy>
  - xAI (Grok API): <https://x.ai/legal/privacy-policy>
- Loading the model list ("Refresh") sends only your API key to that provider; it contains none of your questions or screenshots.
- **Sample answers:** while the app shows its sample accounts and no API key is entered for the selected provider, the assistant replies with a labelled sample answer generated on your Mac. Nothing is sent anywhere in that case.
- Screenshots are taken only when you ask for one (a shortcut or a capture button), require the macOS Screen Recording permission (requested only when you click "Allow…"), exclude the app's own windows, and are reduced in size in memory. They are **not saved** to disk.
- Conversations and screenshots are kept in memory only while the app runs and are deleted with "New chat", when you turn the assistant off, or when you quit. Nothing is sent to the developer.
- API keys are stored in your Keychain under this app's own service and sent only to the provider they belong to. Remove them at any time in Settings › Assistant.
- The global shortcuts are registered with macOS only while the assistant is turned on; the app does not monitor other keystrokes.

## What the app stores locally

- Credentials you connected, and assistant API keys you entered, are kept in your macOS Keychain, under this app's own service, readable only by this app.
- Usage snapshots, a short usage history and your settings are kept in the app's sandbox container (`~/Library/Containers/…/Data/Library/Application Support/AI Token Tracker/`).
- Removing an account in Settings deletes its Keychain item and its usage history. Deleting the app removes the container.

## Your choices

- Accounts found signed in are connected automatically once you allow home folder access. Turn tracking off per account or remove an account at any time in Settings › Accounts; removing deletes its stored credential and history.
- Revoke home folder access at any time in Settings.

## Contact

Questions about this policy: open an issue at <https://github.com/chb6734/aitokentracker-support/issues> (support page: <https://chb6734.github.io/aitokentracker-support/>).

---

# 개인정보 처리방침 — AI Token Tracker

_최종 수정: 2026-12-21_

AI Token Tracker는 AI 구독의 남은 사용량을 메뉴 막대에 보여주는 macOS 앱입니다. 개인 개발자(차현빈)가 만들었습니다. 이 문서는 앱이 무엇을 읽고, 그 데이터가 어디로 가며, 무엇을 절대 하지 않는지 설명합니다.

## 앱이 하지 않는 것

- 개발자가 운영하는 서버로 데이터를 **수집·전송·저장하지 않습니다.** 백엔드가 없습니다.
- **분석, 추적, 광고, 크래시 리포트 SDK가 없습니다.** 외부 의존성이 없습니다.
- 다른 앱이나 도구의 파일에 쓰지 않으며, 어떤 AI 도구의 로그인 상태도 바꾸지 않습니다.

## 앱이 이 Mac에서 읽는 것

앱은 macOS App Sandbox 안에서 동작합니다. 로그인된 AI 계정을 찾기 위해 홈 폴더 읽기 권한을 한 번 요청합니다. 허용하면 다음을 **읽기 전용**으로 읽습니다.

- AI 명령줄 도구의 로컬 로그인 파일(예: `~/.claude`, `~/.codex`, `~/.gemini`, `~/.grok`, `~/.kimi`, `~/.qwen`, `~/.config/jev`). 다른 앱의 Keychain 항목은 읽지 않습니다
- 위 도구들의 로컬 로그 폴더(토큰 합계 표시, 작업 중 빠른 갱신)
- 설정 › 어시스턴트가 열려 있는 동안에만: 어시스턴트 단축키가 시스템이나 사용자의 앱 단축키와 겹치는지 알려주기 위한 macOS 키보드 단축키 설정(`~/Library/Preferences/com.apple.symbolichotkeys.plist`와 전역 환경설정의 앱 단축키). 로컬에서만 읽고 메모리에만 두며 어디로도 전송하지 않습니다

이 권한은 설정 › 계정에서 언제든 해제할 수 있습니다. 해제하면 API 키나 토큰을 직접 입력한 계정만 추적할 수 있습니다.

팝오버가 열려 있는 동안 앱은 사용 중인 AI 도구가 이 Mac의 CPU와 메모리를 얼마나 쓰는지 보여주기 위해 **사용자 본인의 실행 중인 프로세스 목록**(이름, 실행 파일 경로, `node`·`python`으로 실행된 프로그램의 스크립트 경로, CPU 시간, 메모리)을 macOS 표준 인터페이스로 읽습니다. 이 값은 몇 초 동안 메모리에만 머물고 저장·기록되지 않으며, 팝오버가 닫혀 있을 때는 읽지 않습니다. CPU/메모리 링을 클릭하면 활성 상태 보기가 열립니다.

## 브라우저로 로그인

Claude, ChatGPT, Google, Grok은 제공자 웹사이트에서 로그인해 연결할 수도 있습니다("브라우저로 로그인"). Claude는 이 방법이 기본 연결 방법입니다. 이때 제공자는 이 Mac의 루프백 주소(다른 컴퓨터에서 접근 불가)에 잠시 열린 수신기로 로그인 토큰을 보냅니다. 토큰은 Keychain에 저장되며, 감지된 로그인과 똑같이 해당 제공자에게 사용량을 묻는 데만 쓰입니다.

## 데이터가 가는 곳

- 로그인 정보는 오직 한 가지 목적, 즉 **그 로그인을 발급한 제공자**(Anthropic, OpenAI, Google, xAI, Moonshot AI, Alibaba Cloud, Zhipu AI, TypeSafe)에게 현재 사용량을 묻는 데만 쓰입니다. HTTPS로 해당 제공자의 서버에만 전송되며 다른 곳으로는 절대 보내지 않습니다.
- 서비스 장애 표시를 위해 제공자의 공개 상태 페이지(예: `status.claude.com`)도 조회합니다. 이 요청에는 계정 정보가 담기지 않습니다.
- 개발자에게는 아무것도 전송되지 않습니다.

## 화면 어시스턴트 (선택 사항, 기본 꺼짐)

설정 › 어시스턴트를 켜면 단축키로 여는 떠 있는 창에서 질문할 수 있습니다. 답변은 **사용자가** 고른 AI 제공업체와 모델(Anthropic, OpenAI, Google Gemini, xAI)이 **사용자가 입력한 API 키**로 제공합니다. 앱이 추적하는 구독 로그인은 여기에 쓰이지 않습니다.

- **허용하기 전에는 아무것도 전송되지 않습니다.** 제공업체에 처음 질문할 때, 또는 어시스턴트를 켜거나 제공업체를 고르거나 키를 저장할 때, 앱은 제공업체 이름과 전송되는 내용을 설명하는 허용 요청을 보여줍니다. "허용 안 함"을 누르면 아무것도 전송되지 않습니다(질문은 입력란에 남습니다). 선택은 제공업체별로 기억되며 설정 › 어시스턴트의 "동의 철회"로 언제든 철회할 수 있고, 철회하면 다시 허용할 때까지 그 제공업체로 아무것도 전송되지 않습니다.
- 허용한 뒤 질문하면 질문, 현재 대화의 이전 메시지, 첨부한 스크린샷이 HTTPS로 **이 Mac에서 해당 제공업체로 직접** 전송됩니다. API 사용 요금은 사용자의 API 계정으로 청구되며, 해당 제공업체의 약관과 개인정보 처리방침이 적용됩니다.
  - Anthropic (Claude API): <https://www.anthropic.com/legal/privacy>
  - OpenAI (OpenAI API): <https://openai.com/policies/privacy-policy/>
  - Google (Gemini API): <https://policies.google.com/privacy>
  - xAI (Grok API): <https://x.ai/legal/privacy-policy>
- 모델 목록 불러오기("새로 고침")는 API 키만 해당 제공업체로 보내며, 질문이나 스크린샷은 포함되지 않습니다.
- **샘플 답변:** 앱이 샘플 계정을 표시하는 중이고 선택한 제공업체의 API 키가 없으면, 어시스턴트는 이 Mac에서 만든 "샘플 답변"으로 답합니다. 이 경우 어디로도 전송되지 않습니다.
- 스크린샷은 사용자가 요청할 때(단축키 또는 캡처 버튼)만 찍으며, macOS 화면 기록 권한이 필요합니다("허용…"을 누를 때만 요청). 앱 자신의 창은 제외되고, 메모리에서 크기를 줄이며, 디스크에 **저장하지 않습니다**.
- 대화와 스크린샷은 앱이 실행 중인 동안 메모리에만 있고, "새 대화", 어시스턴트 끄기, 앱 종료 시 삭제됩니다. 개발자에게는 아무것도 전송되지 않습니다.
- API 키는 이 앱 전용 서비스 이름으로 Keychain에 저장되며 해당 키의 제공업체에만 전송됩니다. 설정 › 어시스턴트에서 언제든 제거할 수 있습니다.
- 전역 단축키는 어시스턴트를 켠 동안에만 macOS에 등록되며, 앱은 다른 키 입력을 감시하지 않습니다.

## 로컬에 저장하는 것

- 연결한 자격증명과 입력한 어시스턴트 API 키는 이 앱 전용 서비스 이름으로 macOS Keychain에 저장되며 이 앱만 읽을 수 있습니다.
- 사용량 스냅샷, 짧은 사용량 기록, 설정은 앱의 샌드박스 컨테이너(`~/Library/Containers/…/Data/Library/Application Support/AI Token Tracker/`)에 저장됩니다.
- 설정에서 계정을 제거하면 Keychain 항목과 사용량 기록이 삭제됩니다. 앱을 삭제하면 컨테이너가 제거됩니다.

## 선택권

- 홈 폴더 접근을 허용하면 로그인된 계정이 자동으로 연결됩니다. 설정 › 계정에서 계정별로 추적을 끄거나 계정을 제거할 수 있으며, 제거하면 저장된 자격증명과 기록이 삭제됩니다.
- 설정에서 홈 폴더 접근을 언제든 해제할 수 있습니다.

## 문의

<https://github.com/chb6734/aitokentracker-support/issues>에 이슈를 남겨 주세요 (지원 페이지: <https://chb6734.github.io/aitokentracker-support/>).
