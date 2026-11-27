<p align="center">
  <img src="assets/mercury-icon-256.png" width="128" height="128" alt="Mercury Device Commander icon">
</p>

<h1 align="center">Mercury Device Commander</h1>

<p align="center">
  <strong>Let your AI assistants work on your Mac.</strong><br>
  Screen, files, programs and connected phones, under your control.
</p>

<p align="center">
  <a href="https://github.com/Merling555/mercury-releases/releases/latest"><strong>Download for macOS</strong></a> ·
  <a href="https://mrcury.app/">Website</a> ·
  <a href="https://mrcury.app/pricing">Pricing</a> ·
  <a href="https://mrcury.app/security">Security</a> ·
  <a href="mailto:office@merlin-partners.com">Support</a>
</p>

<p align="center">English · <a href="README.ru.md">Русский</a></p>

---

This repository is the public download page of Mercury. It holds **installers and documentation only**. The source code is closed and is not published here (see [License](#license)).

## What Mercury is

Mercury is a Mac app. You install it once, and the AI assistants you already use (Claude, ChatGPT, Codex, Cursor, Antigravity and other MCP clients) can work on your own computer: take a screenshot, read and write files, run a program, open an app, and more. You decide which assistant gets which access, and you can switch any of them off.

## What your assistant can do

| Area | What it can do |
|---|---|
| See | Take a screenshot of the Mac screen |
| Files | Read a text file, list a folder, write a text file, get system information |
| Programs | Run a program with an explicit list of arguments (no shell), open an app, a file or a link, run an AppleScript |
| Type and click | Type text exactly in any language, click through one app window with accessibility clicks |
| Phones | Android: list devices, tap, swipe, type text and press keys through `adb` (adb must be installed). iPhone and iPad: list connected devices only |
| Tasks | Check or cancel queued screen tasks |

## Works with

| AI assistant | How it connects | Status |
|---|---|---|
| Claude Code | One command | Used on our work Mac |
| Claude Desktop | Settings entry | Standard MCP setup, not yet tested by us in this form |
| Codex | One command | Used on our work Mac |
| Cursor | Settings entry | Used on our work Mac |
| Antigravity | Settings entry | Used on our work Mac |
| ChatGPT | OpenAI secure tunnel (advanced setup) | Used on our work Mac |
| Gemini CLI | Standard MCP setup | Not yet tested by us |

Step-by-step pages for each assistant: [mrcury.app/connect](https://mrcury.app/connect).

## Plans

| Plan | What you get |
|---|---|
| **Free** | 100 actions per day on one Mac |
| **Commander** | Full single-Mac control, 20 USD per month for one Mac (checkout is not open yet) |
| **Fleet** | Several Macs for teams: in development, waitlist |
| **Mesh** | Planned, after Fleet |

Details and terms: [mrcury.app/pricing](https://mrcury.app/pricing). Sign-in with Google or email is planned; no date is announced.

## Requirements

- Mac with Apple Silicon (M1 or later)
- macOS 13 (Ventura) or later

## Install

Download the `.dmg` file from the [latest release](https://github.com/Merling555/mercury-releases/releases/latest), or from [mrcury.app/download](https://mrcury.app/download).

> **Not signed by Apple yet.** Version 1.1.0 is not signed with an Apple Developer ID and is not notarized, so macOS shows a warning the first time you open it. The three steps below open it safely. Do this only with a file you downloaded from this page or from mrcury.app, and only if the checksum matches.

<table>
  <tr>
    <td width="33%"><img src="assets/install-step-1-en.png" alt="Step 1: click Done in the Mercury Not Opened window"></td>
    <td width="33%"><img src="assets/install-step-2-en.png" alt="Step 2: Privacy and Security, click Open Anyway"></td>
    <td width="33%"><img src="assets/install-step-3-en.png" alt="Step 3: confirm with Open Anyway"></td>
  </tr>
</table>

1. Open the `.dmg` and drag **Mercury Device Commander** to **Applications**. Open it from Applications by double-clicking.
2. macOS shows "Mercury Not Opened". Click **Done**, not "Move to Trash".
3. Open **System Settings, Privacy & Security**, scroll to **Security**, click **Open Anyway** next to Mercury and confirm with your password or Touch ID. Confirm once more if asked. On macOS 13 and 14 it is simpler: right-click Mercury in Applications, choose **Open**, then **Open** again.

The window drawings above are simplified. The look of the windows and the order of confirmations can differ between macOS versions.

### Check the download

Each release has a `.sha256` file next to the installer. In Terminal:

```bash
shasum -a 256 ~/Downloads/Mercury-Device-Commander-1.1.0-arm64.dmg
```

The first 64 characters must equal the checksum on the release page and on [mrcury.app/download](https://mrcury.app/download). A matching checksum shows that the file arrived intact. It does not show who made it, so download only from the links above.

### Permissions

The first time a feature needs it, macOS asks for permission: **Accessibility** (to click and type), **Screen Recording** (to see the screen), **Automation** (to control other apps). Grant only what you need. You can revoke any permission later in System Settings.

## Safety and privacy

- Everything runs on your Mac. The local service listens on `127.0.0.1` only.
- Each AI assistant has its own revocable key. Revoking one does not affect the others.
- Every call is written to a local log (assistant, tool, result, time). The contents of requests are not stored.
- Only one assistant at a time uses the screen.
- If a connection drops, Mercury does not repeat an action it has already done.
- **Version 1 does not ask for confirmation before each action.** Actions run according to the profile you give the assistant: full access, a list of named tools, or read-only. Mercury is not a sandbox: it is a privileged tool for the owner of the Mac.

More: [Security](https://mrcury.app/security), [Privacy policy](https://mrcury.app/privacy), [Terms of service](https://mrcury.app/terms).

## License

Mercury Device Commander is proprietary software. The source code is closed. This repository contains installers and documentation only. See [LICENSE](LICENSE) and the [Terms of service](https://mrcury.app/terms).

## Support

Write to [office@merlin-partners.com](mailto:office@merlin-partners.com). Monday to Friday, 10:00 to 18:00 Astana time (UTC+5).

---

Made by **Merlin&Partners**, Astana, Kazakhstan.
