<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/keedesk-logo-dark.png">
    <img src="docs/images/keedesk-logo-light.png" alt="KeeDesk — end-to-end encrypted remote access software for Mac and Windows by EGEROBOT" width="420">
  </picture>
</p>

<h1 align="center">KeeDesk — end-to-end encrypted remote access for Mac and Windows</h1>

<p align="center">
  End-to-end encrypted remote access software: reach your own computers, or the computer of someone who allows it. Nothing starts until the person at the screen says yes.
</p>

<p align="center">
  <img alt="macOS available" src="https://img.shields.io/badge/macOS-available-00696F">
  <a href="https://apps.microsoft.com/detail/9P2GW8ZSNHW7"><img alt="Windows available on the Microsoft Store" src="https://img.shields.io/badge/Windows-Microsoft%20Store-00696F"></a>
  <img alt="Encryption" src="https://img.shields.io/badge/encryption-end--to--end-00696F">
  <a href="README.tr.md"><img alt="Türkçe" src="https://img.shields.io/badge/dil-T%C3%BCrk%C3%A7e-844D3E"></a>
</p>

---

> **KeeDesk for Mac is available.** Download the latest version from [Releases](https://github.com/egerobot/keedesk-releases/releases/latest) or from [keedesk.com](https://keedesk.com/en/download.html). Select **Watch → Custom → Releases** above to be notified of new versions.

This repository is the **official download channel for KeeDesk on GitHub**. It holds release files only — no source code. Every macOS release carries a Developer ID signed, Apple-notarized disk image and a zip archive of the app, and every release carries a `SHA256SUMS` file. The Windows app is distributed through the [Microsoft Store](https://apps.microsoft.com/detail/9P2GW8ZSNHW7).

<img src="docs/images/main-en.jpg" alt="KeeDesk main window: this Mac's 9-digit ID and security code, a one-time invitation code, scheduled sessions and devices on the network (sample data)" width="100%">

## Download KeeDesk for Mac

- **[Download KeeDesk.dmg](https://github.com/egerobot/keedesk-releases/releases/latest/download/KeeDesk.dmg)** — always the latest version.
- **macOS 14 Sonoma or later**, Apple silicon and Intel (one universal app).
- Signed with Developer ID and notarized by Apple.
- After installing, KeeDesk checks for updates at launch; you can choose the stable or the beta channel.
- No account is needed to connect. You sign in with an e-mail code only when you want a plan.

## Availability

| Platform | Status |
|---|---|
| **macOS 14 or later** (Apple silicon and Intel) | Available — [download](https://github.com/egerobot/keedesk-releases/releases/latest/download/KeeDesk.dmg) |
| **Windows 10 (1809) and 11** (native WinUI app, x64 and ARM64) | Available — [Microsoft Store](https://apps.microsoft.com/detail/9P2GW8ZSNHW7) |
| **iOS and iPadOS** | In development, not released yet |

KeeDesk is built natively for each system — Swift on the Mac, C# and WinUI on Windows — and every version speaks the same encrypted protocol.

## Connect with a 9-digit ID

Every computer gets a **KeeDesk ID** derived from its own key pair, so no server can invent or reassign it. Type the other side's ID and press Connect. KeeDesk also finds other KeeDesk devices **on the same network**, keeps your **recent sessions** and **favorites**, and lets you rename them. A connection **link or QR code** carries the ID and the full security code, so even the first connection is verified.

KeeDesk first tries a direct connection between the two computers. If a direct connection is not possible, an encrypted relay server forwards data it cannot read.

## The person at the screen decides

<img src="docs/images/access-en.jpg" alt="KeeDesk access settings: allow or block incoming connections and password-only access" width="100%">

- An **accept window** shows who is asking; the person at the screen chooses what the other side may do and can change it during the session.
- A **one-time invitation code** for a single session: it works once and, unless you set a time, expires in two hours.
- **Incoming requests wait in a list** and you accept them in order. Being in the list is not consent — the accept window still appears.
- **Several people in one session.**
- **Session recording** to a video file; the other side is **always told** when recording starts.
- **Whiteboard**: draw on the remote screen.

## Access your own computers

- Access your own computers, protected by a **password**, **two-factor codes (TOTP)** and an **allow list** of IDs; turned off until you switch it on.
- **Permission profiles** decide what a connection may do (default, screen only, full access or your own).
- **Remembered devices** for computers you trust, revocable at once.
- **Turn off incoming connections** in one switch, or let in **only people who know the password**.

## End-to-end encrypted by design

- **End-to-end encryption**: X25519 key exchange, Ed25519-signed handshake, ChaCha20-Poly1305 with a separate key for each direction. Keys live only on the two devices.
- A **security code** (fingerprint) both sides can compare; if a known device's key changes, KeeDesk stops and tells you.
- **The access password is never sent.** The connecting side proves it by answering a challenge bound to that one connection. The computer being reached keeps only a salted **PBKDF2-SHA256** value (310,000 rounds) in its device-only Keychain item.
- Wrong guesses are braked: after five failures each device waits, starting at 30 seconds and doubling up to 15 minutes. A **request-flood guard** limits how many requests can ring at once.
- A **coloured frame** around your screen while someone is connected, an optional **screen lock when the session ends**, and a **connection history** of who connected, how they were let in, what they did and which files moved.

## Plain-language permissions

<img src="docs/images/permissions-en.jpg" alt="KeeDesk macOS permissions, each explained in plain language" width="100%">

On the Mac, KeeDesk shows each permission macOS asks for, says what it is for, and lets you check, request or reset them in one place: **Screen Recording** so the other side can see the screen, **Accessibility** so they can use the mouse and keyboard, and **Full Disk Access** only if you want to send files from folders macOS protects.

## Fast, sharp picture on the Mac

<img src="docs/images/picture-en.jpg" alt="KeeDesk session settings: resolution, frame rate and bit rate limits" width="100%">

- Hardware **HEVC or H.264** encoding and decoding through **ScreenCaptureKit** capture (KeeDesk's own frame and camera window left out) and **VideoToolbox**.
- Still text refined to lossless, full-colour tiles.
- Quality presets (speed · balanced · best), and per-session limits for **resolution, frame rate and bit rate**.
- Multiple monitors, a separate **remote cursor** channel, original or fit-to-window view.

## Everything a session needs

- **Remote control** with mouse and keyboard, Unicode typing and shortcut forwarding (⌘-Tab stays on your Mac); stuck modifier keys are cleared when a session ends.
- **File transfer** with a two-pane file manager: **drag a file onto the remote screen** to send it, or drag a remote file to Finder to receive it.
- **Clipboard sync** for text and images.
- **Chat**, **system sound**, **two-way voice** with microphone choice and test, and **camera** on both sides, off until you switch it on.
- **Screenshots** on the viewing side.
- **Connect from a link** — a `keedesk://` link opens a question, never a session.
- **41 interface languages**, changed in Settings: windows switch at once, the menu bar at the next launch; right-to-left languages mirror the window.

<img src="docs/images/link-en.jpg" alt="KeeDesk connect-from-a-link window: nothing happens until you click Connect" width="100%">

## Plans

KeeDesk is **free for personal use**: sessions on the same network are unlimited; sessions over the internet last up to 30 minutes each and 3 hours a day. Plans are described at [keedesk.com/en/subscription.html](https://keedesk.com/en/subscription.html).

## Verify your download

Every release has a `SHA256SUMS` file.

```bash
shasum -a 256 -c SHA256SUMS --ignore-missing         # expect: KeeDesk.dmg: OK
xcrun stapler validate KeeDesk.dmg                    # expect: The validate action worked!
codesign -dv --verbose=2 /Applications/KeeDesk.app    # after installing
```

The app is signed by **Developer ID Application: EGEROBOT OTOMASYON MUHENDISLIK PROJE DANISMANLIK SANAYI VE TICARET LIMITED SIRKETI (9S8KV52JV4)** and notarized by Apple.

## Frequently asked questions

**How do I connect from one Mac to another?**
Install KeeDesk on both Macs. On the Mac you want to reach, read its 9-digit KeeDesk ID; on the other Mac, type that ID and press Connect. The person at the first Mac accepts the request, and both screens show the same security code. On the same network KeeDesk also lists the other Mac for you.

**Can I reach my own computer when no one is at it?**
Yes, if you switch it on yourself. Access to your own computers is protected by a password, two-factor codes and an allow list, and it is turned off until you switch it on.

**Is KeeDesk free?**
Yes, for personal use. Same-network sessions are unlimited; internet sessions last up to 30 minutes each and 3 hours a day.

**How can I tell if someone is connected to my computer?**
By default, a KeeDesk session starts only after you accept it in the accept window. While someone is connected, a coloured frame surrounds your screen; every connection is written to the connection history; and if the session is recorded you are told.

**Is the connection encrypted? Can the relay server see my screen?**
Every session is encrypted end to end between the two computers. If a direct connection is not possible, an encrypted relay server forwards data it cannot read; it holds no key to open it.

**How do I copy files to the remote computer?**
Open the two-pane file manager, or drop a file onto the remote screen. To take a file, drag it from the remote side into Finder.

**Is there a Windows version?**
Yes. KeeDesk for Windows 10 (1809) and 11 is on the [Microsoft Store](https://apps.microsoft.com/detail/9P2GW8ZSNHW7). It is a native WinUI app and speaks the same encrypted protocol as the Mac app.

**Which macOS permissions does KeeDesk need and why?**
Screen Recording (so the other side can see the screen) and Accessibility (so they can use the mouse and keyboard). Full Disk Access is needed only to send files from folders macOS protects. KeeDesk explains each one and opens the right System Settings page.

## Security reports

See [SECURITY.md](SECURITY.md).

---

<sub>KeeDesk is a product of **EGEROBOT** (EGEROBOT OTOMASYON MÜHENDİSLİK PROJE DANIŞMANLIK SAN. VE TİC. LTD. ŞTİ.), İzmir, Türkiye. KeeDesk is proprietary software; see [LICENSE](LICENSE).</sub>
