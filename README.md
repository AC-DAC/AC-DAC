# Hey, I'm Alex 👋
My background is in IT/Multimedia with over 15 years of experience across design, digital production, web and software development. I build and maintain self-hosted infrastructure, automate deployment pipelines, and apply systems thinking from a production background to the infrastructure layer.
 
I started in graphic design where details matter because someone experiences them. Then spent over a decade as a Digital Producer, translating between human experience and technical execution. The infrastructure work is the same translation problem, just further down the stack.
 
        ┌─────────────────────────────┐
        │         ABSTRACTION         │
        │   patterns · systems ·      │
        │   architecture · strategy   │
        └──────────────┬──────────────┘
                       │
                       ▼
        ┌─────────────────────────────┐
        │           BRIDGE            │
        │   translation · context ·   │
        │   documentation · empathy   │
        └──────────────┬──────────────┘
                       │
                       ▼
        ┌─────────────────────────────┐
        │           DETAIL            │
        │   precision · execution ·   │
        │   implementation · craft    │
        └──────────────┬──────────────┘
                       │
                       └──────────────────────────────┐
                                                      │
        ┌─────────────────────────────┐               │
        │         ABSTRACTION         │◄──────────────┘
        │   informed by detail ·      │
        │   grounded · accurate       │
        └─────────────────────────────┘
 
---
 
## What I'm working on

**Lingus** — translation accuracy on live calls, Story (read-along Korean stories, voiced line by line, read back and scored), and spoken scoring. Production deployed at `lingus.alexchuc.au`.

**Grotto** — an offline AI story game, built to see how far prompt engineering and code-level guardrails can take a small local model before reaching for a bigger one. Models are compared by quantisation benchmark, pre-registered blind evaluation and long play sessions; it runs on Ollama with prompt caching, in an Ink terminal UI that's also playable from a phone over local HTTPS. Private for now.

---

## Projects
 
### [Lingus — Live Korean Translator & Language Learning](https://github.com/AC-DAC/Lingus-Public)
Self-hosted Korean ↔ English language tool built for live calls (voice/video) with Korean-speaking family and for structured study between calls. Three tabs: **Listen** (real-time KO→EN transcription), **Speak** (a face-to-face EN ⇄ KO conversation, on one phone or two), and **Study** (staged curriculum, read-along stories, spoken scoring, spaced recall).

The core problem: every common translation app stops transcribing on silence. Natural conversation — especially with an elder speaker — has 3–5 second pauses between thoughts. A secondary constraint shaped the whole architecture: the target phone runs GrapheneOS, which blocks Google Play Services and the browser-native Web Speech API entirely. That pushed the full STT/translation/TTS stack off-device onto edge compute.

```
┌──────────────────────────────────┐
│  Mac (BlackHole virtual audio)   │
│  captures call audio digitally   │
└────────────┬─────────────────────┘
             │ 1. clean audio, no re-recording
             ▼
┌──────────────────────────────────┐
│  Browser — React SPA             │
│  AudioWorklet · silence-boundary │
│  VAD segments per utterance      │
└────────────┬─────────────────────┘
             │ 2. WAV per utterance
             ▼
┌──────────────────────────────────┐
│  Whisper → STT                   │
│  (whisper.cpp on the Mac for     │
│  calls; Workers AI on the phone) │
│  Gemma 4 on Workers AI →         │
│  translation (both directions,   │
│  10-line rolling context window) │
└────────────┬─────────────────────┘
             │ 3. static build + Pi-side persistence
             ▼
┌──────────────────────────────────┐
│  Pi 4B (self-hosted)             │
│  nginx · Cloudflare Tunnel       │
│  studystore service (Python)     │
│  EchoVoice Korean audio clips    │
│  (no inbound ports required)     │
└──────────────────────────────────┘
```

Key implementation decisions:

