# Spice86 v12 Release Notes

> Comparison range: v11 release commit `83b6341` (2025-10-31, [#1454](https://github.com/OpenRakis/Spice86/pull/1454)) through v12 tag `e1f252e` (2026-03-08).
---

## 1. Broad View

195 commits spanning **752 files changed**, with **45 802 insertions** and **20 569 deletions**.

The heaviest areas of change are the CfgCpu instruction pipeline, the DOS kernel and process/memory services, the entire sound stack (Sound Blaster, OPL, Adlib Gold, PC Speaker), the timer/PIT subsystem, and the debugger UI.

### Contributors

| Contributor |
|---|
| **Kevin Ferrare** |
| **Stefan Hueg** |
| **LowLevelMahn** |
| **Alberto Marnetto** |
| **Bruno Martinez** |
| **Karl Lenz** |
| **Joris van Eijden** |
| **Ievgenii Meshcheriakov** |
| **Maximilien Noal** |
---

## 2. PR-Driven Changes

List of pull requests in this release:

| PR | Summary | Lead contributor(s) |
|---|---|---|
| [#1924](https://github.com/OpenRakis/Spice86/pull/1924) | MCP Server for reverse engineering (stdio + HTTP/SSE transports, CPU/memory/video/audio/input tools, UI integration) | Joris van Eijden (initial implementation), Maximilien Noal (completion) |
| [#2053](https://github.com/OpenRakis/Spice86/pull/2053) | MCP: improve tool descriptions, inline screenshots, custom tool suppliers | Joris van Eijden |
| [#1971](https://github.com/OpenRakis/Spice86/pull/1971) | HTTP server for memory read/write by other processes | Kevin (idea, inspiration from DOSBox Staging), Maximilien Noal (implementation) |
| [#1486](https://github.com/OpenRakis/Spice86/pull/1486) | CfgCpu AST converted to .NET Expression trees | Kevin |
| [#1427](https://github.com/OpenRakis/Spice86/pull/1427) | New PIT, PIC, OPL3, Adlib Gold, DMA, and many Sound Blaster improvements | Stefan Hueg |
| [#1467](https://github.com/OpenRakis/Spice86/pull/1467) | CfgCpu instruction correctness fixes (ENTER, LEA, Jcc, ROR, SALC, ALU alignment with DOSBox) | Stefan Hueg |
| [#1525](https://github.com/OpenRakis/Spice86/pull/1525) | Dock-based debugger window framework | Copilot |
| [#1544](https://github.com/OpenRakis/Spice86/pull/1544) | Interrupt breakpoint IP display fix | copilot-swe-agent |
| [#1567](https://github.com/OpenRakis/Spice86/pull/1567) | Conditional breakpoint expressions compiled from CfgCpu AST | Copilot |
| [#1572](https://github.com/OpenRakis/Spice86/pull/1572) | Emulation loop scheduler redesign with priority-queue event loop | Kevin |
| [#1601](https://github.com/OpenRakis/Spice86/pull/1601) | EMS improvements and bug fixes | Copilot |
| [#1602](https://github.com/OpenRakis/Spice86/pull/1602) | RTC Clock/CMOS device, BIOS Wait handlers, DOS time/date, IVT corruption fix | Copilot |
| [#1603](https://github.com/OpenRakis/Spice86/pull/1603) | DOS CDS and DBCS structures in DOS kernel initialization | Copilot |
| [#1604](https://github.com/OpenRakis/Spice86/pull/1604) | Improved DOS Memory Manager (unlinking, allocation strategies, MCB chain validation) | Copilot |
| [#1614](https://github.com/OpenRakis/Spice86/pull/1614) | Remove old/legacy CPU classes | Kevin |
| [#1635](https://github.com/OpenRakis/Spice86/pull/1635) | Cross-platform audio: single audio thread, full SB PCM/DSP/mixer, OPL3/OPL2/dual OPL2, Adlib Gold surround, rewired PC Speaker, software mixer UI | Maximilien Noal |
| [#1686](https://github.com/OpenRakis/Spice86/pull/1686) | Full DOS process support, TSR support, PSP services | Maximilien Noal |
| [#1774](https://github.com/OpenRakis/Spice86/pull/1774) | Separate CFG node successor determination from instruction execution | Kevin |
| [#1780](https://github.com/OpenRakis/Spice86/pull/1780) | Full CP/M FCB file API for DOS INT 21h | Maximilien Noal |
| [#1810](https://github.com/OpenRakis/Spice86/pull/1810) | Minimal handler for DOS INT 2Ah | Alberto Marnetto |
| [#1850](https://github.com/OpenRakis/Spice86/pull/1850) | CPU Heavy log | Kevin |
| [#1852](https://github.com/OpenRakis/Spice86/pull/1852) | Emulator state serialization refactor; assembly listing export | Kevin |
| [#1855](https://github.com/OpenRakis/Spice86/pull/1855) | DOSBox-format ASM output for easier heavy-log comparison | Kevin |
| [#1857](https://github.com/OpenRakis/Spice86/pull/1857) | VgaBios: handle INT 10h function 0Bh for unexpected BX values | Alberto Marnetto |
| [#1858](https://github.com/OpenRakis/Spice86/pull/1858) | Fix Colonization game | Bruno Martinez |
| [#1869](https://github.com/OpenRakis/Spice86/pull/1869) | Open the same file handles as DOS does | Alberto Marnetto |
| [#1870](https://github.com/OpenRakis/Spice86/pull/1870) | Log registers in heavy log | Kevin |
| [#1908](https://github.com/OpenRakis/Spice86/pull/1908) | Replace NukedOPL3 in-tree port with NuGet package | Stefan Hueg |
| [#1909](https://github.com/OpenRakis/Spice86/pull/1909) | Ignore MSHERC.COM's INT 10h/AH=EFh | LowLevelMahn |
| [#1947](https://github.com/OpenRakis/Spice86/pull/1947) | PCM performance fix | Maximilien Noal |
| [#1948](https://github.com/OpenRakis/Spice86/pull/1948) | Display correct link type in CFG | Kevin |
| [#1778](https://github.com/OpenRakis/Spice86/pull/1778) | Preliminary single-step tests with revocation list support | Kevin |
| [#1961](https://github.com/OpenRakis/Spice86/pull/1961) | Jump arc visualization in disassembly view | Maximilien Noal |
| [#1966](https://github.com/OpenRakis/Spice86/pull/1966) | Fix CALL-to-RET link self-modifying code detection | Kevin |
| [#1994](https://github.com/OpenRakis/Spice86/pull/1994) | VGA renderer depends on emulated time; InstructionsPerSecond restored | Kevin |
| [#2005](https://github.com/OpenRakis/Spice86/pull/2005) | Event-based VGA rendering for deterministic registers and improved performance | Kevin |
| [#2011](https://github.com/OpenRakis/Spice86/pull/2011) | Allocate space for all DosSysVars | Ievgenii Meshcheriakov |
| [#2012](https://github.com/OpenRakis/Spice86/pull/2012) | Theme-aware, syntax-highlighted CFG graph rendering | Maximilien Noal |
| [#2032](https://github.com/OpenRakis/Spice86/pull/2032) | Benchmark mode: stop emulator after N cycles | Kevin |
| [#2040](https://github.com/OpenRakis/Spice86/pull/2040) | VGA horizontal pixel panning (AR13 smooth scrolling) | Copilot |

---

## 3. New Features

- **MCP Server for reverse engineering** ([#1924](https://github.com/OpenRakis/Spice86/pull/1924), Joris van Eijden / Maximilien Noal): Model Context Protocol server with stdio and HTTP/SSE transports. Exposes CPU state, memory, video, audio, input, I/O ports, breakpoints, EMS/XMS, and CFG inspection tools. UI integration with enable/disable per-tool and port display. Custom tool supplier support ([#2053](https://github.com/OpenRakis/Spice86/pull/2053), Joris van Eijden).
- **HTTP server for external memory access** ([#1971](https://github.com/OpenRakis/Spice86/pull/1971), idea from Kevin, inspired by DOSBox Staging, Maximilien Noal): REST API for reading/writing emulator memory from external processes, with A20Gate-aware addressing, validation, and UI.
- **Cross-platform audio overhaul** ([#1635](https://github.com/OpenRakis/Spice86/pull/1635)): single audio thread, complete SB PCM/DSP/hardware-mixer emulation, SB reset delay, OPL port read/write delays, SB variant selection, OPL3/OPL2/dual OPL2, Adlib Gold music and surround effects, rewired PC Speaker, and a full software mixer UI.
- **CPU Heavy log and ASM output** ([#1850](https://github.com/OpenRakis/Spice86/pull/1850), [#1855](https://github.com/OpenRakis/Spice86/pull/1855), [#1870](https://github.com/OpenRakis/Spice86/pull/1870), Kevin / Kevin Ferrare): heavy-log mode records register state per instruction; DOSBox-compatible ASM output format added for easier side-by-side comparison.
- **Emulator state serialization refactor** ([#1852](https://github.com/OpenRakis/Spice86/pull/1852), Kevin Ferrare): save executed instructions as assembly listings; unified state export API.
- **More complete AST subsystem** (Kevin Ferrare): expanded CfgCpu AST and Expression-tree compilation path ([#1486](https://github.com/OpenRakis/Spice86/pull/1486)).
- **Conditional breakpoint expressions** ([#1567](https://github.com/OpenRakis/Spice86/pull/1567), Copilot): breakpoints can now evaluate expressions compiled from CfgCpu AST via `BreakpointConditionCompiler`.
- **Docking debugger framework** ([#1525](https://github.com/OpenRakis/Spice86/pull/1525), Copilot): debugger window uses a proper docking layout via the Dock library.
- **New PIT, PIC, OPL3, Adlib Gold, DMA** ([#1427](https://github.com/OpenRakis/Spice86/pull/1427), Stefan Hueg): rewritten PIT/PIC with interrupt shadowing, improved DMA reliability and transfer, NukedOPL3 performance improvements, Adlib Gold surround, adaptive cycle budget.
- **NukedOPL3 moved to NuGet package** ([#1908](https://github.com/OpenRakis/Spice86/pull/1908), Stefan Hueg): the in-tree port was replaced with a proper NuGet dependency.
- **Additional 386+ instructions and exception handling** ([#1467](https://github.com/OpenRakis/Spice86/pull/1467), Stefan Hueg): ENTER, LEA 32-bit, Jcc displacement-width fix, interrupt shadowing for LSS, CPUID now throws `CpuInvalidOpcodeException`.
- **Full DOS process and TSR support** ([#1686](https://github.com/OpenRakis/Spice86/pull/1686)): DOS EXEC (load-and-execute, load-only, overlay), child PSP creation, TSR (Terminate-and-Stay-Resident), return code propagation, and associated INT 21h handlers.
- **Full CP/M FCB file API** ([#1780](https://github.com/OpenRakis/Spice86/pull/1780)): sequential/random read/write, block read/write, find first/next, delete, rename, get file size.
- **DOS INT 21h AH=01h Character Input with Echo** ([#1781](https://github.com/OpenRakis/Spice86/pull/1781)).
- **DOS INT 2Ah minimal handler** ([#1810](https://github.com/OpenRakis/Spice86/pull/1810), Alberto Marnetto): network installation query stub.
- **DOS kernel structures** ([#1603](https://github.com/OpenRakis/Spice86/pull/1603), [#1604](https://github.com/OpenRakis/Spice86/pull/1604), Copilot): CDS/DBCS tables, MCB chain validation, allocation strategies ported from FreeDOS.
- **RTC Clock/CMOS device and BIOS Wait handlers** ([#1602](https://github.com/OpenRakis/Spice86/pull/1602), Copilot): real-time clock, alarm, periodic interrupt, INT 15h wait function.
- **EMS improvements** ([#1601](https://github.com/OpenRakis/Spice86/pull/1601), Copilot): additional status codes, handle limit, page-frame save area.
- **Get List of Lists** ([#1680](https://github.com/OpenRakis/Spice86/pull/1680)): INT 21h function 52h now returns the internal DOS data pointer.
- **Set Typematic rate and delay** ([#1806](https://github.com/OpenRakis/Spice86/pull/1806)): IBM PC BIOS keyboard repeat configuration via INT 16h.
- **Full PS/2 controller, keyboard, and INT 9h rewrite**: complete scan-code-set-1 handling, PS/2 controller commands, proper BDA flag management.
- **DOS/V (Japanese DOS) INT 15h error** ([#1782](https://github.com/OpenRakis/Spice86/pull/1782)): returns expected error code so DOS/V programs proceed normally.
- **Emulation loop scheduler redesign** ([#1572](https://github.com/OpenRakis/Spice86/pull/1572), Kevin): priority-queue event loop decoupled from PIC; cycle-based clock reintroduced.
- **CLI accepts dec/hex/bin for ProgramEntryPointSegment** ([#1856](https://github.com/OpenRakis/Spice86/pull/1856), LowLevelMahn).
- **Ignore MSHERC.COM's INT 10h/AH=EFh** ([#1909](https://github.com/OpenRakis/Spice86/pull/1909), LowLevelMahn).
- **Open the same file handles as DOS** ([#1869](https://github.com/OpenRakis/Spice86/pull/1869), Alberto Marnetto).
- **VgaBios INT 10h,0Bh handling** ([#1857](https://github.com/OpenRakis/Spice86/pull/1857), Alberto Marnetto).
- **DosSysVars space allocation** ([#2011](https://github.com/OpenRakis/Spice86/pull/2011), Ievgenii Meshcheriakov): allocate space for all DosSysVars fields.
- **GitHub Pages site** ([#2018](https://github.com/OpenRakis/Spice86/pull/2018), Copilot).

---

## 4. Bugfixes

### CPU correctness (Stefan Hueg, [#1467](https://github.com/OpenRakis/Spice86/pull/1467))
- ENTER opcode fix.
- LEA 32-bit address truncating fix.
- Interrupt shadowing for LSS instruction.
- SALC assignment swap fix.
- Jcc parser now uses displacement width based on operand-size instead of address-size.
- 32-bit ROR uses correct modulo.
- ALU operations aligned with DOSBox behavior.
- Corruption in Dune fixed ([#1490](https://github.com/OpenRakis/Spice86/pull/1490), Stefan Hueg).

### CPU / CFG

- CALL-to-RET link self-modifying code detection fix ([#1966](https://github.com/OpenRakis/Spice86/pull/1966), Kevin).
- ModRM parser fix ([#1970](https://github.com/OpenRakis/Spice86/pull/1970), Copilot).
- Display correct link type in CFG ([#1948](https://github.com/OpenRakis/Spice86/pull/1948), Kevin).

### Performance
- Breakpoint handling performance regression fixed ([#1491](https://github.com/OpenRakis/Spice86/pull/1491), Stefan Hueg).
- Breakpoint check performance improved ([#1488](https://github.com/OpenRakis/Spice86/pull/1488), Stefan Hueg).
- Performance measurement made self-containing ([#1492](https://github.com/OpenRakis/Spice86/pull/1492), Stefan Hueg).
- Performance counter restored ([#1620](https://github.com/OpenRakis/Spice86/pull/1620), Kevin).
- Adlib Gold and NukedOPL performance improvements (Stefan Hueg).

### DOS correctness
- GetCurrentDirectory crash fixed ([#1839](https://github.com/OpenRakis/Spice86/pull/1839)).
- ModifyMemoryBlock returns correct segment in AX; CurrentSize points to first segment after allocated block.
- COM files now allocated entire available memory as DOS does.
- CloseFileOrDevice sets AL to file-handle refcount on success ([#1844](https://github.com/OpenRakis/Spice86/pull/1844)).
- PSP commandline encoding fixed ([#1600](https://github.com/OpenRakis/Spice86/pull/1600), LowLevelMahn).
- Grp4Callback fix for DOS EXEC ([#1589](https://github.com/OpenRakis/Spice86/pull/1589)).
- COM loading behavior fixed ([#1610](https://github.com/OpenRakis/Spice86/pull/1610)).
- EXE image loading relaxed to match DOS (fixes INSECTS.EXE) ([#1611](https://github.com/OpenRakis/Spice86/pull/1611)).
- FindLargestFree logic fix ([#1804](https://github.com/OpenRakis/Spice86/pull/1804)).
- NullReferenceException in CurrentDriveIndex fixed (Ultima V, [#1801](https://github.com/OpenRakis/Spice86/pull/1801)).
- Dune 2 crash from DBCS table segmented address miscalculation ([#1775](https://github.com/OpenRakis/Spice86/pull/1775)).
- Cycles limiting restored (had been accidentally removed) ([#1802](https://github.com/OpenRakis/Spice86/pull/1802)).
- Invalid opcode exception no longer crashes the emulator ([#1803](https://github.com/OpenRakis/Spice86/pull/1803), Kevin).
- Allocate space for all DosSysVars ([#2011](https://github.com/OpenRakis/Spice86/pull/2011), Ievgenii Meshcheriakov).
- IregsFrameSize at 0 prevents stack corruption ([#2035](https://github.com/OpenRakis/Spice86/pull/2035)).

### Game-specific fixes
- Alpha Waves: TSR support fix ([#1854](https://github.com/OpenRakis/Spice86/pull/1854)); INT 21h/4Ah specific behavior ([#1867](https://github.com/OpenRakis/Spice86/pull/1867)).
- Colonization: fix by Bruno Martinez ([#1858](https://github.com/OpenRakis/Spice86/pull/1858)).
- Civilization 1: infinite loop waiting for BDA Floppy Motor Counter ([#1808](https://github.com/OpenRakis/Spice86/pull/1808)).

### Input / video / audio
- Keyboard lock-up with concurrent queue locks ([#1617](https://github.com/OpenRakis/Spice86/pull/1617)).
- KeyboardReset was called twice.
- A20Gate enabled/disabled was switched.
- Mouse driver drift prevented ([#1809](https://github.com/OpenRakis/Spice86/pull/1809)).
- Unimplemented INT 33h mouse commands now silently ignored ([#1779](https://github.com/OpenRakis/Spice86/pull/1779)).
- VGA rendering on unconstructed card prevented ([#1571](https://github.com/OpenRakis/Spice86/pull/1571), Kevin).
- Video aspect ratio corrected with dynamic ScaleTransform ([#1833](https://github.com/OpenRakis/Spice86/pull/1833)).
- PCM performance and reliability with tick mode.
- GetFunctionalityInfo now returns real values instead of dummies (Stefan Hueg, [#1487](https://github.com/OpenRakis/Spice86/pull/1487)).
- EGA/VGA read mode 1 per-plane contributions respected (Karl Lenz).

### Debugger / UI
- Memory view regression fixed ([#1465](https://github.com/OpenRakis/Spice86/pull/1465)).
- Multi-exe game dumps no longer share the same folder ([#1422](https://github.com/OpenRakis/Spice86/pull/1422)).
- Interrupt breakpoint IP display corrected ([#1544](https://github.com/OpenRakis/Spice86/pull/1544)).
- Step-into and EmulatorBreakpointManager exceptions fixed ([#1547](https://github.com/OpenRakis/Spice86/pull/1547)).
- Debugger visual glitch when reaching a breakpoint ([#1851](https://github.com/OpenRakis/Spice86/pull/1851)).
- Input event handling moved to emulation thread.

### Build / CI
- CS1591 warning treated as error in prerelease workflow ([#1455](https://github.com/OpenRakis/Spice86/pull/1455)/[#1456](https://github.com/OpenRakis/Spice86/pull/1456)).
- `\r` constraint removed from CLI parameter parsing ([#1907](https://github.com/OpenRakis/Spice86/pull/1907), LowLevelMahn).

---

## 5. Refactorings

- **Legacy CPU class removal** ([#1614](https://github.com/OpenRakis/Spice86/pull/1614), Kevin Ferrare): old CPU and related classes deleted.
- **CFG node successor decoupled from execution** ([#1774](https://github.com/OpenRakis/Spice86/pull/1774), Kevin Ferrare).
- **CfgCpu AST to Expression trees** ([#1486](https://github.com/OpenRakis/Spice86/pull/1486), Kevin).
- **Emulation loop scheduler rewrite** ([#1572](https://github.com/OpenRakis/Spice86/pull/1572), Kevin Ferrare): decoupled from PIC, simplified with priority queue, reintroduced cycle-based clock.
- **PicEventQueue renamed to DeviceScheduler** ([#1512](https://github.com/OpenRakis/Spice86/pull/1512)).
- **IO containers removed** ([#1619](https://github.com/OpenRakis/Spice86/pull/1619)).
- **IPauseHandler moved from CfgCpu to EmulatorBreakpointsManager** ([#1544](https://github.com/OpenRakis/Spice86/pull/1544)).
- **NukedOPL3 replaced with NuGet package** ([#1908](https://github.com/OpenRakis/Spice86/pull/1908), Stefan Hueg).
- **PS/2 keyboard and INT 9h rewrite**: removed goto/labels, introduced ScanCode set 1 enum, consolidated four reference fields into one class.
- **Keyboard FIFO** (Kevin Ferrare): replaced previous keyboard buffer with a proper FIFO.
- **Breakpoint UI refactored**: shared MemoryBreakpointUserControl, pure XAML bindings, ViewModel consolidation ([#1485](https://github.com/OpenRakis/Spice86/pull/1485)).
- **Optional parameter removal, singleton elimination** ([#1470](https://github.com/OpenRakis/Spice86/pull/1470)).
- **Moved to .NET 10** ([#1548](https://github.com/OpenRakis/Spice86/pull/1548)).

---

## 6. UI Changes

- **Docking debugger layout** ([#1525](https://github.com/OpenRakis/Spice86/pull/1525)): debugger window panels are now dockable/rearrangeable.
- **Register UI improvements** ([#1845](https://github.com/OpenRakis/Spice86/pull/1845)): formatting, highlighting, and theming for CPU register display.
- **CfgCpu graph rendering improved** ([#1811](https://github.com/OpenRakis/Spice86/pull/1811)): cleaner, more informative CFG visualization.
- **Video aspect ratio correction** ([#1833](https://github.com/OpenRakis/Spice86/pull/1833)): dynamic ScaleTransform bound to video-mode aspect ratio.
- **Software mixer UI** (part of [#1635](https://github.com/OpenRakis/Spice86/pull/1635)): visual mixer panel for the new audio stack.
- **CPU Heavy log and ASM output panels** ([#1850](https://github.com/OpenRakis/Spice86/pull/1850), [#1855](https://github.com/OpenRakis/Spice86/pull/1855), [#1870](https://github.com/OpenRakis/Spice86/pull/1870)): new log views showing register state and DOSBox-format assembly.
- **Breakpoint memory-value conditions** ([#1485](https://github.com/OpenRakis/Spice86/pull/1485)): shared user control for memory breakpoint value conditions across both Breakpoints and Memory views.
- **Debugger visual fix** ([#1851](https://github.com/OpenRakis/Spice86/pull/1851)): resolved visual glitch when hitting a breakpoint.
- **Memory view regression fix** ([#1465](https://github.com/OpenRakis/Spice86/pull/1465)).

---

## 7. Breaking Changes for Override Projects (Public APIs)

The following changes in `Spice86.Core` and `Spice86.Shared` may require updates in downstream override projects:

| Change | PR | Impact |
|---|---|---|
| Old CPU and related classes removed | [#1614](https://github.com/OpenRakis/Spice86/pull/1614) | Any code referencing legacy CPU types must switch to `CfgCpu` equivalents. |
| `PicEventQueue` renamed to `DeviceScheduler` | [#1512](https://github.com/OpenRakis/Spice86/pull/1512) | Update type references. |
| PIT/timer subsystem reshaped | [#1427](https://github.com/OpenRakis/Spice86/pull/1427) | `Timer`, `CounterActivator`, `Pit8254Counter`, `Pit8254Register` removed. New types: `PitTimer`, `IPitControl`, `IPitSpeaker`, `IWallClock`, `PitChannelSnapshot`. |
| State serialization API renamed | [#1852](https://github.com/OpenRakis/Spice86/pull/1852) | `RecordedDataReader`/`Writer` → `EmulationStateDataReader`/`Writer`; `ExecutionDump` → `ExecutionAddresses`; `ExecutionFlowRecorder` → `ExecutionAddressesExtractor`; `GhidraSymbolsDumper` → `GhidraSymbolsExporter`; `MemoryDataExporter.DumpMemory()` → `.Write()`. |
| `FunctionCall` record signature changed | [#1614](https://github.com/OpenRakis/Spice86/pull/1614) | `IsReturnRecorded` field removed; `ICall`/`Call` helper `recordReturn` parameter removed. |
| `DosProcessManager` reshaped | [#1686](https://github.com/OpenRakis/Spice86/pull/1686) | No longer extends `DosFileLoader`; constructor takes `Stack`; `DosProgramSegmentPrefixTracker` removed; process loading moved to internal `DosProgramLoader`. |
| `DosMemoryManager` constructor changed | [#1604](https://github.com/OpenRakis/Spice86/pull/1604) | Now takes `initialPspSegment` directly instead of `DosProgramSegmentPrefixTracker`. |
| `EmulatorBreakpointsManager` constructor expanded | [#1567](https://github.com/OpenRakis/Spice86/pull/1567) | Now requires `IMemory` and additional parameters for condition compilation. |
| `VgaCard` constructor changed | various | Takes `IGuiVideoPresentation` instead of `IGui`. |
| `Clock` class removed | [#1602](https://github.com/OpenRakis/Spice86/pull/1602) | Replaced by `CyclesClock`/`EmulatedClock` implementing `IEmulatedClock`. |
| `CycleLimiterBase` abstract class removed | [#1572](https://github.com/OpenRakis/Spice86/pull/1572) | `CpuCycleLimiter` now implements `ICyclesLimiter` directly. |
| `CSharpOverrideHelper` additions | various | `FarRet32()`, `NearRet32()` added; `ReturnOperationsHelper` exposed instead of `Cpu`. |
| `DosProgramSegmentPrefix.NextSegment` renamed to `CurrentSize` | [#1686](https://github.com/OpenRakis/Spice86/pull/1686) | Update field references. |
| `DosInt21Handler` constructor changed | [#1686](https://github.com/OpenRakis/Spice86/pull/1686) | Takes `DosProcessManager` instead of separate `DosPspTracker`/`Clock` parameters. |

**Migration advice**: recompile override projects against v12 and resolve the renamed/removed types listed above. The biggest impact areas are the timer/PIT abstractions, state serialization APIs, and DOS process management.

---

## 8. Detailed Commit-by-Commit Changes

### April 2026

| Hash | Date | Author | Subject |
|---|---|---|---|
| 27ff2ff | 2026-04-03 | Maximilien Noal | chore: v12 of Nuget package ([#2054](https://github.com/OpenRakis/Spice86/pull/2054)) |
| 424154a | 2026-04-01 | Copilot | Implement VGA horizontal pixel panning (AR13 smooth scrolling) ([#2040](https://github.com/OpenRakis/Spice86/pull/2040)) |
| 043bbbf | 2026-04-01 | Joris van Eijden | feat(mcp): improve tool descriptions, inline screenshots, and enable custom tool suppliers ([#2053](https://github.com/OpenRakis/Spice86/pull/2053)) |
| f6b0ae3 | 2026-04-01 | Kevin | feat: Make VGA rendering happen on event base, deterministic registers, renderer perf ([#2005](https://github.com/OpenRakis/Spice86/pull/2005)) |

### March 2026

| Hash | Date | Author | Subject |
|---|---|---|---|
| e33dc46 | 2026-03-28 | Maximilien Noal | fix: VgaFunctionnality double-division of text amount ([#2036](https://github.com/OpenRakis/Spice86/pull/2036)) |
| aad2b63 | 2026-03-28 | Maximilien Noal | fix: IregsFrameSize at 0 prevents stack corruption ([#2035](https://github.com/OpenRakis/Spice86/pull/2035)) |
| 27191f3 | 2026-03-28 | Maximilien Noal | chore: remove small oversights ([#2034](https://github.com/OpenRakis/Spice86/pull/2034)) |
| 28b546e | 2026-03-27 | Maximilien Noal | Feature: MCP Server for reverse engineering ([#1924](https://github.com/OpenRakis/Spice86/pull/1924)) |
| 79ed682 | 2026-03-27 | Maximilien Noal | feat: Theme-aware, syntax-highlighted CFG graph rendering ([#2012](https://github.com/OpenRakis/Spice86/pull/2012)) |
| 0b5ee44 | 2026-03-27 | Kevin | feat: Benchmark mode, stop emulator after N cycles ([#2032](https://github.com/OpenRakis/Spice86/pull/2032)) |
| f8d03c7 | 2026-03-25 | Maximilien Noal | fix: PCM bug via corrected 11.4 Spice86.Audio package ([#2031](https://github.com/OpenRakis/Spice86/pull/2031)) |
| 8348945 | 2026-03-24 | Maximilien Noal | Feature: HTTP server for memory read/write by other processes ([#1971](https://github.com/OpenRakis/Spice86/pull/1971)) |
| b9f5fec | 2026-03-24 | Copilot | Add GitHub Pages site for Spice86 ([#2018](https://github.com/OpenRakis/Spice86/pull/2018)) |
| b5cd8c7 | 2026-03-24 | Maximilien Noal | refactor: command line parsing ([#2019](https://github.com/OpenRakis/Spice86/pull/2019)) |
| a28efa2 | 2026-03-22 | Ievgenii Meshcheriakov | fix: allocate space for all DosSysVars ([#2011](https://github.com/OpenRakis/Spice86/pull/2011)) |
| 3e66bd2 | 2026-03-20 | Maximilien Noal | fix: remove some constant GC allocations from ToBits method ([#2008](https://github.com/OpenRakis/Spice86/pull/2008)) |
| a62c216 | 2026-03-19 | Maximilien Noal | fix: fix both pause/unpause and step into and step over ([#1968](https://github.com/OpenRakis/Spice86/pull/1968)) |
| 0fe4979 | 2026-03-18 | Maximilien Noal | chore: update packages ([#1959](https://github.com/OpenRakis/Spice86/pull/1959)) |
| 397a716 | 2026-03-17 | Kevin | fix: VGA renderer depends on emulated time, InstructionsPerSecond restored ([#1994](https://github.com/OpenRakis/Spice86/pull/1994)) |
| a10ce01 | 2026-03-16 | Maximilien Noal | feature: Add jump arc visualization to disassembly view ([#1961](https://github.com/OpenRakis/Spice86/pull/1961)) |
| 025ca02 | 2026-03-15 | Copilot | chore: Display last CFG node rendering in SingleStepTest failure messages and fix modrm parser ([#1970](https://github.com/OpenRakis/Spice86/pull/1970)) |
| c1c3ae7 | 2026-03-13 | Kevin | fix: CALL to RET link does not detect self modifying code in some cases ([#1966](https://github.com/OpenRakis/Spice86/pull/1966)) |
| 3d34410 | 2026-03-13 | Maximilien Noal | chore: better debug window icon ([#1965](https://github.com/OpenRakis/Spice86/pull/1965)) |
| a3bfc47 | 2026-03-12 | Maximilien Noal | Fix: MT32 and General MIDI were silent ([#1963](https://github.com/OpenRakis/Spice86/pull/1963)) |
| 52e4e89 | 2026-03-11 | Maximilien Noal | fix: step into ([#1960](https://github.com/OpenRakis/Spice86/pull/1960)) |
| 94c9ad0 | 2026-03-11 | Kevin | feat: Preliminary single step tests with revocation lists ([#1778](https://github.com/OpenRakis/Spice86/pull/1778)) |
| 6bb3127 | 2026-03-11 | Kevin | fix: Display correct link type ([#1948](https://github.com/OpenRakis/Spice86/pull/1948)) |
| 19e5deb | 2026-03-08 | Maximilien Noal | Fix: PCM Performance, and v12 of Nuget package release (once merged) ([#1947](https://github.com/OpenRakis/Spice86/pull/1947)) |
| e1f252e | 2026-03-08 | Maximilien Noal | docs: document SB type preferences |
| c82550b | 2026-03-08 | Maximilien Noal | docs: Lands Of Lore prefers SbType SB2 to not crash |
| 145a9a4 | 2026-03-08 | Maximilien Noal | fix: PCM performance and reliability with tick mode |
| 6a635d8 | 2026-03-06 | Maximilien Noal | Cross platform audio overhaul ([#1635](https://github.com/OpenRakis/Spice86/pull/1635)) |
| 1922c6b | 2026-03-04 | Maximilien Noal | feature: full CP/M FCB file API ([#1780](https://github.com/OpenRakis/Spice86/pull/1780)) |
| d17e8b0 | 2026-03-01 | Alberto Marnetto | Open the same file handles as DOS does ([#1869](https://github.com/OpenRakis/Spice86/pull/1869)) |

### February 2026

| Hash | Date | Author | Subject |
|---|---|---|---|
| f54028b | 2026-02-21 | LowLevelMahn | ignoring MSHERC.COM's INT 10h/AH=EFh ([#1909](https://github.com/OpenRakis/Spice86/pull/1909)) |
| effa98e | 2026-02-21 | Stefan Hueg | replace NukedOPL3 port with NuGet package ([#1908](https://github.com/OpenRakis/Spice86/pull/1908)) |
| a95a686 | 2026-02-21 | LowLevelMahn | removes `\r` constraint in CLI parameter ([#1907](https://github.com/OpenRakis/Spice86/pull/1907)) |
| c8fee04 | 2026-02-12 | Maximilien Noal | fix: CloseFileOrDevice sets AL to refcount ([#1844](https://github.com/OpenRakis/Spice86/pull/1844)) |
| f4dba24 | 2026-02-10 | Kevin | feat: Log registers in heavy log ([#1870](https://github.com/OpenRakis/Spice86/pull/1870)) |
| 6958396 | 2026-02-09 | Maximilien Noal | fix: dock semi theme locale ([#1871](https://github.com/OpenRakis/Spice86/pull/1871)) |
| 8485286 | 2026-02-09 | Maximilien Noal | fix: Alpha Waves loader ([#1867](https://github.com/OpenRakis/Spice86/pull/1867)) |
| 8658083 | 2026-02-06 | Maximilien Noal | fix: debugger visual glitch at breakpoint ([#1851](https://github.com/OpenRakis/Spice86/pull/1851)) |
| a1c1a6e | 2026-02-06 | Bruno Martinez | Fix Colonization game ([#1858](https://github.com/OpenRakis/Spice86/pull/1858)) |
| 08cb078 | 2026-02-05 | Kevin | Merge [#1855](https://github.com/OpenRakis/Spice86/pull/1855) (DOSBox-format ASM) |
| e5bd501 | 2026-02-01 | Kevin Ferrare | feat: ASM output options, DOSBox format |
| de98e05 | 2026-02-03 | Maximilien Noal | Fix/TSR support for Alpha Waves ([#1854](https://github.com/OpenRakis/Spice86/pull/1854)) |
| aa6f50c | 2026-02-03 | LowLevelMahn | dec/hex/bin values for ProgramEntryPointSegment ([#1856](https://github.com/OpenRakis/Spice86/pull/1856)) |
| 27b55f8 | 2026-02-03 | Kevin | Merge [#1857](https://github.com/OpenRakis/Spice86/pull/1857) (INT 10h,0Bh handler) |
| f129a33 | 2026-02-02 | Alberto Marnetto | VgaBios: handle INT 10h,0Bh for unexpected BX |
| 4dd42ea | 2026-02-01 | Kevin Ferrare | feat: More complete AST subsystem |
| 3a09519 | 2026-02-01 | Kevin | Merge [#1852](https://github.com/OpenRakis/Spice86/pull/1852) (state serialization refactor) |
| 2398f17 | 2026-01-31 | Kevin Ferrare | feat: state serialization refactor + assembly listing export |

### January 2026

| Hash | Date | Author | Subject |
|---|---|---|---|
| acf2222 | 2026-01-29 | Kevin | feat: CPU Heavy log ([#1850](https://github.com/OpenRakis/Spice86/pull/1850)) |
| 261d1cc | 2026-01-29 | Maximilien Noal | fix: GetCurrentDirectory crash ([#1839](https://github.com/OpenRakis/Spice86/pull/1839)) |
| ef25f0d | 2026-01-29 | Maximilien Noal | Improved CfgCpu UI graph ([#1811](https://github.com/OpenRakis/Spice86/pull/1811)) |
| e104b8e | 2026-01-28 | Maximilien Noal | feat: register UI improvements ([#1845](https://github.com/OpenRakis/Spice86/pull/1845)) |
| cbc7430 | 2026-01-25 | Maximilien Noal | chore: ModifyMemoryBlock comment |
| 19554dd | 2026-01-25 | Maximilien Noal | tests: ASM tests DOS realloc |
| 60e6e6c | 2026-01-24 | Maximilien Noal | fix: CurrentSize after allocated block |
| 6448bc9 | 2026-01-24 | Maximilien Noal | fix: ModifyMemoryBlock returns segment in AX |
| e2c9975 | 2026-01-24 | Maximilien Noal | fix: COM file allocated entire available memory |
| 782594e | 2026-01-25 | Maximilien Noal | chore: update NuGet packages ([#1831](https://github.com/OpenRakis/Spice86/pull/1831)) |
| 2360e15 | 2026-01-22 | Maximilien Noal | fix: video aspect ratio ([#1833](https://github.com/OpenRakis/Spice86/pull/1833)) |
| 017153e | 2026-01-21 | Alberto Marnetto | Implement DOS INT 2Ah handler ([#1810](https://github.com/OpenRakis/Spice86/pull/1810)) |
| 0ff692d | 2026-01-20 | Maximilien Noal | fix: Civ1 infinite loop ([#1808](https://github.com/OpenRakis/Spice86/pull/1808)) |
| a7bbbf1 | 2026-01-20 | Maximilien Noal | feat: DOS/V INT 15h error ([#1782](https://github.com/OpenRakis/Spice86/pull/1782)) |
| dbbb715 | 2026-01-20 | Kevin | Merge [#1807](https://github.com/OpenRakis/Spice86/pull/1807) (CI fix) |
| fb2af41 | 2026-01-20 | Maximilien Noal | fix: ignore unimplemented INT 33h commands ([#1779](https://github.com/OpenRakis/Spice86/pull/1779)) |
| ff205d8 | 2026-01-20 | Maximilien Noal | feature: INT 21h AH=01h char input with echo ([#1781](https://github.com/OpenRakis/Spice86/pull/1781)) |
| bbe43c1 | 2026-01-19 | Maximilien Noal | feat: typematic rate and delay ([#1806](https://github.com/OpenRakis/Spice86/pull/1806)) |
| aae821f | 2026-01-19 | Maximilien Noal | fix: mouse driver drift ([#1809](https://github.com/OpenRakis/Spice86/pull/1809)) |
| 5cabe4a | 2026-01-19 | Maximilien Noal | fix: FindLargestFree logic ([#1804](https://github.com/OpenRakis/Spice86/pull/1804)) |
| 6d630fe | 2026-01-17 | Maximilien Noal | chore: README refers to .NET 10 |
| 0f69cde | 2026-01-17 | Maximilien Noal | fix: pre-release CI packaging |
| c73f54a | 2026-01-16 | Maximilien Noal | fix: cycles limiting restored ([#1802](https://github.com/OpenRakis/Spice86/pull/1802)) |
| b93d07b | 2026-01-16 | Kevin | Allow invalid opcode without crash ([#1803](https://github.com/OpenRakis/Spice86/pull/1803)) |
| afb27e0 | 2026-01-15 | Maximilien Noal | fix: CurrentDriveIndex null ref (Ultima V, [#1801](https://github.com/OpenRakis/Spice86/pull/1801)) |
| 17939141 | 2026-01-14 | Maximilien Noal | Full DOS process/TSR support ([#1686](https://github.com/OpenRakis/Spice86/pull/1686)) |
| 02a8051 | 2026-01-12 | Maximilien Noal | fix: Dune 2 DBCS address crash ([#1775](https://github.com/OpenRakis/Spice86/pull/1775)) |
| 713be75 | 2026-01-11 | Kevin | Merge [#1774](https://github.com/OpenRakis/Spice86/pull/1774) (CFG successor separation) |
| 3fb6ef4 | 2026-01-10 | Kevin Ferrare | Separate CFG node successor from execution |
| 177f35f | 2026-01-05 | Kevin | Merge [#1614](https://github.com/OpenRakis/Spice86/pull/1614) (remove old CPU) |
| 8630d34 | 2026-01-05 | Kevin Ferrare | Remove old CPU and related classes |

### December 2025

| Hash | Date | Author | Subject |
|---|---|---|---|
| 660cfdf | 2025-12-26 | Copilot | Improved DOS Memory Manager ([#1604](https://github.com/OpenRakis/Spice86/pull/1604)) |
| b585b9b | 2025-12-26 | Copilot | EMS improvements and bug fixes ([#1601](https://github.com/OpenRakis/Spice86/pull/1601)) |
| b85fdff | 2025-12-23 | Maximilien Noal | Three SoundBlaster DSP commands ([#1679](https://github.com/OpenRakis/Spice86/pull/1679)) |
| 6dd376f | 2025-12-20 | Maximilien Noal | feat: Get List of Lists pointer ([#1680](https://github.com/OpenRakis/Spice86/pull/1680)) |
| 273a44c | 2025-12-18 | Copilot | RTC/CMOS, BIOS Wait, DOS time/date, IVT fix ([#1602](https://github.com/OpenRakis/Spice86/pull/1602)) |
| b539f5f | 2025-12-09 | Copilot | DOS CDS and DBCS structures ([#1603](https://github.com/OpenRakis/Spice86/pull/1603)) |
| 46a7daf | 2025-12-08 | Maximilien Noal | chore: move to .NET 10 ([#1548](https://github.com/OpenRakis/Spice86/pull/1548)) |
| 1cf8d9e | 2025-12-07 | Kevin | fix: Restore performance counter ([#1620](https://github.com/OpenRakis/Spice86/pull/1620)) |
| 69ce401 | 2025-12-07 | Maximilien Noal | refactor: remove IO containers ([#1619](https://github.com/OpenRakis/Spice86/pull/1619)) |
| 418f5d0 | 2025-12-07 | Kevin | Merge [#1572](https://github.com/OpenRakis/Spice86/pull/1572) (event loop scheduler) |
| 9274c0d | 2025-11-30 | Kevin Ferrare | refactor: decouple emulation loop from PIC |
| 832df5d | 2025-12-07 | Maximilien Noal | fix: COM loading behavior ([#1610](https://github.com/OpenRakis/Spice86/pull/1610)) |
| a9f5f9e | 2025-12-07 | Maximilien Noal | fix: keyboard lock-up ([#1617](https://github.com/OpenRakis/Spice86/pull/1617)) |
| 5cbcefcb | 2025-12-06 | Maximilien Noal | fix: EXE loading relaxed (INSECTS.EXE, [#1611](https://github.com/OpenRakis/Spice86/pull/1611)) |
| 1634e51 | 2025-12-06 | LowLevelMahn | fixes PSP commandline encoding ([#1600](https://github.com/OpenRakis/Spice86/pull/1600)) |
| 81210a4 | 2025-12-05 | Copilot | Restore HasActiveBreakpoints optimization ([#1586](https://github.com/OpenRakis/Spice86/pull/1586)) |
| 94eb4b3 | 2025-12-04 | Maximilien Noal | fix: Grp4Callback for DOS EXEC ([#1589](https://github.com/OpenRakis/Spice86/pull/1589)) |
| b4d1ca8 | 2025-12-03 | Copilot | Conditional breakpoint expressions ([#1567](https://github.com/OpenRakis/Spice86/pull/1567)) |
| 8609f42 | 2025-12-03 | Kevin | fix: VGA rendering on unconstructed card ([#1571](https://github.com/OpenRakis/Spice86/pull/1571)) |
| 55e3521 | 2025-12-01 | Kevin | Merge [#1568](https://github.com/OpenRakis/Spice86/pull/1568) (AI guidelines) |
| 9ed4318 | 2025-12-01 | Maximilien Noal | Update copilot-instructions.md |

### November 2025

| Hash | Date | Author | Subject |
|---|---|---|---|
| ef40122 | 2025-11-30 | Maximilien Noal | chore: AI guidelines refinement |
| 1e8c039 | 2025-11-30 | Kevin Ferrare | Use a proper FIFO for keyboard |
| 58ab16c | 2025-11-30 | Kevin | Merge [#1544](https://github.com/OpenRakis/Spice86/pull/1544) (interrupt breakpoint fix) |
| 14d7f66 | 2025-11-30 | Kevin Ferrare | Improve breakpoint test alignment with UI |
| 725a5be | 2025-11-30 | Kevin | Merge [#1547](https://github.com/OpenRakis/Spice86/pull/1547) (step-into fix) |
| d66a239 | 2025-11-30 | Kevin | Apply Copilot suggestion |
| 3597627 | 2025-11-29 | Maximilien Noal | feat: Set Current PSP ([#1565](https://github.com/OpenRakis/Spice86/pull/1565)) |
| 601d413 | 2025-11-27 | Karl Lenz | Respect EGA/VGA read mode 1 per-plane contributions |
| e407166 | 2025-11-25 | Maximilien Noal | chore: typo |
| b40b886 | 2025-11-25 | Maximilien Noal | refactor: removed empty statement |
| fbe7ed7 | 2025-11-25 | Maximilien Noal | chore: fix comment |
| 2b488f3 | 2025-11-25 | Maximilien Noal | chore: copilot instructions ([#1550](https://github.com/OpenRakis/Spice86/pull/1550)) |
| c9ca9e8 | 2025-11-25 | copilot-swe-agent | Fix test: dispose ManualResetEvent |
| 12745c1 | 2025-11-25 | copilot-swe-agent | Move WaitIfPaused to UI breakpoint action |
| a755ad9 | 2025-11-25 | copilot-swe-agent | Move IPauseHandler to EmulatorBreakpointsManager |
| 96d5796 | 2025-11-23 | copilot-swe-agent | Refactor test to use Spice86Creator |
| 1cd03c1 | 2025-11-23 | copilot-swe-agent | Fix interrupt breakpoint IP pause order |
| 14140fa | 2025-11-23 | copilot-swe-agent | Update test for CfgCpu pause handler |
| 7a64b62 | 2025-11-23 | copilot-swe-agent | Revert Core changes for interrupt pause |
| 62bb416 | 2025-11-22 | copilot-swe-agent | Fix interrupt breakpoint pause timing |
| 5e7ee8e | 2025-11-22 | copilot-swe-agent | Improve interrupt breakpoint Paused event test |
| 2aa838c | 2025-11-22 | Maximilien Noal | refactor: call Pic.RunQueue() once |
| e28dda4 | 2025-11-22 | Maximilien Noal | chore: remove dead code |
| bc40541 | 2025-11-22 | Maximilien Noal | fix: step-into and breakpoint manager exceptions |
| e6cac8c | 2025-11-21 | copilot-swe-agent | Fix interrupt breakpoint IP display |
| f64f807 | 2025-11-21 | copilot-swe-agent | Add test for interrupt breakpoint IP bug |
| 855423d | 2025-11-21 | copilot-swe-agent | Fix interrupt breakpoint IP display |
| 0c1ad96 | 2025-11-21 | copilot-swe-agent | Initial plan |
| 771f2fa | 2025-11-18 | Maximilien Noal | doc: Intel8041Controller XML doc |
| 0248e6b | 2025-11-18 | Maximilien Noal | doc: convert comments to XML doc |
| 67e2ece | 2025-11-18 | Maximilien Noal | chore: revert goto/label removal (regression) |
| 5a10b22 | 2025-11-18 | Maximilien Noal | chore: remove+sort usings |
| 8bfe397 | 2025-11-18 | Maximilien Noal | doc: INT 9h documentation |
| 944f057 | 2025-11-18 | Maximilien Noal | refactor: INT 9h ScanCode 1 enum |
| 2ed29ca | 2025-11-18 | Maximilien Noal | refactor: remove goto/labels in INT 9h |
| 16f3cb5 | 2025-11-18 | Maximilien Noal | refactor: PS2Keyboard field renames |
| db4e2f8 | 2025-11-18 | Maximilien Noal | fix: KeyboardReset called twice |
| f2b482a | 2025-11-18 | Maximilien Noal | refactor: rename ProcessScancode |
| 0cf6598 | 2025-11-18 | Maximilien Noal | docs: KeyboardScancodeConverter summary |
| f7bcf1b | 2025-11-18 | Maximilien Noal | refactor: code set 1 enum |
| a0a19e7 | 2025-11-18 | Maximilien Noal | doc: KeyboardScancodeConverter XML |
| 4235a88 | 2025-11-18 | Maximilien Noal | refactor: INT 9h XML comments |
| f585ac9 | 2025-11-18 | Maximilien Noal | refactor: clearer INT 9h code |
| 6174d83 | 2025-11-17 | Maximilien Noal | feature: Full PS/2 controller, keyboard, INT 9h |
| c734af5 | 2025-11-17 | Copilot | Docking framework for debugger ([#1525](https://github.com/OpenRakis/Spice86/pull/1525)) |
| f25aea0 | 2025-11-15 | Maximilien Noal | refactor: PicEventQueue → DeviceScheduler ([#1512](https://github.com/OpenRakis/Spice86/pull/1512)) |
| 16d3005 | 2025-11-13 | Kevin | Merge [#1485](https://github.com/OpenRakis/Spice86/pull/1485) (breakpoint UI refactor) |
| 1137f67 | 2025-11-12 | Stefan Hueg | Merge [#1508](https://github.com/OpenRakis/Spice86/pull/1508) (package updates) |
| e607abe | 2025-11-12 | Stefan Hueg | CHORE: Remove unused packages |
| bc0e667 | 2025-11-12 | Stefan Hueg | CHORE: Update packages |
| 6c34739 | 2025-11-12 | Stefan Hueg | Merge [#1427](https://github.com/OpenRakis/Spice86/pull/1427) (PIT/PIC/OPL/ADG) |
| 8819e5b | 2025-11-12 | Stefan Hueg | Fix breakpoint tests, dispose machine |
| 6ab02f5 | 2025-11-11 | Stefan Hueg | Add adaptive cycle budget |
| 0ed8b20 | 2025-11-11 | Stefan Hueg | Merge [#1492](https://github.com/OpenRakis/Spice86/pull/1492) (perf measurement) |
| 6010054 | 2025-11-11 | Stefan Hueg | Fix: perf measurement self-containing |
| 70617920 | 2025-11-11 | Stefan Hueg | Fix: breakpoint handling perf regression ([#1491](https://github.com/OpenRakis/Spice86/pull/1491)) |
| a9e42ce | 2025-11-11 | Stefan Hueg | Merge [#1490](https://github.com/OpenRakis/Spice86/pull/1490) (Dune fix) |
| 91613be | 2025-11-11 | Stefan Hueg | Fix: corruption in Dune |
| 3940cb6 | 2025-11-09 | Stefan Hueg | render smaller OPL3 chunks |
| 21ff85a | 2025-11-09 | Stefan Hueg | Adlib Gold & NukedOPL perf improvements |
| 742221350 | 2025-11-09 | Stefan Hueg | CfgCpu improvements |
| af1df51 | 2025-11-09 | Kevin | CfgCpu AST to Expression trees ([#1486](https://github.com/OpenRakis/Spice86/pull/1486)) |
| 64865da | 2025-11-09 | Maximilien Noal | refactor: share common ViewModel code |
| d9d6488–54c4179 | 2025-11-08–09 | copilot-swe-agent | Breakpoint UI refactor series ([#1485](https://github.com/OpenRakis/Spice86/pull/1485)) |
| d77e904 | 2025-11-10 | copilot-swe-agent | Fix memory breakpoint value condition on edit |
| 395a036 | 2025-11-10 | Stefan Hueg | Perf: breakpoint checks ([#1488](https://github.com/OpenRakis/Spice86/pull/1488)) |
| 04de055 | 2025-11-10 | Stefan Hueg | Improve performance measurements ([#1489](https://github.com/OpenRakis/Spice86/pull/1489)) |
| bfa69c0 | 2025-11-10 | Stefan Hueg | Merge [#1487](https://github.com/OpenRakis/Spice86/pull/1487) (GetFunctionalityInfo) |
| 7066ba5 | 2025-11-10 | Stefan Hueg | Fix: return real GetFunctionalityInfo values |
| 4ed75fe | 2025-11-10 | Stefan Hueg | Merge [#1467](https://github.com/OpenRakis/Spice86/pull/1467) (CfgCpu fixes) |
| 934894f | 2025-11-10 | Stefan Hueg | fix build |
| dc3bbf6 | 2025-11-10 | Stefan Hueg | CPUID → CpuInvalidOpcodeException |
| 4d5f8a3–d8e4184 | 2025-11-03 | Stefan Hueg | 386+ instruction fixes (ENTER, LEA, Jcc, ROR, SALC, LSS, ALU) |
| 15383a0 | 2025-11-08 | Maximilien Noal | fix: multi-exe dump folder ([#1422](https://github.com/OpenRakis/Spice86/pull/1422)) |
| bde7da3 | 2025-11-05 | Stefan Hueg | update licensing |
| e515988 | 2025-11-05 | Stefan Hueg | add READMEs for distributed libs |
| 787c4ee | 2025-11-05 | Stefan Hueg | Add licenses |
| 41cc456 | 2025-11-05 | Stefan Hueg | New PIC/PIT/OPL3/Adlib Gold/DMA/SB improvements |
| 443e44e | 2025-11-04 | Maximilien Noal | refactor: no optional param, no singleton ([#1470](https://github.com/OpenRakis/Spice86/pull/1470)) |
| 0aceee4 | 2025-11-03 | Stefan Hueg | Revert "change LICENSE to GPLv3" ([#1469](https://github.com/OpenRakis/Spice86/pull/1469)) |
| f3480aa | 2025-11-03 | Stefan Hueg | Merge [#1468](https://github.com/OpenRakis/Spice86/pull/1468) (license change) |
| db88345 | 2025-11-03 | Stefan Hueg | change LICENSE to GPLv3 |
| 79a436b | 2025-11-02 | Maximilien Noal | fix: memory view regression ([#1465](https://github.com/OpenRakis/Spice86/pull/1465)) |
| 78018a8 | 2025-11-01 | Maximilien Noal | Fix CS1591 warning in prerelease CI ([#1455](https://github.com/OpenRakis/Spice86/pull/1455)/[#1456](https://github.com/OpenRakis/Spice86/pull/1456)) |
| 0be6e4e | 2025-11-01 | Maximilien Noal | PR fix: tests for PIT/PIC/NukedOPL/SB/ADG ([#1457](https://github.com/OpenRakis/Spice86/pull/1457)) |
