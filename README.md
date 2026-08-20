<div align="center">

# 👋 Hi, I'm Juan · `ju5nxv`

### 🛡️ Vulnerability Research · 🔬 Reverse Engineering · 💥 Binary Exploitation

</div>

<div align="center">

| 📍 Location | 🎯 Specialty | 🔍 Focus |
|:---:|:---:|:---:|
| **Colombia** | **Offensive Security** | **Reversing & Exploit Development** |

</div>

---

## 🐉 About me

Self-taught security researcher. I break binaries, **devirtualize obfuscated VMs**,
and chain vulnerabilities from the initial bug all the way to RCE.

Beyond CTF, I hunt memory-corruption bugs in **real image decoders** and report
them through **Trend Micro's Zero Day Initiative** under coordinated disclosure —
**five cases currently in triage**, all embargoed until the vendors ship a fix.

Everything I solve, I **document** — with the defensive mitigation next to the
attack, so I can explain it on a whiteboard rather than just replay it.

> *"Things are not as they appear."*

---

## 📄 Original research

**[WordPress escapes your values — not your array keys](https://github.com/juanitonopro65-pixel/HackTheBox-Writeups/blob/main/research-wordpress-array-keys.md)**

`wp_magic_quotes()` slash-escapes every superglobal on every request, which is
why most "obvious" WordPress SQL injection is not actually exploitable. But
`add_magic_quotes()` maps over **values only** — array keys arrive exactly as the
attacker typed them.

Measured on a live install, same character as key and value:

```
KEY   : a'b     hex 61 27 62        <- bare quote, nothing added
VALUE : c\'d    hex 63 5c 27 64     <- backslash inserted
```

So `foreach ($_POST['f'] as $id => $v)` with `$id` in a query is injectable
**even inside quotes** — the one case every scanner treats as safe. The writeup
includes the detector and the four false-positive classes that cost me
candidates before I encoded them.

---

## 🔍 Vulnerability Research

| Area | Work |
|---|---|
| 🖼️ **Image decoders** | 5 memory-corruption cases in triage at ZDI (IrfanView, GIMP) |
| 🧪 **Method** | static triage with Capstone → Page Heap + `cdb` confirmation → minimal PoC with a byte-level diff |
| 📏 **Rigor** | overflow boundaries confirmed by binary search, not estimated |
| 🧰 **Tooling** | PE64 disassembly scoring, WordPress taint scanners validated against 32 ground-truth cases, custom Semgrep rules |

**Core skills** — GDB scripting (Python API) · Capstone / Unicorn / angr ·
VM devirtualization & Mixed Boolean Arithmetic · glibc 2.35 heap · differential
fault analysis · SSRF & insecure deserialization · AWS offensive · analysis
harnesses with ground-truth validation

---

## ⚫ HackTheBox — `ju5nxv`

| Domain | Level solved |
|---|---|
| 💥 **Binary Exploitation** | ⚫ Insane — glibc 2.35 heap, no-leak, FSOP House of Apple 2 |
| 🔬 **Reverse Engineering** | ⚫ Insane — VM devirtualization + Mixed Boolean Arithmetic |
| 🔐 **Cryptography** | ⚫ Insane — Differential Fault Analysis on AES-128 |
| 🌐 **Web** | ⚫ Insane — 7-step chain to RCE as root |
| ☁️ **Cloud / AWS** | 🔴 Hard — SSRF → IMDS credentials → RCE |

📂 **[Full writeups → HackTheBox-Writeups](https://github.com/juanitonopro65-pixel/HackTheBox-Writeups)** · *each one with defensive mitigations and interview-style Q&A*

---

## 📊 Stats

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=juanitonopro65-pixel&show_icons=true&theme=radical&hide_border=true)

![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=juanitonopro65-pixel&layout=compact&theme=radical&hide_border=true)

</div>

---

<div align="center">

*"The best exploit is the one you understand — not the one you copied."*

🔒 Authorized environments only · Educational purposes 🔒

</div>
