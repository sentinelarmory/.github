<p align="center">
  <img src="assets/org_banner.png" alt="Sentinel Armory: small, sharp tools that keep a home rig in line" width="100%">
</p>

**Sentinel Armory** collects the tools that grow out of keeping one home rig in line: fixes that vendors
haven't shipped yet, bridges between apps that don't talk to each other, and the small utilities around them.
Everything here is written down, tested on real hardware before it gets a release, and honest about what
still doesn't work.

| | Project | What it does | Licence |
|---|---|---|---|
| 🛟 | [Sentinel Support](https://github.com/sentinelarmory/sentinel-support) | Remote help for people who asked for it. Your own server, no subscription, nothing happens until the customer clicks Accept. | AGPL-3.0 |
| 🛰️ | [Sentinel Support server](https://github.com/sentinelarmory/sentinel-support-server) | The server for it: everything through one HTTPS tunnel, zero open ports at home. | AGPL-3.0 |
| 👁️ | [Sentinel BigEye](https://github.com/sentinelarmory/bigeye-public) | Cheap Wi-Fi cameras without the cloud: local AI, recording, and a live count of every call home. | PolyForm NC |
| 💡 | [Sentinel Warden](https://github.com/sentinelarmory/sentinel-warden) | Every light on your desk under Corsair iCUE: ASUS Aura and Logitech mice included. | MIT |
| 🎆 | [Sentinel Greenhorn](https://github.com/sentinelarmory/greenhorn) | The WSL installer for dummies. One `.bat` file, with fireworks and a chiptune. | see repo |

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

---

### 🛡️ In the workshop: Sentinel Gatekeeper

The document guardian. Every document on your Windows file shares, found by **what it says**, not what it is
called. Each person sees only what their own Windows account may open, and nothing ever leaves the server.

Gatekeeper is a commercial product, not open source, and is getting ready for its first pilot.
More will be shared here when it is ready.

---

### 🔏 sentinelai.no proves itself

Every release of [sentinelai.no](https://sentinelai.no) is signed with the key below, and each release names
the one before it, so the history cannot be rewritten quietly. Your browser checks the signature by itself.
This fingerprint is published in three independent places: here, in DNS (`_sentinel-sign.sentinelai.no`)
and on the site. If all three match, the page you see is the page we published.

```
Ed25519  8980 8492 86F3 1ABD 3EC7 3EDE 81D7 6CD5
```

<sub>More tools land here as they are finished.</sub>
