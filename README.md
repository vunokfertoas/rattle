<p align="center">
  <a href="https://vunokfertoas.github.io/rattle/"><img src="docs/assets/banner.svg" alt="rattle" width="100%"></a>
</p>

<p align="center"><a href="https://vunokfertoas.github.io/rattle/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# rattle · Rust 风格、依赖类型的系统语言

**A Rust-like, dependently-typed language** — 端到端验证（一直到可执行字节）、快编译、快二进制；自举的 O3 后端。

[![License: Apache 2.0](https://img.shields.io/badge/license-Apache_2.0-blue.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-rattle-7c3aed?style=flat-square)](https://github.com/vunokfertoas/rattle)

</div>

---

## 它是什么

Rattle 是一门 **Rust 风格、带依赖类型的语言**，目标是：

- **正确性**：端到端验证通用程序，一直到可执行字节；默认内存安全，可扩展到大型系统的功能正确性证明
- **快编译**：比 Rust 快 10 倍的 debug 构建，增量构建 <100ms
- **快二进制**：自举、完全验证的 O3 后端，性能对标 LLVM O3

> 研究预览版（Research preview）。

## 快速开始

```bash
git clone https://github.com/vunokfertoas/rattle
cd rattle
ls rattle/ skills/
./rattle/bootstrap.sh
```

## 目录

| 路径 | 作用 |
|---|---|
| `rattle/` | 编译器 / 库 / 证明（compiler、library、logic、reference、tests） |
| `skills/` | Agent skills |
| `docs/` | 文档 |

## 常见问题

**rattle 是什么？** — Rust 风格、依赖类型、带端到端验证的系统编程语言。

**能直接用吗？** — 研究预览版，未做安全审计。

## 许可

Apache-2.0，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
