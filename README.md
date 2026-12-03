# ⎈ Helm

**Your coding agents, on your own machine, from any device.**
Run Claude Code, Codex, Gemini, OpenCode, Grok or Copilot on a server or a laptop you own, and drive the chats, terminals and files from your phone, tablet or browser.

```
 📱 phone · 💻 laptop  ──https──▶  ⎈ Helm on your machine  ──▶  agents · terminals · files
```

---

## Install

One line. It downloads a ready-to-run bundle for your machine (checked with sha256), sets everything up and prints your login.

**Linux** (a VPS or a home box)
```sh
curl -fsSL https://github.com/deepak1-1/helm-releases/releases/latest/download/get-helm.sh | sudo sh -s -- install
```

**macOS**
```sh
curl -fsSL https://github.com/deepak1-1/helm-releases/releases/latest/download/get-helm.sh | sh -s -- install
```

**Windows 10/11** (Administrator PowerShell, installs into WSL2)
```powershell
irm https://github.com/deepak1-1/helm-releases/releases/latest/download/get-helm.ps1 | iex
```

When it finishes you'll see:

```
✅ Helm is up → https://your-machine/
   sign in as admin · password ••••••••••••  (shown once)
```

---

## First 5 minutes

| | Step | Where |
|---|---|---|
| 1 | **Sign in** as `admin` with the printed password | the address it printed |
| 2 | **Add Claude** (or another agent) | Settings › Providers › Install, then Settings › Claude account |
| 3 | **Pick your project folders** | Settings › Root folders |
| 4 | **Get the phone app** | Android: Settings › Android app (or the APK below) · iPhone: Safari › Share › Add to Home Screen |
| 5 | **Pair your phone** | run `helmctl pair` and scan the QR, or type the address in the app |

> **Helm on a laptop and a phone without Tailscale?** Turn on Funnel so any phone can reach it: `sudo helmctl funnel on`

---

## Everyday commands

| Command | What it does |
|---|---|
| `sudo helmctl update` | update Helm (and the Android app it serves) to the latest release |
| `helmctl doctor` | check every part and say what's wrong |
| `helmctl pair` | QR code to add this Helm to the phone app |
| `sudo helmctl funnel on` / `off` | let phones without Tailscale reach a laptop's Helm (or stop) |
| `sudo helmctl tls --mode letsencrypt` | a real certificate for a public server |
| `sudo gw-passwd admin` | change the admin password |
| `sudo helmctl uninstall` | remove Helm |

---

## Downloads in each release

| File | For |
|---|---|
| `helm-android.apk` | the Android app (one app for all your Helms) |
| `helm-linux-x64.tar.gz` · `helm-linux-arm64.tar.gz` | Linux bundles |
| `helm-darwin-arm64.tar.gz` | macOS (Apple silicon) bundle |
| `helm.tar.gz` | the app alone, for other machines |
| `get-helm.sh` · `get-helm.ps1` | the installers above |

Every file has a `.sha256` beside it. Latest release: **[releases/latest](https://github.com/deepak1-1/helm-releases/releases/latest)**

---

## Good to know

- **Cloud server on a bare IP:** open ports 80 and 443 in your provider's firewall; Helm opens the server's own.
- **Laptops and home machines** are reached over Tailscale by default (nothing on your Wi-Fi sees Helm); a cloud server gets public https.
- **Re-running the installer is safe:** it picks up where it stopped and keeps how the machine is reached.
- **Something off?** `helmctl doctor` names the broken part and the command that fixes it.

<sub>The code lives in a private repository; only release files are published here.</sub>
