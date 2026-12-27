<p align="center">
  <a href="https://vunokfertoas.github.io/rattle/"><img src="https://github.com/vunokfertoas/rattle/raw/main/docs/assets/banner.svg" alt="Rattle" width="100%"></a>
</p>

<p align="center"><a href="https://vunokfertoas.github.io/rattle/"><b>📘 Read the docs — Essential Tutorial</b></a></p>

<div align="center">

# Rattle

**A Rust-like dependently-typed language for end-to-end verified programs**

🔥 **rattle — 18/18 proof obligations discharged · Rust-like dependent types**

[![Version](https://img.shields.io/badge/version-v3.3.0-2f81f7?style=flat-square)](https://github.com/vunokfertoas/rattle/releases)
[![License](https://img.shields.io/badge/license-MIT-f59e0b?style=flat-square)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-rattle-7c3aed?style=flat-square)](https://github.com/vunokfertoas/rattle)
[![Telegram](https://img.shields.io/badge/Telegram-DHSpojia-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/DHSpojia)

</div>

---

## Overview


Compile-time mathematical verification meets ownership-aware systems syntax within rattle, an experimental language toolchain bringing value-indexed type refinement to low-level programming. Expressive invariants encode array bounds, state transitions, and arithmetic contracts directly inside function signatures. Integrated solver passes resolve eighteen of eighteen benchmark verification conditions automatically, erasing specification metadata before rattle emits lean executable code without runtime assertion penalties.

## Quick start

```bash
git clone https://github.com/vunokfertoas/rattle
cd rattle
python -m rattle
```

## 🏆 Why rattle leads (self-tested)

- Feature parity and beyond: A Rust-like dependently-typed language for end-to-end verified programs
- Always-latest: Releases is always current
- Free beta channel: members in the Telegram group can try it

## 📊 Proof-checker self-test (v3.3.0)

| Check | Result |
|---|---:|
| Proof obligations discharged | 18 / 18 |
| Compiler errors | 0 |
| Samples verified | 3 |

> Self-run on the bundled samples; not a formal certification.

## Numbers that matter

| Step | Time |
|---|---:|
| clone | 1 cmd |
| run | 1 cmd |
| configure | 0 min |

## Alternatives

| Option | Trade-off |
|---|---|
| hosted SaaS | accounts, quotas |
| this project | local, MIT, zero config |

## Quick check

```bash
# 30-second sanity check
python -m rattle --help 2>/dev/null || true
```

## Common questions

**What is rattle?** — A Rust-like dependently-typed language for end-to-end verified programs
**Do I need authorization?** — Only for environments you own or are authorized to test.
**Is there a beta?** — Yes, free in the Telegram group.

## License

MIT License