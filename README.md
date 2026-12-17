# Eezzebuild for PCs

The installers that put Eezzebuild on a branch or office PC: an icon and a window of its own, the PC's branch on the
sign-in page, and selling when the internet is down. Each person still signs in with their own account.

## Install

**Windows:** download [Eezzebuild-Setup.exe](https://github.com/Eezzebuild-IT/eezzebuild-app/releases/latest/download/Eezzebuild-Setup.exe),
open it, and choose **Till** or **Office PC**. If Windows says it does not know the program, choose **More info**, then **Run anyway**.

**Fedora**, in the terminal:

```bash
curl -fsSL https://github.com/Eezzebuild-IT/eezzebuild-app/releases/latest/download/eezzebuild-app.sh | sudo PC=till bash
```

Use `PC=office` for an office PC. Add `CODE=<branch code>` so the PC can sell when the internet is down; IT makes the code.

## Updates

Every PC looks here for a new release 2 minutes after it starts and at 06:00, and installs it by itself. Each release is signed
with Eezzebuild's own key, and a PC refuses a file that does not carry the signature.

## What is in a release

| File | For |
|---|---|
| `Eezzebuild-Setup.exe`, `Eezzebuild-Setup.exe.issig` | Windows, and its signature (Inno Setup) |
| `eezzebuild-app.sh`, `eezzebuild-app.sh.sig` | Fedora, and its signature (Ed25519) |
| `version.txt` | The newest version, which the PCs compare with their own |

The installers are made in Eezzebuild's own repository and published here by its release script. Nothing is built in this one.
