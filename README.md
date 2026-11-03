<div align="center">

# 👋 Hi, I'm Juan · `ju4nxv` / `ju5nxv`

### 🛡️ Vulnerability Research · 🔬 Reverse Engineering · 💥 Local Privilege Escalation

</div>

<div align="center">

| 📍 Location | 🎯 Specialty | 🔍 Current focus |
|:---:|:---:|:---:|
| **Colombia** | **Offensive Security** | **GPU compute stack · ICS/SCADA · embedded firmware** |

</div>

---

## 🐉 About me

Self-taught security researcher. I take shipped software apart and report what I find
through **coordinated disclosure** — Trend Micro's **Zero Day Initiative** and
**Intigriti** (`ju4nxv`).

What I actually do most days: pick a product, inventory every binary in it, and measure
what each one trusts — the current directory, the environment, a search path with an empty
element, a file someone else can write. Then prove it with a PoC small enough to read in
one screen.

**The part I care about is the measurement, not the finding.** Most of my notes are
*negatives*: a probe that printed nothing because the trace directory did not exist, an
`awk` regex that silently matched zero lines, a setuid lab that measured nothing because
`/tmp` is mounted `nosuid`. Every one of those looked like a clean "not vulnerable" result.
So now nothing gets believed without a **positive control** — the instrument has to fire on
a case where the answer is known before its silence means anything.

> *"An instrument that prints nothing is broken until proven otherwise."*

---

## 📊 Where things stand (November 2026)

| Programme | State |
|---|---|
| 🏆 **ZDI** | **9 cases open** under coordinated disclosure, embargoed until the vendors ship fixes · 2 closed without purchase |
| 🎯 **Intigriti** | **5 reports filed** on a vendor's GPU software stack · 1 in triage · 3 closed as duplicates · 1 informative |

I publish the scoreboard including the losses, because the duplicates taught me more than
the open cases did:

- **ZDI buys by bug class, not by effort.** Two reports from the same engagement were
  closed the same week a third was kept — the difference was memory corruption and
  code execution versus a crash and a registry permission.
- **Three duplicates, two of them the same class.** When a vendor is sweeping a class
  internally, speed does not save you — *diversifying the class* does.
- **The slowest step is not finding, it is being allowed to send.** Submission slots come
  from your validity ratio, so a doubtful report costs more than it can win.
- **Search the vendor's own repository before anything else.** I almost burned a slot on a
  kernel out-of-bounds read I had fully reproduced — until I found a public pull request
  describing it, in the vendor's repo, two months before I "found" it. CVE databases and
  bulletins would never have told me.

---

## 📄 Original research

**[WordPress escapes your values — not your array keys](https://github.com/juanitonopro65-pixel/HackTheBox-Writeups/blob/main/research-wordpress-array-keys.md)**

`wp_magic_quotes()` slash-escapes every superglobal on every request, which is why most
"obvious" WordPress SQL injection is not actually exploitable. But `add_magic_quotes()`
maps over **values only** — array keys arrive exactly as the attacker typed them.

Measured on a live install, same character as key and value:

```
KEY   : a'b     hex 61 27 62        <- bare quote, nothing added
VALUE : c\'d    hex 63 5c 27 64     <- backslash inserted
```

So `foreach ($_POST['f'] as $id => $v)` with `$id` in a query is injectable **even inside
quotes** — the one case every scanner treats as safe. The writeup includes the detector and
the four false-positive classes that cost me candidates before I encoded them.

---

## 🔧 How I hunt

| Axis | What I look for |
|---|---|
| 📂 **Current directory** | privileged tools that load config, scripts or libraries from wherever you launched them — two files in a shared folder and you are inside the process |
| 🌍 **Environment in privileged processes** | the platform tells a process when it is privileged and must stop trusting its environment; code that never asks hands that protection back |
| 🧵 **Search paths** | a trailing `:` in `LD_LIBRARY_PATH` or `PATH` is an **empty element**, and an empty element is the current directory |
| 🧩 **Where the defect lives** | the same bug is worth more in code the vendor *distributes to be compiled in* than in a library they can patch — the remedy is recompiling every application, not shipping an update |
| 🧪 **Parsers** | memory corruption in image and media decoders, reduced to minimal inputs by byte-level bisection |

**Tooling** — static triage of dynamic symbol tables · `strace`-based first-open sweeps ·
setuid and file-capability labs with mandatory controls · GDB scripting (Python API) ·
Capstone / Unicorn / angr · Page Heap + `cdb` confirmation on Windows · AFL++ with ASAN and
memory limits (the timeout does not protect you: a parser believed a length field and asked
for 18 GB)

---

## 📦 Public work

| Repo | What it is |
|---|---|
| 🎓 **[arsenal-comunidad](https://github.com/juanitonopro65-pixel/arsenal-comunidad)** | offensive-security material written for people starting from zero, for a security community I teach in |
| 📝 **[HackTheBox-Writeups](https://github.com/juanitonopro65-pixel/HackTheBox-Writeups)** | Hard/Insane writeups, each with the defensive mitigation next to the attack and interview-style Q&A |
| 🔬 **[parsercheck](https://github.com/juanitonopro65-pixel/parsercheck)** | a harness for auditing image and media decoders, built around ground-truth validation |

---

## ⚫ HackTheBox — `ju5nxv`

| Domain | Level solved |
|---|---|
| 💥 **Binary Exploitation** | ⚫ Insane — glibc 2.35 heap, no leak, FSOP House of Apple 2 |
| 🔬 **Reverse Engineering** | ⚫ Insane — VM devirtualization + Mixed Boolean Arithmetic |
| 🔐 **Cryptography** | ⚫ Insane — Differential Fault Analysis on AES-128 |
| 🌐 **Web** | ⚫ Insane — 7-step chain to RCE as root |
| ☁️ **Cloud / AWS** | 🔴 Hard — SSRF → IMDS credentials → RCE |

📂 **[Full writeups → HackTheBox-Writeups](https://github.com/juanitonopro65-pixel/HackTheBox-Writeups)**

---

## 📊 Stats

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=juanitonopro65-pixel&show_icons=true&theme=radical&hide_border=true)

![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=juanitonopro65-pixel&layout=compact&theme=radical&hide_border=true)

</div>

---

<div align="center">

*"The best exploit is the one you understand — not the one you copied."*

🔒 Authorized environments only · Coordinated disclosure · Educational purposes 🔒

</div>
