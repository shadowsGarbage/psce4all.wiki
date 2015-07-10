#Standalone Debugger#

Debugger is a process attached to the emulator process using [Windows User Mode Debugging API](https://msdn.microsoft.com/en-us/library/windows/desktop/ms679288(v=vs.85).aspx). This API offers a safe way to suspend all the threads of the debugged process when doing single-stepping.

Debugging is only possible with interpreter-like mode.

We simulate a breakpoint:
* using a memory address to store and check if a debugger pause is demanded in the prolog of an instruction block.
* using **0xCC** (*int3*) just after a conditional jump to trigger a native breakpoint exception notifying the debugger.

When a breakpoint is hit, the emulator will be automatically suspended by the debugger to prevent from every emulator threads to mess up with the debugger.

So, how to debug emulator? let us suppose we have an option to run a debug server. The emulator will launch a debug server as a process. This process will attach to our emulator process and debug it.

##CONTINUE/PAUSE##

* Initially, the emulator is paused by the debugger.
* CONTINUE will resume emulation execution. 
* PAUSE will suspend emulation execution (each instruction block has a prolog to trigger a native breakpoint to pause the emulator).

##STEP INTO/OUT/OVER##

* STEP INTO will step an Allegrex instruction one after one.
* STEP OUT will resume execution until a return instruction is executed (**TODO**). 
* STEP OVER will step an Allegrex instruction unless a call instruction is met: the function called is executed without stepping (**TODO**).
 
