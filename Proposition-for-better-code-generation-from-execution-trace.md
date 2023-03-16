# Current process
## How it is implemented
 - Spice86 registers and dumps:
   - RAM (with executable code)
   - Functions (with their segmented address)
   - Execution data:
     - jumps / calls / rets (from where to where)
     - unaligned rets (rets that did not return where you would expect due to stack manipulation)
     - self modifying code data (data about which instruction modified which executable area and with which value)
 - Then you load that into ghidra with the spice86-ghidra plugin and generate code. This proved to work extremely well with LOGO.exe and reasonably well with DUNE.

## What we do well
 - Generated code is not too bad to read thanks to ghidra function segmentation heuristics and JumpHander to transform function calls done via JMP to actual C# function calls
 - We handle some cases of self modifying code while still producing readable C#
 - We handle unaligned returns while keeping a high level C# function structure

## Limitations
 - Ghidra does not handle real mode code well, this means code discovery with segmented address does not work well and sometimes jumps destination is not correct (See https://github.com/NationalSecurityAgency/ghidra/issues/981).
   We fixed that by forcing destinations with emulator data and having some heuristics to tell what is CS value at a location based on the fuctions segmented addresses, but it does not handle all cases.
 - Self modifying code is handled by detecting which byte is modified and generating code from there.
   For example, in MOV AX, 1234, if the part 1234 is modified, we just translate that by using the value stored in ram at the address where the constant is instead.
   Since we only register byte values without context, we can't know in all cases what are the possible instructions. Programs that swap code in and out of memory, unpackers that erase their code with the code they unpack would be poorly supported.
 - Since we don't analyze the flow (ghidra does that for us), we can't do advanced analysis:
   - We don't transform jumps to if / while (resharper does it for us though).
   - We don't transform assembly tests to higher level constructs. Example if(ZF) instead of if(AX==0)
 - We don't handle instructions that jump in the middle of other instructions

# New process
Since we have an emulator observing the program beeing executed, we could generate perfect code by recording more advanced data on execution flow and by changing generation procedure.

## What we want to record
I propose to record execution flow as a [Control-flow graph (CFG)](https://en.wikipedia.org/wiki/Control-flow_graph).

This graph would be built by the emulator as it observes execution.

It would be able to represent self modifying code as branches in the graph.

Each node would represent an observed variant of an instruction.

Data we want to record for an instruction:
 - Its segmented address so that we know that code is self modifying if there is more than one instruction at an address
 - Instruction bytes so that we can convert it to C#
 - List of its possible successors (link to instructions that are executed just after it) so that we can generate control flow
 - The function it belongs to as registered by Spice86

There would be several roots to the graphs, one for each independent entry point:
 - One for the actual program entry point
 - One for each external interrupt handler that is called (timer, keyboard and so on)
 - We would create a new Recorder each time we detect a new handler beeing executed by the CPU for those interrupts

## How to record that without wrecking the performances
### Data structure to help the recording
```C#
class RawInstruction {
  // Address of the instruction. In case code rewrites itself, there are more than 1 instruction per address
  SegmentedAddress address
  // index in case there are more than 1 instruction per address
  int indexForAddress
  // bytes that were executed by CPU
  byte[] bytes
  // Possible next instructions for this instruction
  Map<SegmentedAddress, List<RawInstruction>> successors
  // Optimization, stores a combination of segmented address and index to quickly know if an address + index has been registered as successor for this instruction
  Set<long> successorKeys
  // function this instruction was executed with
  FunctionInformation function 
}

// One instance of this for each possible root (one for program entry point, and one for each actual hardware interrupt handler)
class ControlFlowRecorder {
  // the CFG graph, what we are interrested in. Initial node would be a dummy instruction (either a NOP or an other type than RawInstruction with an interface)
  RawInstruction root
  // to know where to attach new instruction at runtime (optimisation)
  RawInstruction previousInstruction
  // global state for the instructions
  InstructionsInMemory instructionsInMemory
  // to know what is the current function
  FunctionHandler functionHandler
  // To register and unregister breakpoints
  MemoryBus memory
}

// Only one instance of this for the whole run
class InstructionsInMemory {
  // size is 1024x1024, to know what is currently at an address (optimisation)
  RawInstruction[] currentInstructionForAddress
  // all the instructions that were encountered at address, to know when code was modified if the variant has been encountered before
  Map<SegmentedAddress, List<RawInstruction>> encounteredInstructionsForAddress
}
```

### Process
#### Overview
 - When the CPU finishes executing an instruction, it calls the appropriate ControlFlowRecorder to tell it:
   - The start segmented address of the instruction
   - The instruction length
 - The recorder job is to register the instruction in the graph with minimal overhead. For this it needs to determine:
   - If the instruction has ever been executed and needs a new node in the graph or not
   - If the instruction has been executed after the previous instruction. If not, recorder will need to attach it to the previous instruction successors.

#### Checking if the CPU executed something new or not
First the recorder checks in currentInstructionForAddress if there is something or not.
 - If there is an instruction, it takes it from here as currentInstruction
 - If there is nothing:
   - it checks in encounteredInstructionsForAddress if it can find an instruction for the executed bytes, if one is found, it takes it from here as currentInstruction
   - if not, it creates a new RawInstruction and registers it (process described later)
   - it sets the memory breakpoints for the bytes of the instruction (process described later)

#### Checking if the path taken is new or not
Then the recorder needs to know whether or not to attach currentInstruction to previousInstruction
 - It calculates a quick key composed of currentInstruction index and currentInstruction address as a long, and checks in previousInstruction.successorKeys if there is something or not.
 - If no result was found, it adds the instruction to previousInstruction.successors at the correct address

#### Finally
Then the records is done and sets currentInstruction to previousInstruction

#### How to create a new RawInstruction
 - Recorder instanciates a new RawInstruction from:
  - address is the address given by CPU
  - indexForAddress is the size of the list at address in encounteredInstructionsForAddress
  - bytes is an array of bytes from instruction bounds given by CPU
  - function is the current function given by functionHandler
 - Recorder adds the instruction to encounteredInstructionsForAddress
 - Recorder sets the memory breakpoints for the bytes of the instruction

#### How to register instruction for self modifying code detection
 - Recorder sets Write breakpoints for each byte of the instruction in memory. Breakpoint will do the following things when activated:
  - Delete all the breakpoints for the space occupied by the instruction
  - Set currentInstructionForAddress[instruction.address] to null. Since instruction is modified we consider it as not encountered until CPU executes it.

### Gaps
How to handle an instruction beeing accessed by different CS:IP combinations?
 - Do we consider each CS:IP as separate nodes in the graph? Potientially could lead to lot of duplication
 - Do we compute CS in generated code or at least set it at the beginning of each function?
 - Do we do like current generator where there are different CS variables to use and they are used appropriately?

## Storing and loading the CFGs to disk
In order to support multiple sessions, we need to be able to dump and reload the CFGs to disk so that next time the user loads a program, the paths that have been explored do not have to be explored again.

### Storing
Several choices possible here, SQL DB, Graph DB, human readable Json files

### Loading
When we load from disk:
 - We fill encounteredInstructionsForAddress so that recording can work as before
 - We set root and currentInstruction as it is in disk
 - Nothing else is needed. If CPU modifies code it will be detected at execution time when trying to attach the new instruction to the graph.

## Code generation from the CFG
Code generation would happen when data dump occurs. There are several steps to go from the CFG to actual C# files