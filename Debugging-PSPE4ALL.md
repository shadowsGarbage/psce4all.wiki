#Standalone Debugger#

Debugger is a process in communication with the emulator.

Debugging is only possible with interpreter-like mode.

There are several possibilities to simulate a breakpoint:
* using **0xCC** (*int3*) or **0x90** (*nop*) as first byte of an *Allegrex* instruction block. The native breakpoint exception using *VEH* will notifies the debugger.
* using a similar method to [hot-patching](http://www.ragestorm.net/blogs/?p=17). We could put in prolog a call to breakpoint handler that notifies the debugger. 'mov esi,esi' will not be fine in 64-bit, so it should be replaced with **0x66 0x90** (*66 NOP/NOPW*). When activing a breakpoint, **0x66 0x90** will be replaced with **0xEB 0xXX** where *xx* is a negative byte to jump to the breakpoint prolog.

Debugger will notify the emulator to set/reset/toggle a breakpoint.

When a breakpoint is hit, we should also pause the emulator. One solution is [here](https://msdn.microsoft.com/en-us/library/windows/desktop/ms679288(v=vs.85).aspx) to prevent from every emulator threads to mess up with the debugger.

So, how to debug emulator? let us suppose we have an option to run a debug server. The emulator will launch a debug server as a process. This process will attach to our emulator process and debug it.

##START/STOP/PAUSE##

Right now, there is no such actions in the emulator side.

* START is done when *pspe4all.dll* is loaded and executed.
* STOP is done when *pspe4all.dll* is stopped and unloaded. 
* PAUSE is not implemented and it is not desirable at the moment.

With the debugger server:

* START: launching with the debug server pauses the emulator so a START is needed to resume emulator execution. 
* STOP: debug server tells the emulator to leave and detaches from the emulator processor.
* PAUSE: pauses the emulator process using DebugBreakProcess.  

Note that the GUI debugger can be done as a client connected to the debug server.

##STEP IN/OUT/OVER##

**TODO**
 
