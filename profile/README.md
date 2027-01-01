<p align="center">
  <img src="images/logo.png" alt="Bnlang" width="120" />
</p>

<h1 align="center">Bnlang: Bangla Programming Language</h1>

<p align="center">
  Write code in Bangla or English and build fast, memory-safe programs for Windows, Linux,
  macOS, WebAssembly and microcontrollers.
</p>

<p align="center">
  <a href="https://bnlang.dev">bnlang.dev</a> ·
  <a href="https://bnlang.dev/learn/">Learn</a> ·
  <a href="https://bnlang.dev/docs/">Docs</a> ·
  <a href="https://github.com/bnlang/bnl/releases">Download</a>
</p>

---

```
ফাংশন main() {
    ধরি নাম = "বাংলা"
    লাইনলিখুন("হ্যালো, {নাম}!")
}
```

```
function main() {
    let name = "Bnlang"
    println("Hello, {name}!")
}
```

## What is Bnlang?

- **Bangla or English**: every keyword and library name in both languages, in the same file
  if you like. `bnl translate` turns a file into the other.
- **Compiled and fast**: native programs, with no virtual machine and no garbage collector.
- **Memory-safe**: ownership and borrowing free memory when its owner goes away, checked by
  the compiler.
- **One tool**: `bnl` builds, runs, tests, formats and manages packages.
- **Everywhere**: Windows, Linux and macOS, WebAssembly, and microcontrollers such as the
  Raspberry Pi Pico, STM32, ESP32-C3 and Arduino Uno.
- **For learning**: students can learn programming in their own language first.

## Get started

Windows (PowerShell):

```
irm https://bnlang.dev/install.ps1 | iex
```

Linux and macOS:

```
curl -fsSL https://bnlang.dev/install.sh | sh
```

Then:

```
bnl new hello
cd hello
bnl run
```

## Repositories

| | |
|---|---|
| [bnl](https://github.com/bnlang/bnl) | the compiler, the standard library and the docs |
| [bnl-backend](https://github.com/bnlang/bnl-backend) | the LLVM and LLD builds that bnl uses |
| [bnlang-website](https://github.com/bnlang/bnlang-website) | [bnlang.dev](https://bnlang.dev): Learn, Docs, downloads and packages |

Editor support: the [Bnlang extension for VS Code](https://marketplace.visualstudio.com/items?itemName=bnlang.bnl-vscode).

## Community

- Report a bug or ask for a feature: [issues](https://github.com/bnlang/bnl/issues)
- Contributions are welcome: code, library modules, docs and Bangla names. See
  [CONTRIBUTING.md](https://github.com/bnlang/bnl/blob/main/CONTRIBUTING.md).

---

<p align="center">
  Made in Bangladesh, open to the world
  <br />
  <sub>Created by <a href="https://github.com/zobayerhossainmamun">Mamun</a> and the Bnlang authors</sub>
</p>
