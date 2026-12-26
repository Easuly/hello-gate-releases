# Privacy Policy (draft)

Effective date: December 27, 2026
Applies to: Hello Gate, a Windows app

> This is a draft for the preview stage. It has not been reviewed by a lawyer.

## In short
Hello Gate keeps your information on your PC. Nothing about you leaves the PC unless you turn on alert emails, and then only what is listed in section 3.

## 1. What is stored, and where
| Information | Where | Why |
|---|---|---|
| The list of locked programs (name, publisher, file location) and of locked files and folders (their paths) | `%ProgramData%\HelloGate\config.txt` | To know which programs to lock |
| Settings (how you confirm, away time, language and so on) | Same file | To work the way you chose |
| A one-way scrambled form of your app passcode | Same file | To check the passcode. The passcode itself is not stored |
| The number of wrong passcode tries and when you can try again | Same file | To stop someone from guessing the passcode |
| Your alert email address and a proof that it was verified, if you turn alerts on | Same file | To send alert emails |
| An activity log (when something was locked or opened) | `%LOCALAPPDATA%\HelloGate\log.txt`, `%ProgramData%\HelloGate\service.log` | To find the cause when something goes wrong |

## 2. What is not stored
- Biometric information such as your face or fingerprint. Windows Hello is handled by Windows; the app only learns whether you passed.
- Your Windows account password or PIN.
- Anything inside a locked program: its contents, its screen, or what you type.
- Usage statistics or advertising identifiers.

## 3. What is sent over the internet
**Updates.** The app checks GitHub for a new version and downloads it (a small notice file and the app file). Nothing about your PC is sent when it does. You can turn automatic updates off in Settings.

**Alert emails (optional, off by default).** If you enter an email address in Settings, the app sends the following to the Hello Gate alert server:
- your email address,
- the name of your PC,
- which event happened (wrong passcode several times, force-stopped, or turned off),
- your language setting.

The alert server runs on Vercel and sends the email through Resend. The server keeps no database of addresses. Vercel and Resend keep their own technical logs, such as the request time, IP address, and a record of the emails sent, under their own policies. The list of locked programs and your passcode are never sent.

By entering your address and the verification code, you agree to this. Turning alerts off in Settings removes the address from your PC and stops all sending.

## 4. How long it is kept, and how to delete it
Information stays on your PC until you delete it. Deleting the folders in the table above removes all of it.
Turning off "Always on" removes the background service, but keeps the locked list and settings so you can use them again.

## 5. Your rights
You can see, change and delete your information. Because it is on your own PC you can do this yourself. If you need help, contact us below.

## 6. Operator and contact
- Operator: Easuly
- Contact: [GitHub Issues](https://github.com/Easuly/hello-gate-releases/issues). Issues are public, so do not post personal information or your passcode.

## 7. Changes
If this policy changes, the change is announced on the download page and in the app.
