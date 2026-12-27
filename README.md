<p align="center">
  <img src="logo.png" width="120" alt="Hello Gate">
</p>

<h1 align="center">Hello Gate</h1>

<p align="center">
  Confirm it's you before chosen Windows apps open.
</p>

<p align="center">
  <a href="https://github.com/Easuly/hello-gate-releases/releases/latest"><img src="https://img.shields.io/github/v/release/Easuly/hello-gate-releases?label=download&color=0071e3&style=flat-square" alt="Download"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-2b2f3a?style=flat-square" alt="Windows 10 / 11">
</p>

---

Hello Gate makes Windows ask who you are before a chosen app opens.
Drop Chrome, Discord, a game or any other app onto the window to lock it. It then opens only after Windows Hello (face, fingerprint or Windows PIN) or an app passcode.

[한국어 설명은 아래에 있어요.](#hello-gate-한국어)

## Download
1. Open the [latest release](https://github.com/Easuly/hello-gate-releases/releases/latest).
2. Download `HelloGateSetup.exe` and run it.
3. Follow the steps: Continue, pick Simple or Full protection, Install, Open Hello Gate.

Windows asks for admin approval during the install. No admin rights? Choose "Install just for me, no admin" on the first page.

The setup only installs. The app itself goes to `C:\Program Files\HelloGate` (or, for "just for me", to `AppData\Local\Programs\HelloGate` in your user folder), so you can delete the setup file afterwards. To update by hand, download the new setup and run it. It asks before replacing the installed version and keeps your settings.

If Windows shows a blue "Windows protected your PC" box the first time:

1. Click **More info**.
2. Click **Run anyway**.

## How to use
1. On first run, choose how to confirm it's you: Windows Hello, or a passcode just for this app.
2. Drop an app or a shortcut onto the window.
3. When that app starts, a confirmation appears first. The app opens only after you pass it.

Turn on "Always on" in Settings to start Hello Gate with Windows and bring it back if someone closes it. Turning it on or off needs administrator approval once.

The app is in English by default. You can switch to Korean, or follow the Windows language, in Settings.

## Updates
Hello Gate checks this repository for a new version. From version 0.4.1 it downloads and installs the new version by itself, after checking two things: that the update notice carries the developer's signature (Easuly), and that the file matches the fingerprint (SHA-256) in that notice. You can turn this off in Settings and update by hand instead.

## Files and folders
On the Files & Folders tab, add a file or folder to lock it. Hello Gate blocks it from being opened or deleted and hides it. Nothing inside is changed. Click the item in the list and confirm it's you to open it; click again to lock it.

This is access blocking, not encryption. Turn the lock off (the power button) before removing the app, so locked items are released.

## The app itself is locked too
Opening the Hello Gate window shows only a lock screen until you confirm it's you, so nobody can browse the list of what you've locked. It locks again when you close or minimize the window, or step away.

## Simple or Full protection
The setup asks which one you want. You can switch later in Settings, on the Security tab.

- **Simple** pauses a locked app as it opens and asks who you are. It changes nothing about your apps. If someone force-closes Hello Gate, locked apps can open for about a second until it comes back.
- **Full** does the same while Hello Gate is running. The moment Hello Gate stops, Windows itself refuses to start your locked apps until it is running again. That includes turning Hello Gate off yourself with the power button: locked apps that are closed stay closed until you turn it back on. Apps you had already opened keep running and are not asked about again. It needs "Always on".

Good to know about Full:
- Always remove Hello Gate from Installed apps. If you delete its folder by hand, locked apps stay blocked. To unblock one, open Command Prompt as administrator and run `icacls "C:\path\to\app.exe" /remove:d *S-1-1-0`.
- It can't block apps from the Microsoft Store.
- Some apps move to a new folder when they update. Add them again after that.
- An administrator can always undo it, and so can the owner of an app that is installed inside their own user folder. Full protection is for other people who use your PC without admin rights.

## Installing and removing
Hello Gate starts by itself when you sign in to Windows, appears in the Start menu, and is listed under Installed apps. If you installed "just for me", turning on "Always on" in Settings moves it to the full install. To remove it, uninstall it from Installed apps. Hello Gate asks you to confirm it's you, releases your locked files and folders, and then removes itself.

## Apps from the Store
Apps installed from the Microsoft Store can't be dropped onto the window. Open the app, then choose "Pick from running apps" at the bottom of the Apps tab.

## Recovery keys
When you create an app passcode, Hello Gate shows three recovery keys once. If you forget the passcode, any one of them lets you set a new one. Each key works once.

## Alert emails (optional)
In Settings you can add an email address. Hello Gate then emails you when the passcode is entered wrong several times, when the app stops unexpectedly, or when protection is turned off. You confirm the address with a 6-character code sent by email.

With an alert email set, you can also reset a forgotten app passcode: choose "Forgot passcode?" on the passcode screen and enter the code that is emailed to you.

## Good to know
- Hello Gate keeps casual snooping out. It cannot stop someone with administrator rights on the PC who is determined to turn it off.
- It does not encrypt files. Locked files and folders are blocked and hidden, not scrambled.
- Games are closed and then confirmed, not paused, so that anti-cheat software is not disturbed.
- Works on 64-bit Windows 10 and 11.

## Privacy
Hello Gate stores the list of locked apps and its settings only on this PC. Windows handles your face and fingerprint; the app receives only the result.
It connects to the internet to check for and download a new version, and sends nothing about this PC when it does. If you turn on alert emails, your email address, the PC's name and the kind of event are sent to the alert server so the email can be delivered.

- [Privacy Policy (draft)](docs/PRIVACY.md)
- [Terms of Use (draft)](docs/TERMS.md)

Questions and reports: [GitHub Issues](https://github.com/Easuly/hello-gate-releases/issues). Issues are public, so please do not post personal information or your passcode.

## Font
NanumSquareRound by NAVER is included under the SIL Open Font License 1.1. [Details](FONT-LICENSE.txt)

---

# Hello Gate (한국어)

윈도우에서 고른 앱을 켤 때마다 본인 확인을 거치게 하는 앱이에요.
크롬, 디스코드, 게임처럼 남이 열면 곤란한 앱을 창에 끌어다 놓으면 잠기고, 윈도우 헬로(얼굴, 지문, 윈도우 PIN)나 앱 암호로만 열려요.

## 받기
1. [최신 버전](https://github.com/Easuly/hello-gate-releases/releases/latest)을 열어요.
2. `HelloGateSetup.exe`를 받아서 실행해요.
3. 안내를 따라가요: Continue, 간편 보호나 완전한 보호 고르기, Install, Open Hello Gate.

설치하는 동안 윈도우가 관리자 승인을 물어봐요. 관리자 권한이 없으면 첫 화면에서 "Install just for me, no admin"을 골라요.

설치 파일은 설치만 해요. 앱은 `C:\Program Files\HelloGate`에 깔려요("나만 쓰게"는 내 사용자 폴더의 `AppData\Local\Programs\HelloGate`). 설치가 끝나면 설치 파일은 지워도 돼요. 직접 업데이트하려면 새 설치 파일을 받아서 실행하면 돼요. 설치된 버전을 바꿀지 먼저 묻고, 설정은 그대로 둬요.

처음 켤 때 윈도우가 파란 "PC 보호" 창을 띄우면:

1. **추가 정보**를 눌러요.
2. **실행**을 눌러요.

## 쓰는 법
1. 처음 켜면 확인 방법을 골라요. 윈도우 헬로 또는 이 앱만의 암호.
2. 잠글 앱이나 바로가기를 창에 끌어다 놓아요.
3. 그 앱을 켜면 본인 확인 창이 먼저 떠요. 통과해야 열려요.

설정에서 "항상 지키기"를 켜면 윈도우를 켤 때 같이 시작하고, 누가 꺼도 다시 켜져요. 켜고 끌 때 관리자 승인이 한 번 필요해요.

앱은 기본이 영어예요. 설정의 언어에서 한국어로 바꾸거나 윈도우 언어를 따르게 할 수 있어요.

## 업데이트
Hello Gate는 이 저장소에서 새 버전이 나왔는지 확인해요. 0.4.1부터는 새 버전을 스스로 받아서 바꿔요. 업데이트 안내문에 개발자(Easuly)의 서명이 붙어 있고, 받은 파일이 그 안내문의 지문(SHA-256)과 같을 때만 써요. 설정에서 끄고 직접 받을 수도 있어요.

## 파일과 폴더
Files & Folders 탭에서 파일이나 폴더를 더하면 잠겨요. 열거나 지우지 못하게 막고 숨겨요. 안의 내용은 바꾸지 않아요. 목록에서 누르고 본인 확인을 하면 열리고, 다시 누르면 잠겨요.

암호화가 아니라 접근을 막는 방식이에요. 앱을 지우기 전에는 전원 단추로 잠금을 꺼서 잠근 항목을 풀어 주세요.

## 앱 자체도 잠겨요
Hello Gate 창을 열면 본인 확인을 하기 전까지는 잠금 화면만 보여요. 무엇을 잠갔는지 다른 사람이 훑어볼 수 없어요. 창을 닫거나 내리거나 자리를 비우면 다시 잠겨요.

## 간편 보호와 완전한 보호
설치 안내에서 둘 중 하나를 골라요. 나중에 설정의 Security 탭에서 바꿀 수 있어요.

- **간편 보호(Simple)**: 잠근 앱이 켜지면 멈추고 본인 확인을 받아요. 앱에는 아무것도 바꾸지 않아요. 누가 Hello Gate를 강제로 끄면, 다시 켜질 때까지 1초쯤 잠근 앱이 열릴 수 있어요.
- **완전한 보호(Full)**: Hello Gate가 돌고 있는 동안은 간편 보호와 같아요. Hello Gate가 꺼지는 순간부터 다시 켜질 때까지는 윈도우가 잠근 앱의 실행 자체를 막아요. 전원 단추로 Hello Gate를 직접 껐을 때도 마찬가지예요. 꺼져 있는 잠근 앱은 다시 켤 때까지 열리지 않아요. 이미 열어 둔 앱은 그대로 돌고, 다시 묻지 않아요. "Always on"이 켜져 있어야 해요.

완전한 보호를 쓸 때 알아둘 것:
- 지울 때는 꼭 "설치된 앱"에서 제거해요. 폴더만 손으로 지우면 잠근 앱이 막힌 채 남아요. 그럴 때는 관리자 권한 명령 프롬프트에서 `icacls "C:\앱\경로\app.exe" /remove:d *S-1-1-0`을 실행하면 풀려요.
- 마이크로소프트 스토어에서 받은 앱은 막지 못해요.
- 업데이트할 때 폴더가 바뀌는 앱은 업데이트 뒤에 다시 등록해 주세요.
- 관리자는 언제든 풀 수 있어요. 자기 사용자 폴더에 깔린 앱은 그 사용자도 풀 수 있어요. 완전한 보호는 관리자 권한 없이 이 PC를 쓰는 다른 사람을 막기 위한 거예요.

## 설치와 제거
Hello Gate는 윈도우에 로그인하면 스스로 켜지고, 시작 메뉴와 "설치된 앱" 목록에 올라가요. "나만 쓰게" 설치했다면 설정에서 "Always on"을 켜면 모두를 위한 설치로 옮겨 가요. 지울 때는 "설치된 앱"에서 제거하면 돼요. 본인 확인을 한 뒤 잠근 파일과 폴더를 풀고 스스로 지워져요.

## 스토어에서 받은 앱
마이크로소프트 스토어에서 받은 앱은 창에 끌어다 놓을 수 없어요. 그 앱을 켠 다음, Apps 탭 아래의 "Pick from running apps"에서 골라요.

## 복구 키
앱 암호를 만들면 복구 키 세 개를 한 번 보여 줘요. 암호를 잊었을 때 아무 키나 하나로 새 암호를 정할 수 있어요. 키 하나는 한 번만 쓸 수 있어요.

## 알림 메일 (선택)
설정에서 이메일 주소를 등록할 수 있어요. 그러면 암호를 여러 번 틀리거나, 앱이 갑자기 꺼지거나, 잠금을 끄면 메일로 알려 줘요. 주소는 메일로 온 6자리 코드로 확인해요.

알림 메일을 등록해 두면 앱 암호를 잊었을 때도 다시 정할 수 있어요. 암호 입력 화면에서 "암호를 잊었어요"를 누르고 메일로 온 코드를 넣으면 돼요.

## 알아둘 것
- Hello Gate는 일상적인 엿보기를 막는 도구예요. PC의 관리자 권한을 가진 사람이 작정하고 끄는 것까지 막지는 못해요.
- 파일을 암호화하지는 않아요. 잠근 파일과 폴더는 내용을 바꾸지 않고 막고 숨겨요.
- 게임은 부정행위 방지 프로그램과 부딪치지 않게, 멈추지 않고 끈 다음 확인해요.
- 윈도우 10과 11, 64비트에서 돌아가요.

## 개인정보
Hello Gate는 잠근 앱 목록과 설정을 이 PC 안에만 저장해요. 얼굴과 지문은 윈도우가 처리하고 앱은 결과만 받아요.
인터넷에는 새 버전을 확인하고 받을 때 접속하고, 그때 이 PC의 정보는 보내지 않아요. 알림 메일을 켜면 메일을 보내기 위해 이메일 주소, PC 이름, 무슨 일인지가 알림 서버로 가요.

- [개인정보처리방침 (초안, 영어)](docs/PRIVACY.md)
- [이용약관 (초안, 영어)](docs/TERMS.md)

문의는 [GitHub Issues](https://github.com/Easuly/hello-gate-releases/issues)에 남겨 주세요. 누구나 볼 수 있는 곳이니 개인정보나 앱 암호는 적지 마세요.

## 글꼴
네이버의 나눔스퀘어라운드를 SIL Open Font License 1.1에 따라 넣었어요. [자세히](FONT-LICENSE.txt)
