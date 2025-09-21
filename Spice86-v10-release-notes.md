# 🚀 Spice86 v10.0.0 Release Notes

## 🎉 Some Highlights

- **CPU emulation is now more correct and robust!**
- **Dune floppy version is now supported.**
- *Dune II does not crash the emulator anymore on mission success*
- **Jill of the Jungle and many more games now work out of the box.**
- **OPL3 FM chip music quality is improved, especially with CPU speed limiting enabled.**
- **Reverse engineering workflows are much smoother and more productive.**
- **XMS has been implemented (real mode only!)**
- **UI Automation support has been vastly improved**
- **Lots and lots of bug fixes**
---

## 🆕 List of improvements (bug fixes are below)

- 🟢 **CFG CPU Filterable Table View UI of CFG Nodes** (#1308) — Maximilien Noal
- 🟢 **SB mixer support for more channel (SB16)** (#1311) — Maximilien Noal
- 🟢 **CPU cycles limiting for real mode games** (#1251) — Maximilien Noal
- 🟢 **Feature: XMS driver (real mode only)** (#1110) — Maximilien Noal
- 🟢 **Feature/improved debugger CfgGraph** (#1293) — Maximilien Noal
- 🟢 **Feature/opl3 filters (Dune and Krondor FM Synth music sound better)** (#1202) — Maximilien Noal
- 🟢 **Feature/DOS IOCTL** (#1188) — Maximilien Noal
- 🟢 **feat: MouseDriver QueryButtonReleasedCounter** (#1189) — Maximilien Noal
- 🟢 **feat: call interrupt 0x1C on each timer tick** (#1307) — Stefan Hueg
- 🟢 **feat: All address textboxes have input validation** (#1118) — Maximilien Noal
- 🟢 **feat: implement interrupt shadowing** (#1306) — Kevin & Stefan Hueg
- 🟢 **feat: add Avalonia headless mode** — Stefan Hueg
- 🟢 **refactor: DosMemoryManager, DosMemoryControlBlock, ModifyBlock, DosProcessManager** (#1236) — Maximilien Noal
- 🟢 **refactor: UI project structure and namespaces** (#1215) — Maximilien Noal
- 🟢 **refactor: INT21 warns when a program has exited** (#1084) — Maximilien Noal
- 🟢 **improve headless mode** (#1237) — Stefan Hueg

---

## 🐞 Bug Fixes

- 🛠️ **Dune floppy version now supported!**  
  *Merge pull request #1333 from OpenRakis/bugfix/fix_floppy_dune* — Stefan Hueg and Kevin
- 🛠️ **Fix for writing the same character multiple times (#1200)** - Joris van Eijden
- 🛠️ **Dune2 writes debug information to 0xB0000+ which on real hardware would be visible on a secondary monochrome monitor** (#1208) — Joris van Eijden
- 🛠️ **cadaver CfgCpu hanging fixed** (#1309) — Stefan Hueg
- 🛠️ **Maximize conventional memory to 638,720 bytes** (#1314) — Maximilien Noal
- 🛠️ **Crash on SingleOrDefault with Linear comparison fixed** (#1310) — Maximilien Noal
- 🛠️ **Various fixes to make debugging smoother. GDB server improvements** (#1297) — Kevin
- 🛠️ **dos IOCTL typo fixed (0, not 9)** (#1292) — Maximilien Noal
- 🛠️ **Correct image size calculation** (#1287) — Stefan Hueg
- 🛠️ **PIT Counter behavior was blocking Carmen Sandiego fixed** (#1246) — Maximilien Noal
- 🛠️ **Add fuzzy file searching** (#1260) — Stefan Hueg
- 🛠️ **EMS and XMS could not be disabled fixed** (#1254) — Maximilien Noal
- 🛠️ **Allow for opening a host file by DOS more than once** (#1199) — Maximilien Noal
- 🛠️ **Performance measurement was degrading performance fixed** (#1203) — Maximilien Noal
- 🛠️ **Lost Eden SB PCM and SB Music support fixed** (#1099) — Maximilien Noal

---

## 📈 Other Improvements

- 🧩 **Test overrides the same way an override project would do with both CPU and CfgCpu** (#1248) — Kevin
- 🧩 **Optimize node linking by not doing it all the time** (#1231) — Kevin
- 🧩 **Several compatibility fixes** (#1226) — Stefan Hueg
- 🧩 **Code microbenchmark template** (#1111) — Maximilien Noal
- 🧩 **Adds small native DOS test examples for partially missing DOS APIs** (#1134) — LowLevelMahn

---

## 🙏 Thank You Contributors!

Alberto Marnetto, Ales Teska, Artjom Vejsel, Edu Garcia, Ivan Kuzmenko, John Källén, Joris van Eijden, Karl Lenz, Kevin Ferrare, LowLevelMahn, Maximilien Noal, Stefan Hueg