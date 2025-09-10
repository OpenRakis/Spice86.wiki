27b9891a very basic breakpoint support for modern debugger
31ab97c0 step over no longer abuses step into
7c4da656 somewhat better scrolling
5fce9f54 scrolling actually appears to be working now
500b2573 rename property
d66f4939 remove obsolete tests that provided 0 coverage
ad1dcf43 remove unrelated change
bcdd7961 refactor: don't allocate string if loglevel isn't Verbose
aadd29b3 refactor: DosMemoryManager, DosMemoryControlBlock, ModifyBlock, DosProcessManager (#1236)
a1310db2 refactor: use DispatcherPriority.Background in Paused event
9e9de721 refactor: logging in DosFileManager for IOCTL operations
3044270f refactor: UI project structure and namespaces (#1215)
2a4d583a refactor: log caller name in SetStateFromDosFileOperationResult
26ea4027 refactor: OPL3 outputs stereo for better performance
08972dd9 refactor: INT21 warns when a program has exited (#1084)
fc3c41b2 more compact disassembly view
e01a5553 merge from upstream
984c16e9 make disassembly text selectable
09b20213 improve headless mode (#1237)
ae287159 hotfix: Valdiation does not block fields updates. Plus: Memory addressable limit validation (limit is A20Gate.EndOfHighMemoryArea), MemoryEdit/MemoryEditAddress validation, simplified all CanExecute methods (#1133)
f45ee176 fix: cadaver CfgCpu hanging (#1309)
f30198ad fix: overrides work again with the UI start
f1229e17 fix: crash on SingleOrDefault with Linear comparison (#1310)
ea1839d0 fix: EMS and XMS could not be disabled (#1254)
e3e7360b fix: some minor mouse-related fixes and refactorings
dd1fe977 fix: UI was not 100% fully loaded before we started rendering
db3aab10 fix: allow for opening a host file by DOS more than once (#1199)
d9f5d44a fix: re-add styles from Semi.Avalonia libraries to DebugWindow
d6f43cde fix: headless param should now be properly parsed
ce1dc75e fix: crash in threadpool thread accessing ui object (#1315)
bdd84643 fix: 'call from invalid thread'
b1753d5e fix: add fuzzy file searching (#1260)
aae81cc2 fix: clamp program size calculation
a7a41e18 fix: NullReferenceException in CfgCpuViewModel
a2bb1101 fix: boot up in text mode when initDOS != false
9f4b9abe fix: dos IOCTL typo (0, not 9) (#1292)
82d8b8e5 fix: Completely stop view update timers on visual tree detach (#1113)
82b85d1d fix: correct image size calculation (#1287)
7a00637e fix: performance measurement was degrading performance (#1203)
76d1342a fix: package upgrade broke master (font resource ?) (#1299)
713cf65c fix: Duplicated Nuget package reference
58b3af3b fix: Don't crash with assert, throw instead (#1109)
585a98d4 fix: PIT Counter behavior was blocking Carmen Sandiego (#1246)
4e5a6b40 fix: Maximize conventionnal memory to 638,720 bytes (#1314)
4cf71406 fix: XMS hokablee jmp offset was not 16 bit.
3fef3b60 fix: crash when selected function does not exist (UI)
25fa1b27 fix: No ViewModel update if we only show MainWindow (#1112)
21c407f2 fix: UI frozen because of async (again) (#1176)
1db897d7 fix: ccrash in debugger UI on Task Cancellation
09cf0b50 fix: Pass reference to functions dict (#1096)
03e05e5e fix: vga sequencer register access
8ea46706 fix wrong next address for step over
5e1c8a37 fix out-of-bounds risk in GetDosString and simplify string handling (#1213)
32471bb4 fix display of short addresses
0d62f851 fix
bc00e8b9 feature: Shift Right Double Precision (SHRD) instruction
9173c953 feature: add Avalonia headless mode
f261852e feat: implement interrupt shadowing
cde97746 feat: CPU cycles limiting for real mode games (#1251)
b058b361 feat: MouseDriver QueryButtonReleasedCounter (#1189)
851ded24 feat: log caller in LogDosError to know operation
6a428a26 feat: CFG CPU Filterable Table View UI of CFG Nodes (#1308)
65e7cf9b feat: All address textboxes have input validation (#1118)
21079ac4 feat: call interrupt 0x1C on each timer tick (#1307)
0c9d2859 feat: SB mixer support for more channel (SB16) (#1311)
d123efc1 doc: fix incorrect dos in DOSINT21H
7756f69c doc: typo
24766f50 doc: updated DOS IOCTL documentation
339ed030 code microbenchmark template (#1111)
f157e8b6 chore: Update Nuget packages
ed3a45c6 chore: update Nuget packages
de32d719 chore: Update Nuget packages
db1f66ec chore: update nuget packages
d2f0f30a chore: Updated Nuget packages
ba912b8e chore: Update nuget packages
b5908e33 chore: Update all nuget packages
b29a9c8c chore: Updated all nuget packages
af6008f8 chore: update nuget packages
a660eafa chore: update Nuget packages
a5927a8e chore: Update nuget packages
a002890f chore: Update Nuget packages
9440a3c7 chore: update Nuget packages (#1298)
7b31b9a0 chore: remove obsolete nuget package
76413315 chore: remove WithLogLevel(Debug) in DisassemblyVM
6fe79be4 chore: Update Nuget packages
6e1d7c49 chore: remove dead code
5c3f9b68 chore: Update nuget packages
540af3e5 chore: removed 'realFileName' confusing code
4168d391 chore: updated nuget packages
40745aa1 chore: update nugets (#1332)
3a396276 chore: update nugets (#1288)
398cf7d2 chore: Upgrade all Nuget packages
2f71aab6 chore: fix Spice86 Nuget v9.0.0 packaging
2df86aa3 chore: upgrade nuget packages
133e473a chore: Spice86 Nuget Release v9.0.0 (#1085)
0fe5221f chore: Remove unused System.IO Nuget packages
0f6573a5 chore: Update nuget packages
0572f441 chore: update nuget packages
9087cf3e adds small native DOS test examples for partially missing DOS APIs (#1134)
d7169182 add debugger icons
875b9b83 WIP. 1st stab at creating a clone of the disassembly view with a partial rewrite.
4fcf1c0d WIP. Some semblance of working scrolling in the debugger
599fa68e WIP committing changes to better keep track of new changes
5f626c00 Various fixes to make debugging smoother. GDB server is now always started unless --GdbPort option is set to 0. If emulation needs to be started paused, --Debug flag should be used. Also pause the emulator before shutdown when --Debug is used to show last display. Support connecting to GDB via IPv4 or IPv6. (#1297)
fd374c04 Update CONTRIBUTING.md
ed7dff75 Update UI knowledge
d748f690 Update README.md
d4f1571f Update COMPATIBILITY.md
c4d1154c Update README.md
a14eb325 Update README.md
964bfe8c Update CONTRIBUTING.md
4aa6a013 Update CONTRIBUTING.md
3d1603f7 Update COMPATIBILITY.md
19ed97ed Update AI helpers
a1ce3594 Test overrides the same way an override project would do with both CPU and CfgCpu (#1248)
82ae4be4 Split AST builders
aad0f1c6 Some progress towards a stable base
89a7aa62 Some kind of disassembly syntax highlighting
705255dd Some performance optimizations plus keeping the listing sorted
5581ab84 Some polish and cleanup
15df0b5f Some fixes and refactorings
90164ac6 Small improvements to instruction decoding
35bf9f95 Skip the context menus of SelectableTextBlocks and use our own instead.
9840d9c3 Show block address in hex in DOS INT21H memory MODIFY/FREE
ae64b3a7 Several compatibility fixes (#1226)
cd109f0e Segmented address can change even if linear address is the same
af8e40d1 Replace old debugger with new one
3f823a77 Replace ItemRepeater with ListBox for simpler handling
1ea57e67 Replace Spans with Lists to ensure memory breakpoints are triggered all the times and behave correctly when a view crosses device boudaries.
2c84edd0 Rename discriminated node to selector node which is a better name. (#1137)
c6e41bae Remove premature phase-2 functionality
b67336b4 Remove broken scrolling mechanism
77cf7649 Remove and ignore AI guiding documentation
5930a788 Remove cross-disasm switching
0b3cb7d6 Remove unused package
be650e05 Register the int21h "set time" handler in order
7ebcfbec Refactor/startup (#1165)
b940f4e5 Refactor DosProcessManager by splitting out PSP tracking into its own class
ea4bad3b Proper(er) theme support for syntax highlighting assembly
3c0266d0 Pass the value of the use overrides option to cfgcpu instantiated function handlers. This makes overrides work out of the box with cfgcpu option enabled. Fix an edge case with breakpoints.
5125f573 Optimize node linking by not doing it all the time (#1231)
6bc4e339 Move the highlighting colors to disassembly resources too
fea62374 Merge remote-tracking branch 'origin/master' into feature/new_debugger
f99bdb20 Merge pull request #1132 from OpenRakis/feature/ast_and_disassembly
f715f044 Merge pull request #1081 from AlbertoMarnetto/update-seer-cfg-file
f6e441f9 Merge pull request #1245 from OpenRakis/datadump_for_cfgcpu
efaef82e Merge pull request #1115 from OpenRakis/feature/faster_cfgcpu_with_live_instruction
df54336b Merge pull request #1080 from OpenRakis/feature/callflowhandler
c5f7e1ab Merge remote-tracking branch 'upstream/master' into feature/new_debugger
b9fcc214 Merge pull request #1234 from OpenRakis/segmented_address_can_change_even_if_same_instruction
b62dad8e Merge remote-tracking branch 'upstream/master' into feature/new_debugger
ad608649 Merge pull request #1318 from OpenRakis/fix/minor_mouse_driver_fixes
a4051e2b Merge remote-tracking branch 'upstream/master' into feature/new_debugger
97842d89 Merge pull request #1249 from OpenRakis/expose_functioninforamtion_in_csharprehelper
8f9bd467 Merge pull request #1286 from codengine/fix/exe-loading-header-size
8f0ce7ab Merge pull request #1135 from JorisVanEijden/fix/debugger_stepping
8d3b24bc Merge pull request #1289 from OpenRakis/bugfix_no_span_from_memory
790eba7f Merge remote-tracking branch 'upstream/master' into feature/new_debugger
76ae8aee Merge branch 'master' into fix/debugger_stepping
72e94579 Merge pull request #1256 from OpenRakis/fix/avoid-the-noid
6c58e1b7 Merge pull request #1306 from OpenRakis/feature/interrupt_shadowing
6b19f907 Merge pull request #1116 from OpenRakis/feature/no_breakpoint_on_fields_read_from_memory
5d2fece9 Merge pull request #1238 from xorangekiller/fix/reserve_dos_memory_for_exe
5c75dea6 Merge pull request #1240 from codengine/fix-headless-params
582b2f15 Merge pull request #1333 from OpenRakis/bugfix/fix_floppy_dune
4ae14a62 Merge pull request #1138 from OpenRakis/feature/split_ast_builders
3f1ab056 Merge remote-tracking branch 'origin/master' into fix/debugger_stepping
39515d34 Merge pull request #1232 from OpenRakis/display_flags_value_in_debug_view
1e0c6257 Merge branch 'master' of https://github.com/OpenRakis/Spice86
1919b446 Merge pull request #1262 from codengine/feature/SHRD_instruction
16c24341 Merge pull request #1313 from OpenRakis/fix/xms_hookable_jmp_was_not_entirely_16bit
12015541 Merge remote-tracking branch 'origin/fix/debugger_stepping' into feature/new_debugger
109a3322 Merge pull request #1252 from OpenRakis/fix/code_override-option_for_cfgcpu
0ada33b8 Merge pull request #1239 from codengine/headless-avalonia
77e67f83 Making breakpoints in the gutter functional for the new debugger.
f5b6d3f2 Make CFG CPU Dump execution flow
ec09b894 Make CFG Nodes produce an Abstract Syntax Tree that can be visited to produce a disassembly like string (MASM format currently)
ab0d0060 Make the Go to CS:IP button work
807873ae Make scroll animation for debugger scrolling
6c3a4a30 Make more content selectable and fade out previously highlighted items.
8717a3aa Initial commit of rudimentary register view
04d1f9db Implemented some suggestions from PR comments.
4ffd9efa Implement the XADD instruction (#1195)
709df143 Ignore the Avalonia UI framework build tasks in Git
aa096794 Got the highlighting of the current instruction working
5b8760e6 Fix: DOS FindFirst / FindNext services (plus INT10H GetFunctionnalityInfo stub implemented) (#1216)
3dd636d7 Fix: Lost Eden SB PCM and SB Music support (#1099)
73e83a79 Fix/pcspeaker (#1198)
9a1b60cc Fix/lost eden music and sound (#1194)
3ee59f5a Fix/last minor validation errors on default values (#1136)
dcbce0c5 Fix/file access bug (#1201)
32641cb5 Fix/enviro kids german game (#1220)
f6692017 Fix/Prince of Persia and Shangai II and MI1 read but didn't react to keyboard (#1205)
d86d9489 Fix/1208 video memory issue (#1214)
f96b000c Fix CoPilot nitpick
e1fb8e33 Fix async/sync command mismatch
c6f47944 Fix highlighting foreground, for which transparent was not a good default :)
96026c39 Fix incorrectly assigned call numbers. (#1177)
34bd4ede Fix pause handler triggering while emulator is shutting down. This prevents some threads from stopping. (#1305)
0b55b69f Fix test386 for CfgCpu (#1233)
9b9aa280 Finally somewhat pleased with the scrolling
486d26ea Feature: XMS driver (real mode only) (#1110)
a0d90ad0 Feature/opl3 filters (Dune and Krondor FM Synth music sound better) (#1202)
0503019a Feature/improved debugger CfgGraph (#1293)
55c9d195 Feature/DOS IOCTL (#1188)
d3dacf29 Extract the Registers view from the disassembly view for re-usability
587e3e82 Expose generated Function Information in CSharp Override Helper. This makes less boilerplate in override code
ba002f83 Do not create breakpoints on fields that are already read from memory to detect self modifying code.
2d76a9ee Display Flags numeric content in debug view
4a7cef59 Determine whether a DOS executable is a COM or EXE file based on file content and not extension (#1257)
76ff6954 Debugger: Add basic indicator for conditional jumps
f5f5f8c0 Debugger scrolling now somewhat works a bit.
7fd53577 Clean up old code and fix formatting
8177d5a4 Cherry pick of Fix pause events
5fd534eb Call flow handler for CFG CPU
6828d6c9 Bugfixes for edge cases with overflowing instructions, background updates, special opcode decoding, etc.
86aa6a56 Allocate memory for EXE files that are loaded into memory
d741e901 Again slightly improved scrolling
325c6dd6 Added Monkey Island 1
be56f798 Add a field in all nodes to represent whether the node is aligned with the current state of the machine. This makes CfgCpu slightly faster.
adb9f08e Add function selection to the ModernDisassemblyView
9644c8a0 Add Seer config file
930d3b69 Add breakpoint commands to context menu
869b584f Add and remove some logging
78eb2c1c Add obsidian knowledge base to help AIs understand the requirements of the project.
48aecc23 Add date/time related interrupt handlers (#1212)
213ca2df Add experimental UI test project
0aae8d81 Add unit tests for DosMemoryManager and fix a small off-by-one bug
6c18632a AAD was clearing all the flags. Let's make it clear only the undocumented flags the machine tests expect. Fixes IF going to 0.
fa5bff62 1200 - Fix for writing the same character multiple times not incrementing the cursor position. (#1204)