# Breaking Changes

CfgCpu public types formerly named Discriminator* are now Signature*; rename any consuming code and related helpers (#1337).

IMemory/Memory more clearly implements SneakilyRead/SneakilyWrite methods so memory can be read/written to without trigerring breakpoints.

Mouse driver contract exposes MouseStatusRecord CurrentMouseStatus instead of GetCurrentMouseStatus() and renames were done to the mouse classes; adjust implementations and overrides (#1421).

Callback API switched ICallback.Index to ushort 

As it was too much of a headache, we dropped the EmulationLoopRecall helper - remove dependencies on the deleted class (#1338, #1404).

# New Features

Internal Debugger now persists user breakpoints, offers bulk enable/disable controls, and supports conditional memory breakpoints that gate on byte values (#1300, #1413).

UI adds an on-screen emulated mouse position, a dedicated data-segment memory tab, and an update of AvaloniaHex improved clarity of the memory view (#1421, #1341, #1431).

DOS file manager handles relative seeks and surfaces strongly typed volume/device metadata for override authors (#1426, #1410).

Tooling can export video-card information and automatically allocates callback numbers above 0xFF for large override sets (#1356, #1342).

# Fixes

corrected EMS status reporting, ensured stack wrap-around at segment limits

Honored VGA vertical-sync write protection, fixes EXODUS game.

Avoided input events while paused (#1451, #1392, #1428, #1336).

Emulator UI: repaired the main window layout, hid cycle counters when the null limiter is active, and stabilized keyboard focus/bindings (#1424, #1423, #1411).

Debugger stability: stopped duplicate breakpoint reloads, unified address parsing, and fixed conditional breakpoint type defaults (#1418, #1417, #1419, #1420).

DOS correctness: treated INT 21h/0x42 offsets as signed, allowed reopening files without closing, and fixed wildcard matching for SimCity (#1402, #1365, #1343).

Logging & diagnostics: avoided noisy GDB shutdown errors, improved logging performance, and fixed a typo in the video controller register (#1340, #1416, #1409, #1400).