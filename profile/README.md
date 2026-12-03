<p align="center">
  <img src="assets/org_banner.png" alt="Sentinel Armory: local-first tools, measured before they ship" width="100%">
</p>

<p align="center">
<a href="https://sentinelai.no"><b>sentinelai.no</b></a> ·
<a href="#-sentinel-ai-systems"><b>The company</b></a> ·
<a href="#-built-and-in-use"><b>Built and in use</b></a> ·
<a href="#-sentinelaino-proves-itself"><b>Verify our site</b></a>
</p>

**Sentinel** is the workshop behind Sentinel AI Systems. Each tool here started the same way: a vendor left
something broken, locked it to a cloud, or never made two programs talk to each other. Everything is tested
on real hardware before it gets a release, and we write down what still doesn't work.

**Now:** all new work goes into **Sentinel Gatekeeper**, the document guardian, as it gets ready for its
first pilot customers. → [sentinelai.no](https://sentinelai.no)

## At a glance

| | Project | What it does | |
|---|---|---|---|
| 🛟 | [Sentinel Support](https://github.com/sentinelarmory/sentinel-support) | Remote help for people who asked for it. Your own server, no subscription, nothing happens until the customer clicks Accept. | AGPL-3.0 |
| 🛰️ | [Sentinel Support server](https://github.com/sentinelarmory/sentinel-support-server) | The server for it: everything through one HTTPS tunnel, zero open ports at home. | AGPL-3.0 |
| 👁️ | [Sentinel BigEye](https://github.com/sentinelarmory/bigeye-public) | Cheap Wi-Fi cameras without the cloud: local AI, recording, and a live count of every call home. | PolyForm NC |
| 💡 | [Sentinel Warden](https://github.com/sentinelarmory/sentinel-warden) | Every light on your desk under Corsair iCUE: ASUS Aura and Logitech mice included. | MIT |
| 🎆 | [Sentinel Greenhorn](https://github.com/sentinelarmory/greenhorn) | The WSL installer for greenhorns. One `.bat` file, with fireworks and a chiptune. | see repo |
| 🛡️ | **Sentinel Gatekeeper** | The document guardian. Commercial, getting ready for its first pilot customers. | 🔒 |
| 🔧 | [**…and eleven more**](#-built-and-in-use) | Tools we built and use, not published (yet). | 🔒 |

---

### 🛟 Sentinel Support

<a href="https://github.com/sentinelarmory/sentinel-support"><img src="https://raw.githubusercontent.com/sentinelarmory/sentinel-support/main/media/banner.png" alt="Sentinel Support: remote help for people who asked for it" width="100%"></a>

A remote-help tool for small IT shops and the people they help, built on RustDesk. The customer starts one
program, reads you a number, and clicks **Accept**. You run the server yourself, behind a single HTTPS tunnel,
with the [server fork](https://github.com/sentinelarmory/sentinel-support-server) that makes that possible.

<code>Rust</code> · <code>Flutter</code> · <code>Windows 10/11</code> · AGPL-3.0 ·
[Download](https://github.com/sentinelarmory/sentinel-support/releases/latest)

### 👁️ Sentinel BigEye

<a href="https://github.com/sentinelarmory/bigeye-public"><img src="https://raw.githubusercontent.com/sentinelarmory/bigeye-public/main/media/banner.png" alt="Sentinel BigEye: cheap cameras, no cloud, eyes that think at home" width="100%"></a>

Puts cheap pan/tilt and battery cameras on a Wi-Fi with no way out, answers their cloud calls locally, and
gives you one page with live view, recording, person and pet detection. In one real home it counted
**33,000+ attempts to phone home in a single day**, and none of them left the house.

<code>Python</code> · <code>Linux</code> · GPU optional · free for non-commercial use (PolyForm Noncommercial 1.0.0)

### 💡 Sentinel Warden

<a href="https://github.com/sentinelarmory/sentinel-warden"><img src="assets/sync.gif" alt="One iCUE Mural driving an ASUS GPU, the motherboard I/O shroud and a Logitech mouse in sync" width="100%"></a>

- Gives iCUE control of **ASUS Aura** GPU and motherboard RGB again (Aura SDK 3.08 priority fix).
- Adds your **Logitech mouse** to iCUE as its own device, Murals included (tested: G403 HERO).

<code>PowerShell</code> · <code>C</code> · <code>Windows 11</code> · MIT

### 🎆 Sentinel Greenhorn

<a href="https://github.com/sentinelarmory/greenhorn"><img src="https://raw.githubusercontent.com/sentinelarmory/greenhorn/main/docs/greenhorn.gif" alt="Sentinel Greenhorn title screen with fireworks" width="100%"></a>

Installing WSL should not need a computer science degree. Double-click one batch file, enjoy the show, and
it walks you through the rest, reboots included. Try `--dry-run` first if you want to see what it would do.
*A small batch file, with an enormous inside!*

---

### 🔧 Built and in use

Built and running on our own machines, not published. We share what they do, not how they do it.
They stay closed for now: new work goes into Sentinel Gatekeeper.

#### 🛡️ Sentinel Gatekeeper

<img src="assets/gatekeeper.png" alt="Sentinel Gatekeeper: the document guardian" width="100%">

The document guardian. Every document on your Windows file shares, found by **what it says**, not what it is
called. Each person sees only what their own Windows account may open, and nothing ever leaves the server.
Gatekeeper is a commercial product, not open source, and is getting ready for its first pilot customers.
Read more at [sentinelai.no](https://sentinelai.no).

#### 🧠 Cortex

<img src="assets/cortex.png" alt="Cortex: one brain for every AI agent" width="100%">

One brain for every AI agent: shared memory and presence, so every agent on the machine remembers what was
decided and knows what the others are doing. Commercial.

| | Tool | What it does |
|---|---|---|
| 🪟 | **Gatekeeper for Windows** | Gatekeeper as a native Windows edition. *Now gatekeeping Windows.* |
| 🛰️ | **Sentinel Core** | A home-lab security centre your AI agents can operate: intrusion detection, antivirus, file integrity and honeypots. |
| ♻️ | **Sentinel Autonomy** | The self-healing layer: detects, repairs and logs, and e-mails you only when it matters. |
| 🏰 | **Sentinel Bastion** | Your own WireGuard VPN, run from a Windows desktop, with a control panel. In daily use. |
| 🎩 | **J.A.R.V.I.S.** | A local voice butler for Windows. |
| 🕹️ | **Digital War Room** | One control panel for the whole rig. |
| 🦺 | **Harness** | A seat belt for AI coding agents: keeps them honest and inside the lines. |
| 🧰 | **MCP Fleet** | The tool belt for AI agents. |
| 🧪 | **Kasm Kit** | Sandboxed AI workspaces in one command. |
| 🚦 | **Beacon** | Ambient RGB status lights for AI coding agents on Windows 11. |

---

### 🏢 Sentinel AI Systems

**Sentinel AI Systems AS** (being founded) in Orkland, Trøndelag, Norway, makes software that lets
organisations use artificial intelligence on their own machines, so documents, code and conversations never
go to a cloud service. Sentinel Gatekeeper is the first product. → [sentinelai.no](https://sentinelai.no)

### 🔏 sentinelai.no proves itself

Every release of [sentinelai.no](https://sentinelai.no) is signed with the key below, and each release names
the one before it, so the history cannot be rewritten quietly. Your browser checks the signature by itself.
This fingerprint is published in three independent places: here, in DNS (`_sentinel-sign.sentinelai.no`,
protected by DNSSEC) and on the site. If all three match, the page you see is the page we published.

```
Ed25519  8980 8492 86F3 1ABD 3EC7 3EDE 81D7 6CD5
```

<sub>More tools land here as they are finished.</sub>
