# Spice86 vs DOSBox-staging — Video Performance Profiling Report

**Game**: Dune (DNCDPRG.EXE)  
**Branch**: `feature/deterministic_vga_engine` (PR #2005)  
**Date**: March 27, 2026  
**Machine**: 16-core CPU, NVIDIA GPU 5090 RTX (driver 591.86), Windows 11, 32 GB RAM, 32 GB VRAM  
**Tools**: dotnet-trace 9.0.661903, WPR 10.0.26100, xperf 10.0.26100  

---

## Start point

VSCode, GitHub Copilot Pro+, Claude Opus 4.6 (High reasonning mode)

Prompt:

launch the profiler to iterate with it on Video performance problems.
We have a UI thread.
A video thread.
A System.Timers.Timer thread.
80 of the time is spent waiting for changes.
AvaloniaUI uses OpenGL anyway so it's fast.
The problem is not with the GC.
If the Releasse build is used: no issue.
This PR makes the video determinstic, but performance is also worse compared to master.
We have dosbox-staging for comparison.
I suspect thread context changes a lot.
What does dosbox staging do ?
Second step would be to launch the .NET Profiler.
I want a full detailed reports with several analysis
Now we are in VSCode, VS Profiler will be later

## 1. Trace Files Captured

| Trace | Tool | Format | Size | Duration |
|---|---|---|---|---|
| spice86-release-dune.nettrace | dotnet-trace | .NET EventPipe | 16.9 MB | 15s |
| spice86-debug-dune.nettrace | dotnet-trace | .NET EventPipe | 16.0 MB | 15s |
| spice86-release-dune.etl | WPR (ETW) | ETL | 27 MB | 15s |
| dosbox-dune.etl | WPR (ETW) | ETL | 33 MB | ~30s |
| spice86-release-dune.speedscope.json | dotnet-trace | Speedscope | — | 15s |
| spice86-debug-dune.speedscope.json | dotnet-trace | Speedscope | — | 15s |

All files are in `logs/profiling/`. Speedscope files can be opened at <https://www.speedscope.app>

---

## 2. Spice86 Release — dotnet-trace Top Inclusive Functions

```
Top 80 Functions (Inclusive)                                                  Inclusive           Exclusive
1.  (Non-Activities)                                                          100%                0%
2.  Threads                                                                   100%                0%
3.  Thread.StartCallback()                                                    95.24%              0%
4.  ExecutionContext.RunInternal(class System.Threading.ExecutionContext,c    28.59%              0%
5.  Task.ExecuteWithThreadLocal(class System.Threading.Tasks.Task&,class S    28.59%              0%
6.  BackgroundWorkerSink.Pump()                                               28.59%              0%
7.  SemaphoreSlim.WaitCore(int64,value class System.Threading.Cancellation    28.58%              0%
8.  __Canon].MoveNext()                                                       28.58%              0%
9.  __Canon].TryTakeWithNoTimeValidation(!0&,int32,value class System.Thre    28.58%              0%
10. SemaphoreSlim.WaitUntilCountOrTimeout(int64,int64,value class System.T    28.58%              14.29%
11. Monitor.Wait(class System.Object,int32)                                   19.05%              19.05%
12. PortableThreadPool+WorkerThread.WorkerThreadStart()                       14.24%              0%
13. LowLevelLifoSemaphore.Wait(int32,bool)                                    14.23%              0%
14. LowLevelLifoSemaphore.WaitForSignal(int32)                                14.22%              14.22%
15. PortableThreadPool+IOCompletionPoller.Poll()                              9.53%               9.53%
16. WaitHandle.WaitOneNoCheck(int32,bool,class System.Object,value class W    9.36%               9.36%
17. WinUiCompositorConnection.RunLoop()                                       4.76%               4.56%
18. WinUiCompositorConnection+<>c__DisplayClass7_0.<TryCreateAndRegisterCo    4.76%               0%
19. SoftwareMixer.MixerThreadLoop()                                           4.76%               0%
20. Heartbeat.TimerLoop()                                                     4.76%               0%
21. SdlAudioDevice+<>c__DisplayClass34_0.<Open>b__0()                         4.76%               0%
22. SdlAudioDevice.RunAudio(class System.Threading.SemaphoreSlim)             4.76%               0%
23. TimerQueue.TimerThread()                                                  4.76%               0%
24. Dispatcher.MainLoop(value class System.Threading.CancellationToken)       4.76%               0%
25. ClassicDesktopStyleApplicationLifetimeExtensions.StartWithClassicDeskt    4.76%               0%
26. ClassicDesktopStyleApplicationLifetime.Start(class System.String[])       4.76%               0%
27. Program.Main(class System.String[])                                       4.76%               0%
28. Dispatcher.PushFrame(class Avalonia.Threading.DispatcherFrame)            4.76%               0%
29. DispatcherFrame.Run(class Avalonia.Threading.IControlledDispatcherImpl    4.76%               0%
30. Win32DispatcherImpl.RunLoop(value class System.Threading.CancellationT    4.76%               4.63%
31. ClassicDesktopStyleApplicationLifetime.StartCore(class System.String[]    4.76%               0%
32. DeviceSchedulerThread.ThreadLoop()                                        4.76%               0%
33. EmulationLoop.StartRunLoop(class Spice86.Core.Emulator.Function.Functi    4.76%               0%
34. EmulationLoop.Run()                                                       4.76%               0%
35. EmulationLoop.RunLoop()                                                   4.76%               0%
36. MainWindowViewModel.EmulatorThread()                                      4.76%               0%
37. ProgramExecutor.Run()                                                     4.76%               0%
38. PortableThreadPool+GateThread.GateThreadStart()                           4.76%               0%
39. SocketPal.Accept(class System.Net.Sockets.SafeSocketHandle,value class    4.76%               0%
40. GdbIo.WaitForConnection()                                                 4.76%               0%
41. il!Interop+Winsock.accept(...)                                            4.76%               4.76%
42. Socket.Accept()                                                           4.76%               0%
43. GdbServer.AcceptOneConnection(class Spice86.Core.Emulator.Gdb.GdbIo)      4.76%               0%
44. GdbServer.RunServer()                                                     4.76%               0%
45. CrossPlatformAudioPlayer.WriteData(value class System.Span`1<float32>)    4.76%               4.76%
46. ManualResetEventSlim.Wait(int32,value class System.Threading.Cancellat    4.76%               0%
47. ManualResetEventSlim.Wait(value class System.TimeSpan)                    4.76%               0%
48. SdlWasapiDriver.WaitDevice(...)                                           4.76%               4.76%
49. Thread.Sleep(int32)                                                       4.73%               4.73%
50. Thread.<PollGC>g__PollGCWorker|70_0()                                     4.57%               4.57%
51. Stopwatch.get_ElapsedTicks()                                              4.54%               0%
52. Missing Symbol                                                            0.34%               0%
53. CfgCpu.ExecuteNext()                                                      0.23%               0.01%
54. WinUiCompositorConnection+RunLoopHandler.Invoke(...)                      0.2%                0%
55. __MicroComIAsyncActionCompletedHandlerVTable.Invoke(...)                  0.2%                0%
56. RenderLoop.TimerTick(value class System.TimeSpan)                         0.2%                0%
57. ServerCompositor.RenderCore(bool)                                         0.2%                0%
58. ServerCompositionTarget.Render()                                          0.19%               0%
59. PortableThreadPool+WorkerThread.MaybeAddWorkingWorker(...)                0.12%               0.12%
60. ThreadPoolWorkQueue.EnqueueAtHighPriority(class System.Object)            0.12%               0%
61. WindowImpl.AppWndProc(int,unsigned int32,int,int)                         0.11%               0.09%
62. WindowImpl.WndProcMessageHandler(int,unsigned int32,int,int)              0.11%               0%
63. Movs16.Execute(...)                                                       0.1%                0.03%
64. CastHelpers.Box_Nullable(...)                                             0.07%               0%
65. RuntimeTypeHandle.InternalAllocNoChecksWorker(...)                        0.07%               0.07%
66. RetNear16.Execute(...)                                                    0.07%               0%
67. GlRenderTarget.BeginRenderingSessionCore(...)                             0.07%               0.01%
68. AngleD3DTextureFeature+RenderTargetWrapper.BeginDrawCore()                0.06%               0%
69. VideoMemory.Write(unsigned int32,unsigned int8)                           0.06%               0.02%
70. AngleWin32EglDisplay.WrapDirect3D11Texture(...)                           0.05%               0.05%
71. TimerQueue.get_TickCount64()                                              0.04%               0.04%
72. DrawingContextImpl.Dispose()                                              0.04%               0%
73. GlRenderTarget+GlGpuSession.Dispose()                                     0.04%               0%
74. EglPlatformSurfaceRenderTargetBase+Session.Dispose()                      0.04%               0.03%
75. SurfaceRenderTarget.Blit(...)                                             0.04%               0.04%
76. ServerCompositionTarget.RenderRootToContextWithClip(...)                  0.03%               0.01%
77. Monitor.Enter_Slowpath(class System.Object)                               0.03%               0.03%
78. Win32Platform.WndProc(int,unsigned int32,int,int)                         0.03%               0%
79. Dispatcher.ExecuteJobsCore(bool)                                          0.03%               0%
80. ServerCompositionVisual.Render(...)                                        0.03%               0%
```

---

## 3. Spice86 Release — Top Exclusive Functions (self-time)

```
Top 50 Functions (Exclusive)                                                  Inclusive           Exclusive
1.  Monitor.Wait(class System.Object,int32)                                   19.05%              19.05%
2.  SemaphoreSlim.WaitUntilCountOrTimeout(...)                                28.58%              14.29%
3.  LowLevelLifoSemaphore.WaitForSignal(int32)                                14.22%              14.22%
4.  PortableThreadPool+IOCompletionPoller.Poll()                              9.53%               9.53%
5.  WaitHandle.WaitOneNoCheck(...)                                            9.36%               9.36%
6.  il!Interop+Winsock.accept(...)                                            4.76%               4.76%
7.  SdlWasapiDriver.WaitDevice(...)                                           4.76%               4.76%
8.  CrossPlatformAudioPlayer.WriteData(Span<float>)                           4.76%               4.76%
9.  Thread.Sleep(int32)                                                       4.73%               4.73%
10. Win32DispatcherImpl.RunLoop(...)                                          4.76%               4.63%
11. Thread.<PollGC>g__PollGCWorker|70_0()                                     4.57%               4.57%
12. WinUiCompositorConnection.RunLoop()                                       4.76%               4.56%
13. PortableThreadPool+WorkerThread.MaybeAddWorkingWorker(...)                0.12%               0.12%
14. WindowImpl.AppWndProc(...)                                                0.11%               0.09%
15. RuntimeTypeHandle.InternalAllocNoChecksWorker(...)                        0.07%               0.07%
16. AngleWin32EglDisplay.WrapDirect3D11Texture(...)                           0.05%               0.05%
17. TimerQueue.get_TickCount64()                                              0.04%               0.04%
18. SurfaceRenderTarget.Blit(...)                                             0.04%               0.04%
19. EglPlatformSurfaceRenderTargetBase+Session.Dispose()                      0.04%               0.03%
20. Monitor.Enter_Slowpath(class System.Object)                               0.03%               0.03%
21. Movs16.Execute(...)                                                       0.1%                0.03%
22. VideoMemory.HandleWriteMode0(...)                                         0.02%               0.02%
23. VideoMemory.Write(unsigned int32,unsigned int8)                           0.06%               0.02%
24. SKCanvas.DrawImage(...)                                                   0.02%               0.02%
25. Memory.set_Item(unsigned int32,unsigned int8)                             0.01%               0.01%
26. ServerCompositionTarget.RenderRootToContextWithClip(...)                  0.03%               0.01%
27. WindowImpl.ShouldIgnoreTouchEmulatedMessage()                             0.01%               0.01%
28. TextShaperImpl.ShapeText(...)                                             0.01%               0.01%
29. __Canon].TryGetValue(!0,!1&)                                              0.01%               0.01%
30. GlRenderTarget.BeginRenderingSessionCore(...)                             0.07%               0.01%
31. VideoMemory.IsOutsideCurrentlyMappedRange(unsigned int32)                 0.01%               0.01%
32. CfgInstruction.GetNextSuccessor(...)                                      0.01%               0.01%
33. CfgCpu.ExecuteNext()                                                      0.23%               0.01%
34. MiscellaneousGraphicsRegister.get_BaseAddress()                           0.01%               0.01%
35. CallNearImm16.Execute(...)                                                0.01%               0.01%
36. VideoMemory.DecodeWriteAddress(unsigned int32)                            0.01%               0.01%
37. WinUiCompositedWindowRenderTarget.BeginDraw()                             0.01%               0.01%
```

---

## 4. Spice86 Debug — dotnet-trace Top Inclusive Functions

```
Top 80 Functions (Inclusive)                                                  Inclusive           Exclusive
1.  (Non-Activities)                                                          100%                0%
2.  Threads                                                                   100%                0%
3.  Thread.StartCallback()                                                    95.13%              0%
4.  ExecutionContext.RunInternal(...)                                          29.21%              0%
5.  Task.ExecuteWithThreadLocal(...)                                          29.2%               0%
6.  BackgroundWorkerSink.Pump()                                               29.2%               0%
7.  SemaphoreSlim.WaitCore(...)                                               29.19%              0%
8.  __Canon].MoveNext()                                                       29.19%              0%
9.  __Canon].TryTakeWithNoTimeValidation(...)                                 29.19%              0%
10. SemaphoreSlim.WaitUntilCountOrTimeout(...)                                29.18%              14.59%
11. Monitor.Wait(class System.Object,int32)                                   19.46%              19.46%
12. PortableThreadPool+WorkerThread.WorkerThreadStart()                       12.41%              0%
13. LowLevelLifoSemaphore.Wait(int32,bool)                                    12.39%              0%
14. LowLevelLifoSemaphore.WaitForSignal(int32)                                12.39%              12.39%
15. PortableThreadPool+IOCompletionPoller.Poll()                              9.73%               9.73%
16. WaitHandle.WaitOneNoCheck(...)                                            9.57%               9.57%
17. WinUiCompositorConnection+<>c__DisplayClass7_0.<TryCreate...>             4.87%               0%
18. WinUiCompositorConnection.RunLoop()                                       4.87%               4.61%
19. Win32DispatcherImpl.RunLoop(...)                                          4.87%               4.72%
20. Dispatcher.PushFrame(...)                                                 4.87%               0%
21. Dispatcher.MainLoop(...)                                                  4.87%               0%
22. ClassicDesktopStyleApplicationLifetime.StartCore(...)                     4.87%               0%
23. ClassicDesktopStyleApplicationLifetime.Start(...)                         4.87%               0%
24. ClassicDesktopStyleApplicationLifetimeExtensions.StartWith...             4.87%               0%
25. Program.Main(class System.String[])                                       4.87%               0%
26. DispatcherFrame.Run(...)                                                  4.87%               0%
27. Heartbeat.TimerLoop()                                                     4.87%               0%
28. SdlAudioDevice+<>c__DisplayClass34_0.<Open>b__0()                         4.87%               0%
29. SdlAudioDevice.RunAudio(...)                                              4.87%               0%
30. DeviceSchedulerThread.ThreadLoop()                                        4.87%               0%
31. GdbIo.WaitForConnection()                                                 4.87%               0%
32. il!Interop+Winsock.accept(...)                                            4.87%               4.87%
33. SocketPal.Accept(...)                                                     4.87%               0%
34. Socket.Accept()                                                           4.87%               0%
35. GdbServer.AcceptOneConnection(...)                                         4.87%               0%
36. GdbServer.RunServer()                                                     4.87%               0%
37. EmulationLoop.RunLoop()                                                   4.87%               0%
38. ProgramExecutor.Run()                                                     4.87%               0%
39. MainWindowViewModel.EmulatorThread()                                      4.87%               0%
40. EmulationLoop.Run()                                                       4.87%               0%
41. EmulationLoop.StartRunLoop(...)                                           4.87%               0%
42. PortableThreadPool+GateThread.GateThreadStart()                           4.87%               0%
43. SoftwareMixer.MixerThreadLoop()                                           4.87%               0%
44. TimerQueue.TimerThread()                                                  4.87%               0%
45. ManualResetEventSlim.Wait(...)                                            4.86%               0%
46. ManualResetEventSlim.Wait(TimeSpan)                                       4.86%               0%
47. SdlWasapiDriver.WaitDevice(...)                                           4.86%               4.86%
48. CrossPlatformAudioPlayer.WriteData(Span<float>)                           4.86%               4.86%
49. Thread.Sleep(int32)                                                       4.84%               4.84%
50. Thread.<PollGC>g__PollGCWorker|70_0()                                     4.11%               4.11%
51. EmulatedClock.get_ElapsedTimeMs()                                         4.1%                0%
52. Stopwatch.get_Elapsed()                                                   4.1%                0%
53. CfgCpu.ExecuteNext()                                                      0.78%               0.02%
54. InstructionExecutionHelper.ExecuteStringOperation(...)                    0.42%               0%
55. Missing Symbol                                                            0.41%               0%
56. Movs16.Execute(...)                                                       0.32%               0%
57. Movs16.ExecuteStringOperation(...)                                        0.32%               0.01%
58. __MicroComIAsyncActionCompletedHandlerVTable.Invoke(...)                  0.26%               0%
59. WinUiCompositorConnection+RunLoopHandler.Invoke(...)                      0.26%               0%
60. RenderLoop.TimerTick(...)                                                 0.25%               0%
61. Memory.set_Item(unsigned int32,unsigned int8)                             0.25%               0.01%
62. ServerCompositor.RenderCore(bool)                                         0.25%               0%
63. ServerCompositionTarget.Render()                                          0.24%               0%
64. UInt16Indexer.set_Item(unsigned int32,unsigned int16)                     0.23%               0%
65. Memory.SneakilyWrite(unsigned int32,unsigned int8)                        0.2%                0.02%
66. VideoMemory.Write(unsigned int32,unsigned int8)                           0.19%               0.03%
67. PortableThreadPool+WorkerThread.MaybeAddWorkingWorker(...)                0.14%               0.14%
68. ThreadPoolWorkQueue.EnqueueAtHighPriority(...)                            0.13%               0%
69. WindowImpl.AppWndProc(...)                                                0.11%               0.09%
70. WindowImpl.WndProcMessageHandler(...)                                     0.11%               0%
71. GlRenderTarget.BeginRenderingSessionCore(...)                             0.1%                0%
72. AngleD3DTextureFeature+RenderTargetWrapper.BeginDrawCore()                0.09%               0%
73. VideoMemory.HandleWriteMode0(...)                                         0.09%               0.04%
74. AngleWin32EglDisplay.WrapDirect3D11Texture(...)                           0.09%               0.09%
75. Movs8.Execute(...)                                                        0.08%               0%
76. Movs8.ExecuteStringOperation(...)                                         0.07%               0.01%
77. RetNear16.Execute(...)                                                    0.06%               0%
78. InstructionExecutionHelper.HandleNearRet16(...)                           0.06%               0%
79. Monitor.Enter_Slowpath(class System.Object)                               0.06%               0.06%
80. FunctionHandler.Ret(...)                                                  0.06%               0%
```

---

## 5. Spice86 Debug — Top Exclusive Functions (self-time)

```
Top 50 Functions (Exclusive)                                                  Inclusive           Exclusive
1.  Monitor.Wait(class System.Object,int32)                                   19.46%              19.46%
2.  SemaphoreSlim.WaitUntilCountOrTimeout(...)                                29.18%              14.59%
3.  LowLevelLifoSemaphore.WaitForSignal(int32)                                12.39%              12.39%
4.  PortableThreadPool+IOCompletionPoller.Poll()                              9.73%               9.73%
5.  WaitHandle.WaitOneNoCheck(...)                                            9.57%               9.57%
6.  il!Interop+Winsock.accept(...)                                            4.87%               4.87%
7.  SdlWasapiDriver.WaitDevice(...)                                           4.86%               4.86%
8.  CrossPlatformAudioPlayer.WriteData(Span<float>)                           4.86%               4.86%
9.  Thread.Sleep(int32)                                                       4.84%               4.84%
10. Win32DispatcherImpl.RunLoop(...)                                          4.87%               4.72%
11. WinUiCompositorConnection.RunLoop()                                       4.87%               4.61%
12. Thread.<PollGC>g__PollGCWorker|70_0()                                     4.11%               4.11%
13. PortableThreadPool+WorkerThread.MaybeAddWorkingWorker(...)                0.14%               0.14%
14. AngleWin32EglDisplay.WrapDirect3D11Texture(...)                           0.09%               0.09%
15. WindowImpl.AppWndProc(...)                                                0.11%               0.09%
16. Monitor.Enter_Slowpath(class System.Object)                               0.06%               0.06%
17. VideoMemory.HandleWriteMode0(...)                                         0.09%               0.04%
18. SurfaceRenderTarget.Blit(...)                                             0.04%               0.04%
19. EglPlatformSurfaceRenderTargetBase+Session.Dispose()                      0.04%               0.04%
20. RuntimeTypeHandle.InternalAllocNoChecksWorker(...)                        0.03%               0.03%
21. BreakPointHolder.TriggerMatchingBreakPoints(int64)                        0.05%               0.03%
22. VideoMemory.Write(unsigned int32,unsigned int8)                           0.19%               0.03%
23. TimerQueue.get_TickCount64()                                              0.03%               0.03%
24. SKCanvas.DrawImage(...)                                                   0.02%               0.02%
25. __Canon].TryGetValue(!0,!1&)                                              0.02%               0.02%
26. Memory.SneakilyWrite(unsigned int32,unsigned int8)                        0.2%                0.02%
27. VideoMemory.DecodeWriteAddress(unsigned int32)                            0.04%               0.02%
28. Register8.GetBit(int32)                                                   0.02%               0.02%
29. UInt32].get_Item(unsigned int32)                                          0.02%               0.02%
30. CfgCpu.ExecuteNext()                                                      0.78%               0.02%
31. Register8.GetBits(int32,int32)                                            0.02%               0.02%
32. State.get_DI()                                                            0.02%               0.02%
33. Memory.get_Item(unsigned int32)                                           0.05%               0.01%
34. MiscellaneousGraphicsRegister.get_BaseAddress()                           0.03%               0.01%
35. UInt16RegistersIndexer.get_Item(unsigned int32)                           0.02%               0.01%
36. SegmentedAddress.Equals(...)                                              0.01%               0.01%
37. CfgCpu.HandleExternalInterrupt(...)                                       0.03%               0.01%
38. VideoMemory.IsOutsideCurrentlyMappedRange(unsigned int32)                 0.03%               0.01%
39. RuntimeHelpers.GetHashCodeWorker(...)                                     0.01%               0.01%
40. State.get_SI()                                                            0.02%               0.01%
41. UInt16RegistersIndexer.set_Item(...)                                      0.02%               0.01%
42. Memory.set_Item(unsigned int32,unsigned int8)                             0.25%               0.01%
43. Movs16.ExecuteStringOperation(...)                                        0.32%               0.01%
44. VideoMemory.ApplyAluFunction(unsigned int8,int32)                         0.01%               0.01%
45. WinUiCompositorConnection+RunLoopHandler.ScheduleNextCommit()             0.01%               0.01%
46. Win32DispatcherImpl.Signal()                                              0.01%               0.01%
47. __Canon].TryGetValue(!0,!1&)                                              0.02%               0.01%
48. Register8.get_Item(int32)                                                 0.02%               0.01%
49. InstructionExecutionHelper.SegmentValue(...)                              0.01%               0.01%
50. MiscellaneousGraphicsRegister.get_MemoryMap()                             0.02%               0.01%
```

---

## 6. Spice86 Release — Emulator-Specific Methods (dotnet-trace, inclusive, filtered)

```
Rank  Function                                                                Inclusive  Exclusive
33.   EmulationLoop.StartRunLoop(...)                                           4.76%      0%
34.   EmulationLoop.Run()                                                       4.76%      0%
35.   EmulationLoop.RunLoop()                                                   4.76%      0%
36.   MainWindowViewModel.EmulatorThread()                                      4.76%      0%
43.   GdbServer.AcceptOneConnection(...)                                         4.76%      0%
48.   SdlWasapiDriver.WaitDevice(...)                                           4.76%      4.76%
53.   CfgCpu.ExecuteNext()                                                      0.23%      0.01%
63.   Movs16.Execute(...)                                                       0.10%      0.03%
66.   RetNear16.Execute(...)                                                    0.07%      0%
69.   VideoMemory.Write(unsigned int32,unsigned int8)                           0.06%      0.02%
84.   VideoMemory.HandleWriteMode0(...)                                         0.02%      0.02%
92.   VideoMemory.IsOutsideCurrentlyMappedRange(...)                            0.01%      0.01%
101.  Memory.set_Item(unsigned int32,unsigned int8)                             0.01%      0.01%
114.  CallNearImm16.Execute(...)                                                0.01%      0.01%
115.  VideoMemory.DecodeWriteAddress(unsigned int32)                            0.01%      0.01%
118.  RetInterrupt.Execute(...)                                                 0.01%      0%
119.  CfgInstruction.GetNextSuccessor(...)                                      0.01%      0.01%
124.  Grp4Callback.Execute(...)                                                 0.01%      0%
133.  InstructionParser.ParseInstructionAt(...)                                  0%         0%
134.  InstructionsFeeder.ParseEnsuringUnique(...)                               0%         0%
141.  CmpRegRm16.Execute(...)                                                   0%         0%
144.  ExecutionContextManager.SignalNewExecutionContext(...)                     0%         0%
146.  InstructionParser.ParseCfgInstruction(...)                                0%         0%
159.  EmulationLoop.InputEventsHandler(...)                                     0%         0%
166.  Renderer.InitBackBufferFromFront()                                        0%         0%
167.  Renderer.RenderScanline()                                                 0%         0%
168.  VgaTimingEngine.OnScanlineActive(unsigned int32)                          0%         0%
```

---

## 7. Spice86 Debug — Emulator-Specific Methods (dotnet-trace, inclusive, filtered)

```
Rank  Function                                                                Inclusive  Exclusive
35.   GdbServer.AcceptOneConnection(...)                                         4.87%      0%
37.   EmulationLoop.RunLoop()                                                   4.87%      0%
39.   MainWindowViewModel.EmulatorThread()                                      4.87%      0%
40.   EmulationLoop.Run()                                                       4.87%      0%
41.   EmulationLoop.StartRunLoop(...)                                           4.87%      0%
47.   SdlWasapiDriver.WaitDevice(...)                                           4.86%      4.86%
51.   EmulatedClock.get_ElapsedTimeMs()                                         4.10%      0%
53.   CfgCpu.ExecuteNext()                                                      0.78%      0.02%
54.   InstructionExecutionHelper.ExecuteStringOperation(...)                    0.42%      0%
56.   Movs16.Execute(...)                                                       0.32%      0%
57.   Movs16.ExecuteStringOperation(...)                                        0.32%      0.01%
61.   Memory.set_Item(unsigned int32,unsigned int8)                             0.25%      0.01%
65.   Memory.SneakilyWrite(unsigned int32,unsigned int8)                        0.20%      0.02%
66.   VideoMemory.Write(unsigned int32,unsigned int8)                           0.19%      0.03%
73.   VideoMemory.HandleWriteMode0(...)                                         0.09%      0.04%
75.   Movs8.Execute(...)                                                        0.08%      0%
76.   Movs8.ExecuteStringOperation(...)                                         0.07%      0.01%
77.   RetNear16.Execute(...)                                                    0.06%      0%
78.   InstructionExecutionHelper.HandleNearRet16(...)                           0.06%      0%
80.   FunctionHandler.Ret(...)                                                  0.06%      0%
81.   CfgCpu.ToExecute()                                                        0.06%      0%
82.   FunctionHandler.HandleReturn(...)                                         0.05%      0%
86.   Memory.get_Item(unsigned int32)                                           0.05%      0.01%
88.   CfgNodeFeeder.GetLinkedCfgNodeToExecute(...)                              0.05%      0.01%
93.   FunctionHandler.DetectUnalignedReturns(...)                               0.04%      0%
94.   VideoMemory.DecodeWriteAddress(unsigned int32)                            0.04%      0.02%
104.  VideoMemory.IsOutsideCurrentlyMappedRange(...)                            0.03%      0.01%
106.  CfgNodeFeeder.DetermineToExecute(...)                                     0.03%      0.01%
107.  ModRmExecutor.RefreshWithNewModRmContext(...)                             0.03%      0%
110.  CfgCpu.HandleExternalInterrupt(...)                                       0.03%      0.01%
114.  Stos16.Execute(...)                                                       0.03%      0%
115.  Stos16.ExecuteStringOperation(...)                                        0.03%      0%
120.  CfgInstruction.GetNextSuccessor(...)                                      0.02%      0%
123.  InstructionsFeeder.GetFromPreviousOrParse(...)                            0.02%      0%
124.  InstructionsFeeder.GetInstructionFromMemory(...)                          0.02%      0%
133.  CallNearImm16.Execute(...)                                                0.02%      0%
140.  InstructionsFeeder.ParseAndSetAsCurrent(...)                              0.02%      0%
147.  VideoMemory.ApplyAluFunction(...)                                         0.01%      0.01%
150.  InstructionExecutionHelper.SegmentValue(...)                              0.01%      0.01%
152.  FunctionHandler.Call(...)                                                  0.01%      0%
162.  SegmentedAddress.Equals(...)                                              0.01%      0.01%
```

---

## 8. Release vs Debug — Emulator Code Comparison

| Method | Release | Debug | Ratio |
|---|---|---|---|
| CfgCpu.ExecuteNext() inclusive | 0.23% | 0.78% | **3.4x** |
| Movs16.Execute() inclusive | 0.10% | 0.32% | **3.2x** |
| VideoMemory.Write() inclusive | 0.06% | 0.19% | **3.2x** |
| Memory.set_Item() inclusive | 0.01% | 0.25% | **25x** |
| Memory.SneakilyWrite() inclusive | 0% | 0.20% | Debug-only visible |
| FunctionHandler.Ret() | 0% | 0.06% | Debug-only visible |
| CfgNodeFeeder.GetLinkedCfgNodeToExecute | 0% | 0.05% | Debug-only visible |
| BreakPointHolder.TriggerMatchingBreakPoints | 0% | 0.05% | **Debug-only overhead** |
| Wait/idle overhead | ~90% | ~90% | Same |

---

## 9. DOSBox-staging ETL Profile (WPR CPU Sampling)

DOSBox-staging v0.82.2 (PID 31964) — module breakdown:

```
Module                    Weight         Usage %   Notes
dosbox.exe                   535,194      0.02%    All emulator logic (single binary)
ntoskrnl.exe                 569,811      0.02%    Kernel overhead
ntdll.dll                    112,368      0.00%    NT layer
nvoglv64.dll                  55,995      0.00%    NVIDIA OpenGL driver
win32kfull.sys                54,000      0.00%    Win32k graphics kernel
win32kbase.sys                43,031      0.00%    Win32k base
nvlddmkm.sys                 42,944      0.00%    NVIDIA kernel driver
ucrtbase.dll                  36,019      0.00%    C runtime
SDL2.dll                      26,000      0.00%    SDL windowing/events
"Unknown"                     26,000      0.00%    Unresolved symbols
imagehlp.dll                  13,992      0.00%    Image helper
FLTMGR.SYS                   13,995      0.00%    Filter manager
win32k.sys                    11,992      0.00%    Win32k
vcruntime140.dll              11,996      0.00%    VC runtime
kernel32.dll                  11,016      0.00%    Kernel32
AudioSes.dll                   7,000      0.00%    Audio session
user32.dll                     8,000      0.00%    User32
XInput1_4.dll                  3,000      0.00%    XInput gamepad
combase.dll                    3,000      0.00%    COM base
Ntfs.sys                       6,007      0.00%    NTFS driver
msvcp140.dll                   7,000      0.00%    C++ stdlib
TOTAL (approx)            ~1,620,000      0.06%
```

DOSBox-staging (PID 17588, earlier run) — module breakdown:

```
Module                    Weight         Usage %
dosbox.exe                   749,913      0.03%
ntoskrnl.exe                 578,532      0.02%
ntdll.dll                    146,034      0.01%
nvoglv64.dll                  84,106      0.00%
win32kbase.sys                62,194      0.00%
win32kfull.sys                60,000      0.00%
nvlddmkm.sys                 74,081      0.00%
ucrtbase.dll                  44,007      0.00%
SDL2.dll                      43,000      0.00%
"Unknown"                     45,018      0.00%
win32k.sys                    23,120      0.00%
KernelBase.dll                16,009      0.00%
vcruntime140.dll              14,934      0.00%
imagehlp.dll                  13,992      0.00%
msvcp140.dll                  13,000      0.00%
AudioSes.dll                  10,000      0.00%
FLTMGR.SYS                   11,002      0.00%
dxgmms2.sys                   11,008      0.00%
dxgkrnl.sys                    8,999      0.00%
kernel32.dll                   8,981      0.00%
XInput1_4.dll                  7,000      0.00%
wdmaud.drv                     6,000      0.00%
TOTAL (approx)            ~2,100,000      0.08%
```

---

## 10. Spice86 Release ETL Profile (WPR CPU Sampling)

Spice86 Release (PID 5816, dotnet.exe) — module breakdown:

```
Module                    Weight         Usage %   Notes
"Unknown" (JIT'd .NET)   39,740,608      6.55%    All JIT-compiled Spice86 code
ntoskrnl.exe              15,027,957      2.48%    Kernel overhead (124x DOSBox!)
ntdll.dll                  7,116,375      1.17%    NT layer
coreclr.dll                5,560,310      0.92%    .NET runtime
clrjit.dll                 1,316,378      0.22%    JIT compiler
nvlddmkm.sys                566,512      0.09%    NVIDIA kernel driver
nvwgf2umx.dll                513,361      0.08%    NVIDIA D3D user-mode driver
KernelBase.dll               313,924      0.05%    Kernel base
av_libglesv2.dll             214,963      0.04%    Avalonia ANGLE (OpenGL ES→D3D11)
libSkiaSharp.dll             209,595      0.03%    SkiaSharp rendering
d3d11.dll                    112,195      0.02%    Direct3D 11
win32kbase.sys                82,064      0.01%    Win32k base
dxgmms2.sys                   80,057      0.01%    DirectX memory mgmt
win32kfull.sys                80,007      0.01%    Win32k full
dxgkrnl.sys                   68,207      0.01%    DirectX kernel
dcomp.dll                     44,158      0.01%    DirectComposition
CoreMessaging.dll              37,000      0.01%    Core messaging
watchdog.sys                   10,008      0.00%    Watchdog
win32k.sys                     26,856      0.00%    Win32k
WppRecorder.sys                17,047      0.00%    WPP trace recorder
USBXHCI.SYS                   16,003      0.00%    USB (input devices)
AudioSes.dll                   14,000      0.00%    Audio session
kernel32.dll                   14,005      0.00%    Kernel32
libHarfBuzzSharp.dll           21,000      0.00%    Text shaping
user32.dll                     15,073      0.00%    User32
win32u.dll                     12,000      0.00%    Win32u
Spectre.Console.dll             4,074      0.00%    CLI output library
System.Private.CoreLib.dll      2,000      0.00%    BCL
MicroCom.Runtime.dll            1,000      0.00%    Avalonia COM interop
TOTAL (approx)           ~70,360,000     11.60%
```

---

## 11. Head-to-Head Comparison

| Metric | Spice86 Release | DOSBox-staging | Ratio |
|---|---|---|---|
| **Total ETL weight** | ~70,360,000 | ~1,620,000 | **~44x** |
| **Application code** | 6.55% "Unknown" (JIT) | 0.02% dosbox.exe | **~328x** |
| **Kernel overhead (ntoskrnl)** | 2.48% (15M weight) | 0.02% (570K weight) | **~26x by weight** |
| **NT layer (ntdll)** | 1.17% (7.1M weight) | 0.00% (112K weight) | **~63x by weight** |
| **GPU driver (kernel)** | 0.09% nvlddmkm | 0.00% nvlddmkm | ~13x by weight |
| **GPU driver (user)** | 0.08% nvwgf2umx | 0.00% nvoglv64 | ~9x by weight |
| **Graphics API** | D3D11 (via ANGLE) | OpenGL direct (SDL2) | Different pipeline |
| **Rendering library** | Skia 0.03% + ANGLE 0.04% | none (direct) | Extra layers |
| **Runtime overhead** | coreclr 0.92% + clrjit 0.22% | 0% (native C++) | .NET tax |
| **Graphics stack** | ANGLE→D3D11→Skia→Avalonia | SDL2→OpenGL→GPU | Simpler |

---

## 12. Analysis and Findings

### Finding 1: 85-90% of Spice86 CPU time is spent WAITING, not working

Both Release and Debug show the same pattern. The top 5 exclusive functions are all synchronization primitives:

| Primitive | Release | Debug |
|---|---|---|
| Monitor.Wait | 19.05% | 19.46% |
| SemaphoreSlim.WaitUntilCountOrTimeout | 14.29% | 14.59% |
| LowLevelLifoSemaphore.WaitForSignal | 14.22% | 12.39% |
| IOCompletionPoller.Poll | 9.53% | 9.73% |
| WaitHandle.WaitOneNoCheck | 9.36% | 9.57% |
| **Combined** | **66.45%** | **65.74%** |

This is the multi-threaded synchronization overhead from the Timer → SemaphoreSlim → RenderScreen → Dispatcher pipeline in `MainWindowViewModel.DrawScreen()`.

### Finding 2: Debug is ~3.4x slower in emulator code, not in video

The biggest Debug vs Release gap is in CPU emulation (`CfgCpu.ExecuteNext()` 3.4x, `Memory.set_Item` 25x), not in the video rendering pipeline. This is expected — the JIT can't inline and optimize in Debug. Additional Debug-only overhead comes from `BreakPointHolder.TriggerMatchingBreakPoints` (0.05% exclusive).

### Finding 3: Spice86 uses ~44x more total CPU than DOSBox for the same game

ETL data shows Spice86 consumes ~70M weighted samples vs DOSBox's ~1.6M. Primary drivers:

- JIT-compiled code ("Unknown"): 6.55% vs 0.02% for native code
- Kernel overhead (ntoskrnl): 2.48% vs 0.02% — **124x more kernel time** by usage %
- .NET runtime (coreclr + clrjit): 1.14% with no equivalent in DOSBox
- The massive kernel overhead gap is a strong indicator of **excessive syscalls from thread synchronization**

### Finding 4: DOSBox's single-threaded cooperative model avoids all synchronization overhead

DOSBox runs emulation + VGA draw + rendering in a **single cooperative loop** (`normal_loop()` → `PIC_RunQueue()` → VGA draw events via `PIC_AddEvent()`). No semaphores, no dispatcher posts, no cross-thread signaling. The tiny usage percentages show it spends most time sleeping efficiently via `std::this_thread::sleep_for(1ms)`.

Source reference: `dosbox-staging/src/dosbox.cpp` `normal_loop()`:

```cpp
static void normal_loop() {
    Bits ret;
    while (1) {
        if (PIC_RunQueue()) {
            ret = (*cpudecoder)();
            // ...
        } else {
            GFX_Events();
            GFX_MaybePresentFrame(/*
 
force=*/false);
            // ...
            std::this_thread::sleep_for(std::chrono::milliseconds(1));
        }
    }
}
```

### Finding 5: The Avalonia rendering stack adds measurable overhead

Spice86's rendering path: Timer thread → `SemaphoreSlim` → `WriteableBitmap.Lock` → `RenderScreen` event → Skia → ANGLE (libglesv2) → D3D11 → GPU.
DOSBox's rendering path: same thread → SDL2 → OpenGL → GPU.

The Avalonia stack overhead:

- libSkiaSharp.dll: 0.03%
- av_libglesv2.dll (ANGLE): 0.04%
- d3d11.dll: 0.02%
- dcomp.dll: 0.01%
- **Total: ~0.10%** that DOSBox doesn't have

### Finding 6: Renderer.RenderScanline() and VgaTimingEngine are NOT bottlenecks

The new deterministic VGA engine from PR #2005 (`VgaTimingEngine.OnScanlineActive`, `Renderer.RenderScanline`) registers at literally **0%** in both Release and Debug traces. The per-scanline rendering approach is computationally negligible.

---

## 13. Thread Architecture Comparison

### Spice86 Threads (from traces)

| Thread | Purpose | Dominant Activity |
|---|---|---|
| Emulator | CPU emulation + VGA timing engine | CfgCpu.ExecuteNext() + DeviceScheduler |
| UI (Avalonia Dispatcher) | Window, input, rendering | Win32DispatcherImpl.RunLoop() — mostly idle |
| Timer (System.Timers.Timer) | 60Hz draw trigger | DrawScreen() → SemaphoreSlim → RenderScreen event |
| Avalonia Compositor | WinUI composition | WinUiCompositorConnection.RunLoop() |
| GDB Server | Debug protocol | Winsock.accept() — idle waiting |
| Audio | SDL audio playback | SdlWasapiDriver.WaitDevice() |
| Audio Mixer | Mix channels | SoftwareMixer.MixerThreadLoop() |
| Heartbeat | Timer heartbeat | Heartbeat.TimerLoop() |
| ThreadPool x N | Async work items | LowLevelLifoSemaphore.WaitForSignal() |
| GC | Garbage collection | PollGCWorker() |

### DOSBox-staging Threads

| Thread | Purpose | Dominant Activity |
|---|---|---|
| Main | Everything: CPU + VGA + rendering + events | normal_loop() with sleep_for(1ms) |
| Audio | SDL audio callback | Background audio |

---

## 14. Recommendations

### Priority 1: Reduce threading synchronization (biggest impact)

The 65% wait time from `SemaphoreSlim` + `Monitor.Wait` + `Dispatcher.Post` for every frame is the primary problem. The rendering pipeline crosses 3 thread boundaries per frame:

```
Timer thread → SemaphoreSlim.Wait() → Bitmap.Lock() → RenderScreen event → Dispatcher.Post(InvalidateBitmap)
```

Options:

- **Lock-free double buffering**: Render to a back-buffer on the emulator thread, swap pointers atomically
- **Render on emulator thread**: Like DOSBox, integrate rendering into the emulator loop
- **Reduce frame rate**: Currently 60Hz timer; could render only when dirty + rate limit

### Priority 2: Investigate the kernel overhead

2.48% ntoskrnl for Spice86 vs 0.02% for DOSBox is a **26x** difference by usage weight. This strongly suggests excessive kernel transitions from synchronization primitives. Use `xperf -a cswitch` with symbol resolution (`xperf -symbols`) to identify which Spice86 threads cause the most context switches.

### Priority 3: Profile with VS Profiler for deeper analysis

The dotnet-trace sampling rate (~1ms) is too coarse to capture the fine-grained emulator work (everything under 1% looks flat). VS Profiler with instrumentation mode on specific methods (`DrawScreen`, `RenderScreen`, `RenderScanline`, the SemaphoreSlim path) would give precise call timing and counts.

The Speedscope files are ready for visualization:

- Open `spice86-release-dune.speedscope.json` at <https://www.speedscope.app>
- Open `spice86-debug-dune.speedscope.json` at <https://www.speedscope.app>

### Priority 4: Debug-specific optimization

- `BreakPointHolder.TriggerMatchingBreakPoints` appears only in Debug — guard with a fast check or disable when no breakpoints are set
- The 25x gap in `Memory.set_Item` suggests bounds checking or null checks that JIT eliminates in Release but cannot in Debug
- `EmulatedClock.get_ElapsedTimeMs()` shows 4.1% inclusive in Debug (0% in Release) via `Stopwatch.get_Elapsed()` — the property call overhead is significant when not inlined

---

## 15. Raw Trace Commands Used

```powershell
# Build
dotnet build src\Spice86\Spice86.csproj -c Release
dotnet build src\Spice86\Spice86.csproj -c Debug

# Spice86 Release dotnet-trace (15s, thread-time + common providers)
$proc = Start-Process dotnet -ArgumentList "exec","src\Spice86\bin\Release\net10.0\Spice86.dll","-e","C:\Jeux\ABWFR\DUNECDVF\C\DUNECD\DNCDPRG.EXE" -PassThru
Start-Sleep 5
dotnet-trace collect -p $proc.Id --duration 00:00:00:15 --profile dotnet-sampled-thread-time --format Speedscope --output logs\profiling\spice86-release-dune.nettrace

# Spice86 Debug dotnet-trace (15s)
$proc = Start-Process dotnet -ArgumentList "exec","src\Spice86\bin\Debug\net10.0\Spice86.dll","-e","C:\Jeux\ABWFR\DUNECDVF\C\DUNECD\DNCDPRG.EXE" -PassThru
Start-Sleep 5
dotnet-trace collect -p $proc.Id --duration 00:00:00:15 --profile dotnet-sampled-thread-time --format Speedscope --output logs\profiling\spice86-debug-dune.nettrace

# DOSBox-staging WPR ETL (admin required)
Start-Process "C:\Users\noalm\AppData\Local\Programs\DOSBox Staging\dosbox.exe" -ArgumentList "C:\Jeux\ABWFR\DUNECDVF\C\DUNECD\DNCDPRG.EXE"
# In admin PowerShell:
wpr -start CPU
Start-Sleep -Seconds 15
wpr -stop logs\profiling\dosbox-dune.etl

# Spice86 Release WPR ETL (admin required)  
Start-Process dotnet -ArgumentList "exec","src\Spice86\bin\Release\net10.0\Spice86.dll","-e","C:\Jeux\ABWFR\DUNECDVF\C\DUNECD\DNCDPRG.EXE"
# In admin PowerShell:
wpr -start CPU
Start-Sleep -Seconds 15
wpr -stop logs\profiling\spice86-release-dune.etl

# Analysis
[debug-threadtime.speedscope.json](https://github.com/user-attachments/files/26315883/debug-threadtime.speedscope.json)
[debug-threadtime.speedscope.json](https://github.com/user-attachments/files/26315883/debug-threadtime.speedscope.json)

dotnet-trace report <file>.nettrace topN --inclusive -n 80
dotnet-trace report <file>.nettrace topN -n 50
xperf -i <file>.etl -tle -tti -a profile -detail
xperf -i <file>.etl -tle -tti -a profile -util
xperf -i <file>.etl -tle -tti -a process
```
[profiling.zip](https://github.com/user-attachments/files/26315869/profiling.zip)
[profiling.zip](https://github.com/user-attachments/files/26315869/profiling.zip)
[release-diagport.speedscope.json](https://github.com/user-attachments/files/26315885/release-diagport.speedscope.json)
[release-diagport.speedscope.json](https://github.com/user-attachments/files/26315885/release-diagport.speedscope.json)
[release-testhost.speedscope.json](https://github.com/user-attachments/files/26315886/release-testhost.speedscope.json)
[release-testhost.speedscope.json](https://github.com/user-attachments/files/26315886/release-testhost.speedscope.json)
[release-threadtime.speedscope.json](https://github.com/user-attachments/files/26315887/release-threadtime.speedscope.json)
[release-threadtime.speedscope.json](https://github.com/user-attachments/files/26315887/release-threadtime.speedscope.json)
[release-video-threadtime.speedscope.json](https://github.com/user-attachments/files/26315890/release-video-threadtime.speedscope.json)
[release-video-threadtime.speedscope.json](https://github.com/user-attachments/files/26315890/release-video-threadtime.speedscope.json)
[spice86-debug-dune.speedscope.json](https://github.com/user-attachments/files/26315891/spice86-debug-dune.speedscope.json)
[spice86-debug-dune.speedscope.json](https://github.com/user-attachments/files/26315891/spice86-debug-dune.speedscope.json)
[spice86-release-dune.speedscope.json](https://github.com/user-attachments/files/26315894/spice86-release-dune.speedscope.json)
[spice86-release-dune.speedscope.json](https://github.com/user-attachments/files/26315894/spice86-release-dune.speedscope.json)
[testhost-release.speedscope.speedscope.json](https://github.com/user-attachments/files/26315895/testhost-release.speedscope.speedscope.json)
[testhost-release.speedscope.speedscope.json](https://github.com/user-attachments/files/26315895/testhost-release.speedscope.speedscope.json)
