### Francesco "0day" Cavallaro (`HexReaper`)

Independent security researcher, reverse engineer, and bare-metal systems tinkerer based in Italy. Focused on low-level OS internals, memory corruption, and self-hosted infrastructure without third-party dependencies.

    user@hexreaper:~$ cat /etc/focus
    [RESEARCH]   FreeBSD / Orbis OS kernel & subsystem driver auditing, UAF/heap exploitation
    [TOOLING]    Ghidra (headless scripting), LLVM/Clang freestanding ELF payloads, GDB
    [LANGUAGES]  C, C++, PowerShell, Python, Bash, x86-64 / ARM assembly
    [SYSTEMS]    Linux hardening, Zero Trust tunnels, OS/firmware debloating
    [HARDWARE]   ESP32, RP2040, RF/RFID (PN532, NRF24L01, 433MHz), bare-metal home lab

---

#### Research & Engineering

* **Vulnerability Research & Reverse Engineering**
  * Static and dynamic analysis of proprietary binaries, firmware images, and kernel modules (`x86-64` and `ARM`).
  * Memory corruption hunting (Use-After-Free, heap/stack overflows, race conditions) and freestanding ELF payload compilation via `LLVM/Clang`.
  * Automated binary triage using headless `Ghidra` scripts and coordinated vulnerability disclosure through HackerOne.

* **Systems, Networking & Automation**
  * Bare-metal Linux server administration and closed-port network topologies routed exclusively through Cloudflare Zero Trust tunnels.
  * Rootless OS hardening and telemetry removal utilities (`PowerShell`, `Python`, `Bash`) designed for deterministic rollback.
  * Static edge deployments and self-hosted tooling with zero proprietary cloud lock-in.

* **Embedded Hardware & Audio Engineering**
  * Microcontroller prototyping and short-range RF/RFID experimentation (`ESP32`, `RP2040`, `PN532`, `NRF24L01`).
  * Independent metal production, multitrack mixing/mastering, and custom guitar hardware setups (`Reaper` / `CraveBlood`).

---

#### Coordinated Disclosure & PGP

For security inquiries or vulnerability disclosure discussions, reach out via HackerOne or through the contact endpoints listed on my personal domain. All findings follow strict responsible disclosure timelines.

----

#### Links & Profiles

* **HackerOne:** https://hackerone.com/thecbreaper
* **Music / Audio:** https://craveblood.it
* **Instagram:** https://instagram.com/0zer0day_