- **STT: Whisper → Azure → local Whisper.** Workers AI queueing stalled Whisper mid-call (4.5s mean, spikes to 11.6s), so Azure (1.1s) replaced it. Azure was later removed entirely: no paid speech service, call audio never leaves the Mac, and its Korean voice was rejected on all 10 lines of a blind listening test. Local whisper.cpp now runs at a 1.1s median on a 210-clip benchmark, level with Azure.
- **Voices from EchoVoice** — fine-tuned Qwen3-TTS, pre-rendered and served from the Pi.
- **Graded on being understood, not on accent.** The transcript is compared to the target by sound through a Korean pronunciation converter — native-model accent scores had marked word-perfect lines as mispronounced.
- **AudioWorklet with silence-boundary VAD** replaced MediaRecorder — fixed-interval chunking cut Korean's SOV sentences mid-utterance.
- **Gemma 4 over Llama** after benchmarking concurrent load and Korean subject-pronoun accuracy.
- **The LLM does language; code does the math.** A deterministic numeral parser handles dates, times and money after consistent model errors.
- **Client-side idiom dictionary** flags figurative meanings, matched by pattern so it survives STT errors.
- **Pi-side persistence** for Study and Speak after browser localStorage was evicted under memory pressure; **Cloudflare Tunnel** after the ISP blocked inbound ports.

![Lingus Listen — live Korean transcription with pipeline health rail](assets/screenshots/listen-1.png)

Presented at the Claude Community Brisbane meetup (24 September 2026): *From Silence to Understanding: Building a Live Korean Translator*.

`React` `Cloudflare Workers AI` `Gemma 4` `Whisper` `whisper.cpp` `Python` `nginx` `Cloudflare Tunnel` `Cloudflare Access` `Let's Encrypt` `systemd` `Raspberry Pi`
 
---

### [EchoVoice — Local Voice Engine & Audiobook Studio](https://github.com/AC-DAC/EchoVoice-Public)
A voice engine on the Mac: text in, natural-sounding speech out, with every take judged before it ships. It produces all of Lingus's Korean audio, turns PDFs and notes into audiobooks in a local studio, and voices a desktop assistant.

The core problem wasn't the model, it was quality control: an open TTS model invents rhythm and emphasis on every take, and no automatic signal predicted what a listener would reject (Whisper confidence, pace and transcript match all scored AUC 0.50–0.60 against marks by ear). So EchoVoice is mostly the machinery around the model.

https://github.com/user-attachments/assets/4f4eb768-b2ce-4cdc-859a-20235a1dbd5d

```
text → spoken form → Qwen3-TTS (MLX) → judge → keep or re-roll → mp3 + manifest
                                         │
     words heard (Whisper) · dropped words (MMS) · voice match (ECAPA) · quality (UTMOS) · signal checks
```

Key implementation decisions:

