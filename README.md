## About Me

I'm a first-year Computer Science student at the University of Guelph with ~5 years of programming experience, mostly in Rust, C, and C++ on systems and low-level development. My favourite languages to work in are Rust and C.

On the side, I founded and run a Roblox game that reached **13 million visits** and peaked at **~5,000 concurrent players**.

**Languages**: `Rust`, `C`, `C++`, `Luau`, `Python`, `Go`, `JavaScript/TypeScript`, `HTML`, `CSS`, and `MATLAB`.

## Projects

A grouped tour of my favourite work. Each project links to its repository.

### Vehicle & Hardware Systems

- **[OBDium](https://github.com/provrb/obdium)** &nbsp;`Rust` `Tauri` `SQLite` — Cross-platform vehicle diagnostics app that reads and decodes live OBD-II data from ELM327 adapters fully offline, with a custom VIN decoder and a built-in MCP server. 525+ stars.
- **[Protium](https://github.com/provrb/protium)** &nbsp;`Rust` — A multi-node CAN bus simulator with a complete ISO 11898-1 implementation, used as a hardware-free test harness for OBDium.
- **[Solis](https://github.com/provrb/solis)** &nbsp;`Rust` `TypeScript` `Tauri` — An F1 telemetry parser that decodes live UDP data into a typed model, with a voice-driven AI race engineer. (WIP)

### Systems & Low-Level

- **[Custom VM](https://github.com/provrb/vm)** &nbsp;`C` — A stack-based bytecode virtual machine and lexer for a custom x86-64-inspired assembly language, with registers, flags, jumps, syscalls, and an Arduino pin-I/O port.
- **[os](https://github.com/provrb/os)** &nbsp;`Rust` — A small x86-64 kernel: VGA output, interrupts, a GDT, paging, a heap allocator, and the first steps into user mode.

### Security Research

- **[REACT](https://github.com/provrb/react)** &nbsp;`C++` `x86-64 Asm` — A Windows red-team research framework exploring EDR evasion through direct syscalls, privilege escalation to TrustedInstaller, and an encrypted C2 channel. Comes with a [full write-up](https://provrb.github.io/Logicgate-Rootkit/).
- **[web-hacker](https://github.com/provrb/web-hacker)** &nbsp;`C++` — A study of how Chrome and Firefox encrypt saved credentials, reverse-engineering DPAPI, AES-256-GCM, and Mozilla's NSS.
- **[libprocman](https://github.com/provrb/libprocman)** &nbsp;`C++` — A Windows library for process management, access-token manipulation, and low-level NT API access.

### Tools & Applications

- **[FRCScout](https://github.com/provrb/FRCScout)** &nbsp;`C++` `wxWidgets` `SQLite` — A desktop scouting app for my FIRST Robotics team that records match data and predicts outcomes with a random-forest model.
- **[SQLight](https://github.com/provrb/SQLight)** &nbsp;`C++` — A graphical SQLite editor, like a JetBrains IDE but for SQLite.
- **[webc](https://github.com/provrb/webc)** &nbsp;`C++23` — A web crawler built with Boost.Beast and SQLite, with batched database writes for throughput.
