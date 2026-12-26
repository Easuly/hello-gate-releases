# Terms of Use (draft)

Effective date: December 27, 2026
Applies to: Hello Gate, a Windows app

> This is a draft for the preview stage. It has not been reviewed by a lawyer.

## 1. What the app does
When a program you chose starts, Hello Gate asks you to confirm it's you (Windows Hello or an app passcode) before the program opens.

## 2. Permitted use
- Free for individuals and companies.
- Use it only on your own PC, or on a PC whose owner has given you permission. Do not use it to lock someone else's PC without permission.
- Do not modify and redistribute the app, and do not distribute something else pretending to be this app.

## 3. Limits you must know
Hello Gate keeps casual snooping out. It does not stop:
- someone with administrator rights on the PC who is determined to turn it off,
- someone who removes the storage drive and reads it on another PC. Hello Gate only stops programs from opening; it does not encrypt files,
- a Windows account that has itself been broken into.

Protect important information with other measures as well, such as a Windows account password and disk encryption.

## 4. What you should be careful about
- If you forget the app passcode, unlocking is difficult. You are responsible for remembering it.
- When away-locking is on, open programs are paused. If you turn off the PC without passing confirmation, you may lose unsaved work.
- If Hello Gate is force-stopped while a program is paused for confirmation, that program is closed too.
- Games are closed and then confirmed instead of paused, to avoid clashing with anti-cheat software. Even so, the possibility that a game objects cannot be ruled out completely.
- Alert emails may be delayed or may not arrive. Do not rely on them as your only warning.
- Locked files and folders are blocked with Windows permissions and hidden, not encrypted. An administrator, or anyone who reads the drive from another PC, can still open them. If you remove the app while items are locked, turn the lock off first, or restore access yourself with `icacls "path" /remove:d *S-1-1-0`.

## 5. Warranty and liability
The app is provided as is. The operator does not promise that it will always work without problems or stop every intrusion.
To the extent the law allows, the operator is not liable for losses such as lost data or interrupted work that arise from using the app.
This does not apply to losses caused by the operator's intent or gross negligence.

## 6. Included material
The app includes the NanumSquareRound font by NAVER under the SIL Open Font License 1.1. The rights to the font belong to NAVER.

## 7. Changes to these terms
If these terms change, the change is announced on the download page and in the app. Continuing to use the app after a change means you accept it.

## 8. Governing law
These terms are governed by the laws of the Republic of Korea.

## 9. Operator and contact
- Operator: Easuly
- Contact: [GitHub Issues](https://github.com/Easuly/hello-gate-releases/issues). Issues are public, so do not post personal information or your passcode.