- **A judge on every take.** Best-of-N rendering: a take that misreads, drops a word, drifts from the voice or ends abruptly is re-rolled; a line that still fails is flagged for review, never shipped silently. Thresholds are calibrated per voice from takes marked by ear.
- **Blind listening tests decide.** Each voice was chosen and tuned in shuffled, unlabelled sets with a control and a hidden duplicate. The Korean voice was fine-tuned on approved takes (Qwen's single-speaker fine-tuning ported to Apple Silicon) and scored 39/40 blind; Azure's Korean voice was rejected 10/10 in the same method.
- **Audiobooks end to end.** PDFs read by layout (headers, footers, page numbers and citations dropped), a spoken-form pass ("p. 42" → "page 42"), a read-along view with the word being spoken highlighted, and chapter summaries from a local LLM.
- **Two processes.** The studio loads no models (≈56 MB); a render worker starts on demand and exits when idle.
- **Memory at scale.** A 32.7-hour narration exposed a 68 GB "leak" that was three models ratcheting together on long audio (fixed by 60 s windows: +9.9 GB → +0.5 GB) and a 42 GB join (now streamed: 263 MB peak, byte-identical output).
- **No cloud TTS.** Rendering stays on the Mac; finished audiobooks are copied to the Pi, where a separate listen-only site behind Cloudflare Access plays them while the Mac is asleep.

![EchoVoice — Read view with the chapter summary (public-domain mockup)](assets/screenshots/echovoice-audiobook-read.png)

`Python` `Qwen3-TTS` `MLX` `whisper.cpp` `Silero VAD` `MMS` `SpeechBrain ECAPA` `UTMOS` `PyTorch (MPS)` `Ollama` `Gemma 4` `ffmpeg` `pytest`
 
---

### [FitForge](https://github.com/AC-DAC/FitForge-Public)
Privacy-first workout tracking app for Android. No ads, no account required, all data stored on-device. Features custom workout creation, guided session mode, stats and insights, reminders, and QR code workout sharing. Built in React Native / Expo with a custom Material Design-inspired design system. Currently in closed testing on the Google Play Store.
 
CI/CD: every pull request runs Jest and an Expo bundle check. Release bundles are built locally with EAS Build, with R8 minification, and uploaded to the Play Store internal track; a GitHub Actions `test → build → submit` chain on version tags (EAS Submit through a least-privilege Google Service Account) is kept as the fallback. Actions pinned to immutable commit SHAs with `permissions: contents: read` at workflow level. Lefthook + gitleaks for secret scanning on every commit and across history before every push, and gitleaks again in CI on every push and PR.

Security audit workflow, separate from the release pipeline (every PR, weekly, on demand): `npm audit` fails on any high/critical advisory not in an allowlist, and each allowlist entry records why it's tolerable and a review-by date. Where a patched release exists, the transitive dependency is pinned via `overrides` instead — a new third-party advisory flags a PR rather than blocking a tagged release.
 
<table>
  <tr>
    <td><img src="assets/screenshots/fitforge-phone-screenshots-01.png" width="220"/></td>
    <td><img src="assets/screenshots/fitforge-phone-screenshots-02.png" width="220"/></td>
    <td><img src="assets/screenshots/fitforge-phone-screenshots-03.png" width="220"/></td>
  </tr>
</table>
<table>
  <tr>
    <td><img src="assets/screenshots/fitforge-tablet-screenshots_7-4.png" width="340"/></td>
    <td><img src="assets/screenshots/fitforge-tablet-screenshots_7-5.png" width="340"/></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/fitforge-tablet-screenshots_10-6.png" width="340"/></td>
    <td><img src="assets/screenshots/fitforge-tablet-screenshots_10-7.png" width="340"/></td>
  </tr>
</table>
`React Native` `Expo` `GitHub Actions` `EAS Build` `Jest` `Android`
 
---
 
### [Quicklinks](https://github.com/AC-DAC/Quicklinks-Public)
WordPress plugin built at Ironbark Marketing that generates a branded link directory page at `yourdomain.com/quicklinks/`. Customisable profile image, background and button colours, drag-and-drop link reordering. Tested up to WordPress 7.1 / PHP 8.3.

Key implementation decisions: virtual page architecture (rewrite rule + `template_include`) replaces the original auto-created WordPress page — nothing exists to accidentally delete or conflict with; per-version upgrade routine trashes the legacy page on overwrite-install. Self-hosted update pipeline via WordPress's native `update_plugins_ironbarkmarketing.com` filter (WP 5.8+) — token-gated JSON manifest on the Ironbark server feeds the standard wp-admin update UI and Dashboard → Updates, so clients update Quicklinks like any other plugin. CI/CD pipeline via GitHub Actions: PHPCS + WordPress-Extra ruleset, zip packaging, GitHub Release, and automated FTPS deploy of the zip and regenerated manifest to the update server on every version tag.
 
<table>
  <tr>
    <td><img src="assets/screenshots/quicklinks-screenshot-1.jpg" width="340"/></td>
    <td><img src="assets/screenshots/quicklinks-screenshot-2.jpg" width="220"/></td>
    <td><img src="assets/screenshots/quicklinks-screenshot-3.jpg" width="220"/></td>
  </tr>
</table>
`WordPress` `PHP` `GitHub Actions` `PHPCS`
 
---
 
 
### [Pi NAS — Self-Hosted Network Storage](https://github.com/AC-DAC/pi-nas)
Self-hosted NAS on a Raspberry Pi 4B, replacing an end-of-life Netgear ReadyNAS. Two 1TB NVMe SSDs in a software RAID 1 array via mdadm, served through FileBrowser Quantum over the local network. Daily dated snapshots of selected folders from connected devices via rsync over SSH (hard-linked to the previous day, 30 kept, root-only), managed by anacron.
 
Key implementation decisions: OMV rejected to avoid conflicts with existing Pi services; Time Machine rejected (all-or-nothing system backup); cron replaced with anacron for missed-run tolerance; FileBrowser original replaced with Quantum fork after diagnosing a routing bug in v2.63.4; powered USB hub added after diagnosing Pi 4B USB power budget limitation via dmesg. CVE patched same session as release.
 
Monitoring stack: Node Exporter, Grafana Alloy, and Prometheus + Loki + Grafana (Docker Compose) on the Pi, with data on the array. It moved off a separate laptop host after sleep gaps caused false alerts; the shared failure domain is covered by external checks from a phone (Pi reachability, and Grafana health through Cloudflare Access that admits only the enrolled device). Custom textfile collector metric for backup job success (`backup_last_success`); array health from Node Exporter's native mdadm metrics. Centralised log aggregation via Alloy → Loki, for the Pi and the router — UFW blocks, SSH failures, sudo events and kernel disk errors queryable in Grafana. Alert rules, provisioned from git, email on array degradation, USB/disk link errors (early warning before a disk is dropped), boot card errors, low disk space, failed or stale backups (per job), DNS not answering, host unreachable, high CPU or temperature, pending security updates and SSH brute force — each repeating at most daily. Monthly mdadm scrub checks both mirrors.

Update management: container images pinned to exact versions, with self-hosted Renovate on GitHub Actions (private GitHub App, 7-day release age) covering this and my other repos from one shared preset: weekly PRs, minor and patch updates merged automatically once CI passes, majors reviewed by hand. Here, where a merge is a deploy, every update waits for review. FileBrowser Quantum updates run through an Ansible playbook that backs up the binary and database, health-checks, and rolls back automatically on failure. The Cloudflare Tunnel connector gets the same treatment: a daily check against Cloudflare's apt source logs to Loki, Grafana emails when an update is out, and a playbook keeps the previous binary, checks the tunnel reconnects and a public site answers through it, and puts the old binary back if not. Live app data sits on the array, not the SD card; the Pi's config, the app databases and the observability data are backed up to the NAS nightly, and every backup has passed a restore drill. A Loki alert on failed certbot renewals was added after renewals were found to have failed silently for a month (revoked API token).
 
External access via Cloudflare Tunnel — replaces port forwarding after ISP change blocked inbound ports on residential plan. Pi IP fixed via a DHCP reservation on the router.
 
![Pi Monitor Dashboard](https://raw.githubusercontent.com/AC-DAC/pi-nas/main/assets/screenshots/grafana-pi-monitor.png)
 
`mdadm` `ext4` `rsync` `anacron` `systemd` `Linux` `SSH` `Prometheus` `Grafana` `Node Exporter` `Loki` `Alloy` `Cloudflare Tunnel` `Renovate` `Ansible`
 
---
 
### [Pi-hole — Network-Wide DNS Filtering & Security Review](https://github.com/AC-DAC/pihole-dns-filtering)
Network-wide DNS-based ad/tracker filtering for the home lab, deployed on the same Raspberry Pi 4B already running Pi NAS and Aersia. No application code in this repo — the deliverable is the architecture, the security review process, and two debugging case studies, written up as a standalone documentation repo rather than a thing to clone and run.
 
Key implementation decisions: four-category security review applied to the install script before execution (external fetches, obfuscation, excessive permissions, rogue persistence) rather than trusting `curl | bash` on faith; failure-domain analysis rejecting a second Pi-hole as DNS2 fallback since it would share the same host/power/storage as the primary; DNS-01 (not HTTP-01) certificate challenge for an intentionally internet-unreachable admin subdomain. Diagnosed and resolved a live incident where a port-binding conflict silently broke an unrelated service's IPv6 traffic, and separately ruled out a false alarm that looked like a filtering failure but traced to an unrelated browser privacy setting.

Updates: `pihole -up` can't be version-pinned, so a daily systemd timer logs version state to the journal → Alloy → Loki, and a Grafana alert rule (provisioned from git) emails when an update is pending. An Ansible playbook applies it: Teleporter backup, update, DNS health check, settings restored on failure.
 
```
  LAN device ──▶ Filtering host ──▶ Matches blocklist?
                                       │             │
                                      yes            no
                                       │             │
                                       ▼             ▼
                              0.0.0.0 / NXDOMAIN   Forward to
                              (blocked locally)     upstream resolver
```
 
`Linux` `DNS` `Nginx` `systemd` `Let's Encrypt` `Security Review` `Raspberry Pi` `Ansible` `Grafana`
 
---
 
### [repo-baseline — Shared Repo Tooling](https://github.com/AC-DAC/repo-baseline)

One source of truth for git hooks, dependency updates and CI across 21 repositories. Every repo pulls its hooks (gitleaks, private-terms and secret-file checks, a full-history scan before push) from here through lefthook remotes, so a fix lands everywhere at once. A shared Renovate preset drives self-hosted Renovate: weekly PRs, minor and patch updates merged automatically once CI passes, majors reviewed by hand, and per-repo opt-outs where CI can't vouch for an update. Private repos, which get no GitHub secret scanning on a personal account, also run gitleaks in CI on every push and PR; public repos rely on GitHub's secret scanning and push protection, and one default security policy covers every repo. CI starters, a PR template that records what was and wasn't verified, and a script that creates or retrofits a repo onto the baseline in one command.

`Lefthook` `gitleaks` `Renovate` `GitHub Actions` `Bash`

---

### [Aersia VIPVGM Player — Self-Hosted Fork](https://github.com/AC-DAC/aersia-vip-player-self-hosted-fork)
Self-hosted video game music player running on a Raspberry Pi 4B. Forked and significantly extended from an upstream HTML5 player: migrated playlist parsing from XML to JSON (vipvgm.net API), added sequential playback mode, Source playlist with CDN fallback logic, and Omni playlist (client-side merge of VIP, Mellow, and Exiled sorted A-Z). Full localStorage persistence across sessions with sequential position restoration fix.
 
Infrastructure: Nginx, Let's Encrypt TLS (DNS-01 challenge via Cloudflare plugin), Cloudflare Tunnel for external access (replaces dynamic DNS + port forwarding), CORS resolved via local Pi proxy serving roster files refreshed weekly by cron.
 
![Aersia VIP Player](assets/screenshots/aersia-player.png)
 
`Nginx` `Let's Encrypt` `Cloudflare` `Cloudflare Tunnel` `Bash` `Linux` `Cron`
 
---
 
### [Aersia VIPVGM Player — Android](https://github.com/AC-DAC/aersia-vip-player-android)
Native Android companion app to the self-hosted web player, built as a fork of [VidyaMusic by MateusRodCosta](https://github.com/MateusRodCosta/VidyaMusic). The web player originally shipped a PWA for mobile use, but background audio proved unreliable on Android due to OS power management — a native app was the correct solution.
 
Extended from upstream to achieve full playlist parity with the web player: XML/XSPF roster support for the WAP playlist, Source playlist with source-file filtering, and Omni (concurrent fetch of the other five playlists, merged and sorted A-Z). Per-playlist position memory with atomic snapshot persistence, shuffle state persistence, and Bluetooth auto-launch notification support.
 
CI/CD pipeline: build and unit tests on every pull request; GitHub Actions `assembleDebug` on version tag push, APK attached to GitHub Release. Actions pinned to immutable commit SHAs. Licensed AGPLv3.
 
<table>
  <tr>
    <td><img src="assets/screenshots/aersia-android-1.jpeg" width="220"/></td>
    <td><img src="assets/screenshots/aersia-android-2.jpeg" width="220"/></td>
    <td><img src="assets/screenshots/aersia-android-3.jpeg" width="220"/></td>
    <td><img src="assets/screenshots/aersia-android-4.jpeg" width="220"/></td>
  </tr>
</table>
`Kotlin` `Jetpack Compose` `Media3` `GitHub Actions` `Gradle` `Android`
 
---
 
## Certifications

**AWS Certified Cloud Practitioner** (CLF-C02) — July 2026

---

## Technologies
 
**Infrastructure & DevOps**
Linux · Nginx · Docker · Docker Compose · GitHub Actions · Bash · Cron · Anacron · UFW · fail2ban · SSH · mdadm · ext4 · rsync · systemd · DNS · DNSSEC · Cloudflare · Cloudflare Tunnel · Cloudflare Access · Cloudflare Workers AI · Let's Encrypt · Certbot · OpenSSL · EAS CLI · Prometheus · Grafana · Loki · Alloy · Node Exporter · Ansible · Renovate
 
**Cloud**
AWS · IAM · VPC · EC2 · S3 · RDS · Lambda · API Gateway · AWS CLI · Secrets Manager · Terraform
 
**Development**
React Native · Expo · React · Kotlin · JavaScript · Node.js · Ink · Python · SQLite · PHP · HTML · CSS
 
**AI & Speech**
Whisper · whisper.cpp · Qwen3-TTS · MLX · Gemma 4 · Ollama · Silero VAD · MMS · SpeechBrain ECAPA · UTMOS · PyTorch (MPS) · Cloudflare Workers AI
 
**Tools**
Git · Jest · pytest · ESLint · Lefthook · Renovate · Dependabot · EAS Build · PHPCS · Composer · gitleaks · ffmpeg · VS Code
 
---
 
## Background
Over 10 years as a Digital Producer — at Elites Wave from 2016, then Ironbark Marketing since 2019 — spanning UI/UX design, front-end development, WordPress plugin development, and multimedia production. That background shapes how I approach infrastructure: documentation, system design, and the gap between what developers build and what operations teams maintain.
 
---
 
## Connect
[![LinkedIn](https://img.shields.io/badge/LinkedIn-alexchuc-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/alexchuc/)
