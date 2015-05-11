I continued to work with some tricks with fixed addresses on PSPE4ALL and especially about the dynamic recompiler.

```
#if 0 // 1 for WIN8, 0 for WIN7
#define DCACHE_MEMORY_ADDRESS 0x000000007FFF0000ULL
#define ICACHE_MEMORY_ADDRESS 0x0000000000000000ULL
#define JITASM_MEMORY_ADDRESS 0x0000000000040000ULL
#else
#define DCACHE_MEMORY_ADDRESS 0x000000007FFF0000ULL
#define ICACHE_MEMORY_ADDRESS 0x000000008FFF0000ULL
#define JITASM_MEMORY_ADDRESS 0x000000009FFF0000ULL
#endif
```
Note that WIN7 configuration works for WIN8 too.

- DCACHE is for mapping the psp memory as a data cache (read/write data and fetching instruction opcode when recompiling). 
- ICACHE is for mapping the 32-bit pointer of a native function recompiled at a psp address used as an index in this map. A simple virtual array of 32-bit element. Not a std::map or std::hashmap.
- JITASM is for allocating code blocks with only valid 32-bit pointers using "::RtlCreateHeap(HEAP_CREATE_ENABLE_EXECUTE|HEAP_CREATE_ALIGN_16, jitasm_base, jitasm_size, 0, NULL, NULL))".

To test, I used "minifire" demo:
```
bytes: 392
08900050: 27BDF620  addiu           $sp, $sp, 0xFFFFF620             
08900054: 03A02021  addu            $a0, $sp, $zr                    
08900058: 00082FCC  syscall         0x000020BF (srand)                    
0890005C: 3C1108A0  lui             $s1, 0x000008A0                  
08900060: 3C1208B0  lui             $s2, 0x000008B0                  
08900064: 3C104400  lui             $s0, 0x00004400                  
08900068: 00002021  addu            $a0, $zr, $zr                    
0890006C: 240501E0  addiu           $a1, $zr, 0x000001E0             
08900070: 24060110  addiu           $a2, $zr, 0x00000110             
08900074: 00084E8C  syscall         0x0000213A (sceSetDisplayMode)                    
08900078: 02201021  addu            $v0, $s1, $zr                    
0890007C: 3408B600  ori             $t0, $zr, 0x0000B600             
08900080: A0400000  sb              $zr, 0x00000000($v0)             
08900084: 2508FFFF  addiu           $t0, $t0, 0xFFFFFFFF             
08900088: 0501FFFD  bgez            $t0, 0x08900080                  
0890008C: 24420001  addiu           $v0, $v0, 0x00000001             
08900090: 3634B400  ori             $s4, $s1, 0x0000B400             
08900094: 269301FF  addiu           $s3, $s4, 0x000001FF             
08900098: 03A02021  addu            $a0, $sp, $zr                    
0890009C: 0008300C  syscall         0x000020C0 (rand)                    
089000A0: 26940001  addiu           $s4, $s4, 0x00000001             
089000A4: 0293182B  sltu            $v1, $s4, $s3                    
089000A8: 1460FFFB  bne             $v1, $zr, 0x08900098             
089000AC: A2820000  sb              $v0, 0x00000000($s4)             
089000B0: 241501FE  addiu           $s5, $zr, 0x000001FE             
089000B4: 03A02021  addu            $a0, $sp, $zr                    
089000B8: 0008300C  syscall         0x000020C0 (rand)                    
089000BC: 24030059  addiu           $v1, $zr, 0x00000059             
089000C0: 14600002  bne             $v1, $zr, 0x089000CC             
089000C4: 0043001B  divu            $v0, $v1                         
089000C8: 0007000D  break                                            
089000CC: 00001012  mflo            $v0                                 
089000D0: 00001810  mfhi            $v1                                 
089000D4: 24630001  addiu           $v1, $v1, 0x00000001             
089000D8: 00031A40  sll             $v1, $v1, 9                      
089000DC: 0071A020  add             $s4, $v1, $s1                    
089000E0: 00551024  and             $v0, $v0, $s5                    
089000E4: 24420001  addiu           $v0, $v0, 0x00000001             
089000E8: 0282A020  add             $s4, $s4, $v0                    
089000EC: A2950000  sb              $s5, 0x00000000($s4)             
089000F0: 24080059  addiu           $t0, $zr, 0x00000059             
089000F4: 3629B200  ori             $t1, $s1, 0x0000B200             
089000F8: 364BB200  ori             $t3, $s2, 0x0000B200             
089000FC: 252A01FE  addiu           $t2, $t1, 0x000001FE             
08900100: 91240200  lbu             $a0, 0x00000200($t1)             
08900104: 91250201  lbu             $a1, 0x00000201($t1)             
08900108: 00852021  addu            $a0, $a0, $a1                    
0890010C: 91250202  lbu             $a1, 0x00000202($t1)             
08900110: 00852021  addu            $a0, $a0, $a1                    
08900114: 91250001  lbu             $a1, 0x00000001($t1)             
08900118: 00852021  addu            $a0, $a0, $a1                    
0890011C: 00042082  srl             $a0, $a0, 2                      
08900120: 5C800001  bgtzl           $a0, 0x08900128                  
08900124: 2484FFFF  addiu           $a0, $a0, 0xFFFFFFFF             
08900128: A1640001  sb              $a0, 0x00000001($t3)             
0890012C: 25290001  addiu           $t1, $t1, 0x00000001             
08900130: 012A102B  sltu            $v0, $t1, $t2                    
08900134: 1440FFF2  bne             $v0, $zr, 0x08900100             
08900138: 256B0001  addiu           $t3, $t3, 0x00000001             
0890013C: 2508FFFF  addiu           $t0, $t0, 0xFFFFFFFF             
08900140: 256BFC02  addiu           $t3, $t3, 0xFFFFFC02             
08900144: 1D00FFED  bgtz            $t0, 0x089000FC                  
08900148: 2529FC02  addiu           $t1, $t1, 0xFFFFFC02             
0890014C: 3C080010  lui             $t0, 0x00000010                  
08900150: 02088026  xor             $s0, $s0, $t0                    
08900154: 02001021  addu            $v0, $s0, $zr                    
08900158: 00004021  addu            $t0, $zr, $zr                    
0890015C: 02405021  addu            $t2, $s2, $zr                    
08900160: 02002021  addu            $a0, $s0, $zr                    
08900164: 254B0200  addiu           $t3, $t2, 0x00000200             
08900168: 91420000  lbu             $v0, 0x00000000($t2)             
0890016C: AC820000  sw              $v0, 0x00000000($a0)             
08900170: AC820800  sw              $v0, 0x00000800($a0)             
08900174: AC821000  sw              $v0, 0x00001000($a0)             
08900178: 254A0001  addiu           $t2, $t2, 0x00000001             
0890017C: 014B182B  sltu            $v1, $t2, $t3                    
08900180: 1460FFF9  bne             $v1, $zr, 0x08900168             
08900184: 24840004  addiu           $a0, $a0, 0x00000004             
08900188: 25080001  addiu           $t0, $t0, 0x00000001             
0890018C: 2D02005A  sltiu           $v0, $t0, 0x0000005A             
08900190: 1440FFF4  bne             $v0, $zr, 0x08900164             
08900194: 24841000  addiu           $a0, $a0, 0x00001000             
08900198: 27A409D0  addiu           $a0, $sp, 0x000009D0             
0890019C: 24050001  addiu           $a1, $zr, 0x00000001             
089001A0: 0008540C  syscall         0x00002150 (sceCtrlPeekBufferPositive)                    
089001A4: 8FA809D4  lw              $t0, 0x000009D4($sp)             
089001A8: 55000001  bnel            $t0, $zr, 0x089001B0             
089001AC: 00083ACC  syscall         0x000020EB (sceKernelExitGame)                    
089001B0: 000851CC  syscall         0x00002147 (sceDisplayWaitVblankStart)                    
089001B4: 02002021  addu            $a0, $s0, $zr                    
089001B8: 24050200  addiu           $a1, $zr, 0x00000200             
089001BC: 24060003  addiu           $a2, $zr, 0x00000003             
089001C0: 24070001  addiu           $a3, $zr, 0x00000001             
089001C4: 00084FCC  syscall         0x0000213F (sceDisplaySetFrameBuf)                    
089001C8: 02204021  addu            $t0, $s1, $zr                    
089001CC: 02408821  addu            $s1, $s2, $zr                    
089001D0: 0A240024  j               0x08900090                       
089001D4: 01009021  addu            $s2, $t0, $zr                    
```
The cpu thread calls a start function assembled with jitasm so the code can be under 4GB:
```
    push(rbp);
    mov(rbp, rsp);
    push(rbx);
    push(rsi);
    push(rdi);
    push(r12);
    push(r13);
    push(r14);
    push(r15);

    mov(rsi, rcx); // permanent register rsi = cpu context (mostly for accessing Allegrex registers)
    lea(rdi, qword_rip_ptr["syscall"]); // permanent register rdi = 32-bit address to call "syscall"
    lea(r15, qword_rip_ptr["recompile"]); // temporary register r15 = 32-bit address to call "recompile"

    // All entries in ICACHE scratch RAM points upon "recompile" function.
    // Only for user segment as we never execute kernel code.
    mov(edx, u32(ICACHE_MEMORY_ADDRESS+0x00010000));
    mov(eax, 0x00004000);
    L("loop_0");
    sub(eax, 4);
    mov(dword_ptr[rdx+rax][0x00000000], r15d); // user segment, cache
    mov(dword_ptr[rdx+rax][0x40000000], r15d); // user segment, no cache 
    jnz("loop_0");

    // All entries in ICACHE main RAM points upon "recompile" function.
    // Only for user segment as we never execute kernel code.
    mov(edx, u32(ICACHE_MEMORY_ADDRESS+0x08000000));
    mov(eax, 0x04000000);
    L("loop_1");
    sub(eax, 4);
    mov(dword_ptr[rdx+rax][0x00000000], r15d);
    mov(dword_ptr[rdx+rax][0x40000000], r15d);
    jnz("loop_1");

    // recompile the function at entry address of the minifire demo 
    mov(edx, u32(entry+ICACHE_MEMORY_ADDRESS));
    jmp(r15);

    align(4);
    L("recompile"); // 32-bit address of "recompile" fillable into ICACHE.
    mov(rcx, rsi);
    sub(rsp, 16);
    call(qword_rip_ptr["doRecompile"]); // recompile a code block at edx = address + ICACHE_MEMORY_ADDRESS
    add(rsp, 16);
    jmp(rax); // then execute the newly recompiled code

    // To alleviate the exit case of syscall, we do here
    // so the emitter just need to emit only two instructions:
    //    mov edx, syscall_code
    //    call rdi ---> call "syscall"
    align(4);
    L("syscall");
    mov(rcx, rsi);
    sub(rsp, 16);
    // All the external events are done inside the following function.
    // PSP thread switching are done through Fibers/UMS threads
    // so it safe to use instruction 'call' here
    call(qword_rip_ptr["doSyscall"]);
    add(rsp, 16);
    test(eax, eax); // exit case: if 0 we want to leave the emulator
    pop(rax);
    jz("exit");
    jmp(rax); // return to caller

    L("exit");
    pop(r15);
    pop(r14);
    pop(r13);
    pop(r12);
    pop(rdi);
    pop(rsi);
    pop(rbx);
    pop(rbp);
    ret();

    align(3);
    L("doRecompile");
    dq((intptr_t)(METHOD.recompile = &Context::Recompile, METHOD).pointer);
    L("doSyscall");
    dq((intptr_t)(METHOD.syscall = &Context::Syscall, METHOD).pointer);
```
As a result:
```
jitasm:  A3FB0720 - 184
0x00000000A3FB0720( 1):                               55 push             rbp 
0x00000000A3FB0721( 3):                           EC8B48 mov              rbp, rsp 
0x00000000A3FB0724( 1):                               53 push             rbx 
0x00000000A3FB0725( 1):                               56 push             rsi 
0x00000000A3FB0726( 1):                               57 push             rdi 
0x00000000A3FB0727( 2):                             5441 push             r12 
0x00000000A3FB0729( 2):                             5541 push             r13 
0x00000000A3FB072B( 2):                             5641 push             r14 
0x00000000A3FB072D( 2):                             5741 push             r15 
0x00000000A3FB072F( 3):                           F18B48 mov              rsi, rcx 
0x00000000A3FB0732( 7):                   000000673D8D48 lea              rdi, qword ptr [rip + 0x67] 
0x00000000A3FB0739( 7):                   000000403D8D4C lea              r15, qword ptr [rip + 0x40] 
0x00000000A3FB0740( 5):                       90000000BA mov              edx, 0x90000000 
0x00000000A3FB0745( 5):                       00004000B8 mov              eax, 0x4000 
0x00000000A3FB074A( 3):                           04E883 sub              eax, 4 
0x00000000A3FB074D( 4):                         103C8944 mov              dword ptr [rax + rdx], r15d 
0x00000000A3FB0751( 8):                 4000000010BC8944 mov              dword ptr [rax + rdx + 0x40000000], r15d 
0x00000000A3FB0759( 2):                             EF75 jne              0xa3fb074a 
0x00000000A3FB075B( 5):                       97FF0000BA mov              edx, 0x97ff0000 
0x00000000A3FB0760( 5):                       04000000B8 mov              eax, 0x4000000 
0x00000000A3FB0765( 3):                           04E883 sub              eax, 4 
0x00000000A3FB0768( 4):                         103C8944 mov              dword ptr [rax + rdx], r15d 
0x00000000A3FB076C( 8):                 4000000010BC8944 mov              dword ptr [rax + rdx + 0x40000000], r15d 
0x00000000A3FB0774( 2):                             EF75 jne              0xa3fb0765 
0x00000000A3FB0776( 5):                       988F0050BA mov              edx, 0x988f0050 
0x00000000A3FB077B( 3):                           E7FF41 jmp              r15 
0x00000000A3FB077E( 2):                             9066 nop               
0x00000000A3FB0780( 3):                           CE8B48 mov              rcx, rsi 
0x00000000A3FB0783( 4):                         10EC8348 sub              rsp, 0x10 
0x00000000A3FB0787( 6):                     0000003B15FF call             qword ptr [rip + 0x3b] // call Context::Recompile
0x00000000A3FB078D( 4):                         10C48348 add              rsp, 0x10 
0x00000000A3FB0791( 2):                             E0FF jmp              rax 
0x00000000A3FB0793(13):       0000000000841F0F2E66666666 nop              word ptr cs:[rax + rax] 
0x00000000A3FB07A0( 3):                           CE8B48 mov              rcx, rsi 
0x00000000A3FB07A3( 4):                         10EC8348 sub              rsp, 0x10 
0x00000000A3FB07A7( 6):                     0000002315FF call             qword ptr [rip + 0x23] // call Contex::Syscall
0x00000000A3FB07AD( 4):                         10C48348 add              rsp, 0x10 
0x00000000A3FB07B1( 2):                             C085 test             eax, eax 
0x00000000A3FB07B3( 1):                               58 pop              rax 
0x00000000A3FB07B4( 2):                             0274 je               0xa3fb07b8 
0x00000000A3FB07B6( 2):                             E0FF jmp              rax 
0x00000000A3FB07B8( 2):                             5F41 pop              r15 
0x00000000A3FB07BA( 2):                             5E41 pop              r14 
0x00000000A3FB07BC( 2):                             5D41 pop              r13 
0x00000000A3FB07BE( 2):                             5C41 pop              r12 
0x00000000A3FB07C0( 1):                               5F pop              rdi 
0x00000000A3FB07C1( 1):                               5E pop              rsi 
0x00000000A3FB07C2( 1):                               5B pop              rbx 
0x00000000A3FB07C3( 1):                               5D pop              rbp 
0x00000000A3FB07C4( 1):                               C3 ret               
0x00000000A3FB07C8( 2):                             9066 nop               
0x00000000A3FB07D0( 8):                 xxxxxxxxxxxxxxxx DQ               &Context::Recompile               
0x00000000A3FB07D8( 1):                 xxxxxxxxxxxxxxxx DQ               &Context::Syscall               
```

Now, I have two modes for recompilation:

* "semi-static" recompilation: code block is a full graph of basic blocks. The only way to exit a code block is through indirect call/jump. Minifire demo happens to be recompiled in one code block which makes it look as if a static recompilation were done.

* recompilation per instruction: a code block per Allegrex instruction with an average size of 16 bytes. Easier to catch where recompilation goes havoc.

 The key is how I handle the jump to the next instruction when direct:
```
mov              edx, (npc+ICACHE_MEMORY_ADDRESS) 
mov              eax, dword ptr [rdx] 
jmp              rax // two possibilities: 1) call to recompiler 2) call the already recompiled instruction
```
and when indirect:
```
mov              edx, ICACHE_MEMORY_ADDRESS
add              rdx, rax // eax = target pc from JR/JALR
mov              eax, dword ptr [rdx] 
jmp              rax // two possibilities: 1) call to recompiler 2) call the already recompiled instruction
```

In interpreter mode, I had an average of 5 ms to draw a frame.
In "semi-static" recompilation, I had an average of 1 ms to draw a frame.
In recompilation per instruction, I had an average of 1.2 ms to draw a frame (however, because npc is always a constant here, it may not be significant for general purpose since minifire demo has no indirect jump/call).

Note that I'm not making register allocation (a work I will do in the optimizer later).

In "semi-static" recompilation, with optimizer off, I had a code block of 763 bytes, which is a little lesser than twice the count of original instructions:
```
jitasm:  A3FB07F0 - 763
0x00000000A3FB07F0( 7):                   FFFFF620744681 add              dword ptr [rsi + 0x74], 0xfffff620 
0x00000000A3FB07F7( 3):                           74468B mov              eax, dword ptr [rsi + 0x74] 
0x00000000A3FB07FA( 3):                           104689 mov              dword ptr [rsi + 0x10], eax 
0x00000000A3FB07FD( 5):                       000020BFBA mov              edx, 0x20bf 
0x00000000A3FB0802( 2):                             D7FF call             rdi 
0x00000000A3FB0804( 7):                   08A000004446C7 mov              dword ptr [rsi + 0x44], 0x8a00000 
0x00000000A3FB080B( 7):                   08B000004846C7 mov              dword ptr [rsi + 0x48], 0x8b00000 
0x00000000A3FB0812( 7):                   440000004046C7 mov              dword ptr [rsi + 0x40], 0x44000000 
0x00000000A3FB0819( 7):                   000000001046C7 mov              dword ptr [rsi + 0x10], 0 
0x00000000A3FB0820( 7):                   000001E01446C7 mov              dword ptr [rsi + 0x14], 0x1e0 
0x00000000A3FB0827( 7):                   000001101846C7 mov              dword ptr [rsi + 0x18], 0x110 
0x00000000A3FB082E( 5):                       0000213ABA mov              edx, 0x213a 
0x00000000A3FB0833( 2):                             D7FF call             rdi 
0x00000000A3FB0835( 3):                           44468B mov              eax, dword ptr [rsi + 0x44] 
0x00000000A3FB0838( 3):                           084689 mov              dword ptr [rsi + 8], eax 
0x00000000A3FB083B( 7):                   0000B6002046C7 mov              dword ptr [rsi + 0x20], 0xb600 
0x00000000A3FB0842( 3):                           08568B mov              edx, dword ptr [rsi + 8] 
0x00000000A3FB0845( 7):                   007FFF000082C6 mov              byte ptr [rdx + 0x7fff0000], 0 
0x00000000A3FB084C( 4):                         FF204683 add              dword ptr [rsi + 0x20], -1 
0x00000000A3FB0850( 3):                           206E8B mov              ebp, dword ptr [rsi + 0x20] 
0x00000000A3FB0853( 4):                         01084683 add              dword ptr [rsi + 8], 1 
0x00000000A3FB0857( 3):                           00FD83 cmp              ebp, 0 
0x00000000A3FB085A( 2):                             E67D jge              0xa3fb0842 
0x00000000A3FB085C( 3):                           44468B mov              eax, dword ptr [rsi + 0x44] 
0x00000000A3FB085F( 5):                       0000B4000D or               eax, 0xb400 
0x00000000A3FB0864( 3):                           504689 mov              dword ptr [rsi + 0x50], eax 
0x00000000A3FB0867( 3):                           50468B mov              eax, dword ptr [rsi + 0x50] 
0x00000000A3FB086A( 5):                       000001FF05 add              eax, 0x1ff 
0x00000000A3FB086F( 3):                           4C4689 mov              dword ptr [rsi + 0x4c], eax 
0x00000000A3FB0872( 3):                           74468B mov              eax, dword ptr [rsi + 0x74] 
0x00000000A3FB0875( 3):                           104689 mov              dword ptr [rsi + 0x10], eax 
0x00000000A3FB0878( 5):                       000020C0BA mov              edx, 0x20c0 
0x00000000A3FB087D( 2):                             D7FF call             rdi 
0x00000000A3FB087F( 4):                         01504683 add              dword ptr [rsi + 0x50], 1 
0x00000000A3FB0883( 3):                           50468B mov              eax, dword ptr [rsi + 0x50] 
0x00000000A3FB0886( 3):                           4C462B sub              eax, dword ptr [rsi + 0x4c] 
0x00000000A3FB0889( 3):                           1FE8C1 shr              eax, 0x1f 
0x00000000A3FB088C( 3):                           0C4689 mov              dword ptr [rsi + 0xc], eax 
0x00000000A3FB088F( 3):                           0C6E8B mov              ebp, dword ptr [rsi + 0xc] 
0x00000000A3FB0892( 3):                           50568B mov              edx, dword ptr [rsi + 0x50] 
0x00000000A3FB0895( 3):                           08468B mov              eax, dword ptr [rsi + 8] 
0x00000000A3FB0898( 6):                     7FFF00008288 mov              byte ptr [rdx + 0x7fff0000], al 
0x00000000A3FB089E( 2):                             ED85 test             ebp, ebp 
0x00000000A3FB08A0( 2):                             D075 jne              0xa3fb0872 
0x00000000A3FB08A2( 7):                   000001FE5446C7 mov              dword ptr [rsi + 0x54], 0x1fe 
0x00000000A3FB08A9( 3):                           74468B mov              eax, dword ptr [rsi + 0x74] 
0x00000000A3FB08AC( 3):                           104689 mov              dword ptr [rsi + 0x10], eax 
0x00000000A3FB08AF( 5):                       000020C0BA mov              edx, 0x20c0 
0x00000000A3FB08B4( 2):                             D7FF call             rdi 
0x00000000A3FB08B6( 7):                   000000590C46C7 mov              dword ptr [rsi + 0xc], 0x59 
0x00000000A3FB08BD( 3):                           0C6E8B mov              ebp, dword ptr [rsi + 0xc] 
0x00000000A3FB08C0( 3):                           08468B mov              eax, dword ptr [rsi + 8] 
0x00000000A3FB08C3( 2):                             D231 xor              edx, edx 
0x00000000A3FB08C5( 3):                           0C76F7 div              dword ptr [rsi + 0xc] 
0x00000000A3FB08C8( 6):                     000003008689 mov              dword ptr [rsi + 0x300], eax 
0x00000000A3FB08CE( 6):                     000003049689 mov              dword ptr [rsi + 0x304], edx 
0x00000000A3FB08D4( 2):                             ED85 test             ebp, ebp 
0x00000000A3FB08D6( 2):                             0075 jne              0xa3fb08d8 
0x00000000A3FB08D8( 6):                     00000300868B mov              eax, dword ptr [rsi + 0x300] 
0x00000000A3FB08DE( 3):                           084689 mov              dword ptr [rsi + 8], eax 
0x00000000A3FB08E1( 6):                     00000304868B mov              eax, dword ptr [rsi + 0x304] 
0x00000000A3FB08E7( 3):                           0C4689 mov              dword ptr [rsi + 0xc], eax 
0x00000000A3FB08EA( 4):                         010C4683 add              dword ptr [rsi + 0xc], 1 
0x00000000A3FB08EE( 4):                         090C66C1 shl              dword ptr [rsi + 0xc], 9 
0x00000000A3FB08F2( 3):                           0C468B mov              eax, dword ptr [rsi + 0xc] 
0x00000000A3FB08F5( 3):                           444603 add              eax, dword ptr [rsi + 0x44] 
0x00000000A3FB08F8( 3):                           504689 mov              dword ptr [rsi + 0x50], eax 
0x00000000A3FB08FB( 3):                           08468B mov              eax, dword ptr [rsi + 8] 
0x00000000A3FB08FE( 3):                           544623 and              eax, dword ptr [rsi + 0x54] 
0x00000000A3FB0901( 3):                           084689 mov              dword ptr [rsi + 8], eax 
0x00000000A3FB0904( 4):                         01084683 add              dword ptr [rsi + 8], 1 
0x00000000A3FB0908( 3):                           08468B mov              eax, dword ptr [rsi + 8] 
0x00000000A3FB090B( 3):                           504601 add              dword ptr [rsi + 0x50], eax 
0x00000000A3FB090E( 3):                           50568B mov              edx, dword ptr [rsi + 0x50] 
0x00000000A3FB0911( 3):                           54468B mov              eax, dword ptr [rsi + 0x54] 
0x00000000A3FB0914( 6):                     7FFF00008288 mov              byte ptr [rdx + 0x7fff0000], al 
0x00000000A3FB091A( 7):                   000000592046C7 mov              dword ptr [rsi + 0x20], 0x59 
0x00000000A3FB0921( 3):                           44468B mov              eax, dword ptr [rsi + 0x44] 
0x00000000A3FB0924( 5):                       0000B2000D or               eax, 0xb200 
0x00000000A3FB0929( 3):                           244689 mov              dword ptr [rsi + 0x24], eax 
0x00000000A3FB092C( 3):                           48468B mov              eax, dword ptr [rsi + 0x48] 
0x00000000A3FB092F( 5):                       0000B2000D or               eax, 0xb200 
0x00000000A3FB0934( 3):                           2C4689 mov              dword ptr [rsi + 0x2c], eax 
0x00000000A3FB0937( 3):                           24468B mov              eax, dword ptr [rsi + 0x24] 
0x00000000A3FB093A( 5):                       000001FE05 add              eax, 0x1fe 
0x00000000A3FB093F( 3):                           284689 mov              dword ptr [rsi + 0x28], eax 
0x00000000A3FB0942( 3):                           24568B mov              edx, dword ptr [rsi + 0x24] 
0x00000000A3FB0945( 7):                   7FFF020082B60F movzx            eax, byte ptr [rdx + 0x7fff0200] 
0x00000000A3FB094C( 3):                           104689 mov              dword ptr [rsi + 0x10], eax 
0x00000000A3FB094F( 3):                           24568B mov              edx, dword ptr [rsi + 0x24] 
0x00000000A3FB0952( 7):                   7FFF020182B60F movzx            eax, byte ptr [rdx + 0x7fff0201] 
0x00000000A3FB0959( 3):                           144689 mov              dword ptr [rsi + 0x14], eax 
0x00000000A3FB095C( 3):                           14468B mov              eax, dword ptr [rsi + 0x14] 
0x00000000A3FB095F( 3):                           104601 add              dword ptr [rsi + 0x10], eax 
0x00000000A3FB0962( 3):                           24568B mov              edx, dword ptr [rsi + 0x24] 
0x00000000A3FB0965( 7):                   7FFF020282B60F movzx            eax, byte ptr [rdx + 0x7fff0202] 
0x00000000A3FB096C( 3):                           144689 mov              dword ptr [rsi + 0x14], eax 
0x00000000A3FB096F( 3):                           14468B mov              eax, dword ptr [rsi + 0x14] 
0x00000000A3FB0972( 3):                           104601 add              dword ptr [rsi + 0x10], eax 
0x00000000A3FB0975( 3):                           24568B mov              edx, dword ptr [rsi + 0x24] 
0x00000000A3FB0978( 7):                   7FFF000182B60F movzx            eax, byte ptr [rdx + 0x7fff0001] 
0x00000000A3FB097F( 3):                           144689 mov              dword ptr [rsi + 0x14], eax 
0x00000000A3FB0982( 3):                           14468B mov              eax, dword ptr [rsi + 0x14] 
0x00000000A3FB0985( 3):                           104601 add              dword ptr [rsi + 0x10], eax 
0x00000000A3FB0988( 4):                         02106EC1 shr              dword ptr [rsi + 0x10], 2 
0x00000000A3FB098C( 4):                         00107E83 cmp              dword ptr [rsi + 0x10], 0 
0x00000000A3FB0990( 2):                             047E jle              0xa3fb0996 
0x00000000A3FB0992( 4):                         FF104683 add              dword ptr [rsi + 0x10], -1 
0x00000000A3FB0996( 3):                           2C568B mov              edx, dword ptr [rsi + 0x2c] 
0x00000000A3FB0999( 3):                           10468B mov              eax, dword ptr [rsi + 0x10] 
0x00000000A3FB099C( 6):                     7FFF00018288 mov              byte ptr [rdx + 0x7fff0001], al 
0x00000000A3FB09A2( 4):                         01244683 add              dword ptr [rsi + 0x24], 1 
0x00000000A3FB09A6( 3):                           24468B mov              eax, dword ptr [rsi + 0x24] 
0x00000000A3FB09A9( 3):                           28462B sub              eax, dword ptr [rsi + 0x28] 
0x00000000A3FB09AC( 3):                           1FE8C1 shr              eax, 0x1f 
0x00000000A3FB09AF( 3):                           084689 mov              dword ptr [rsi + 8], eax 
0x00000000A3FB09B2( 3):                           086E8B mov              ebp, dword ptr [rsi + 8] 
0x00000000A3FB09B5( 4):                         012C4683 add              dword ptr [rsi + 0x2c], 1 
0x00000000A3FB09B9( 2):                             ED85 test             ebp, ebp 
0x00000000A3FB09BB( 2):                             8575 jne              0xa3fb0942 
0x00000000A3FB09BD( 4):                         FF204683 add              dword ptr [rsi + 0x20], -1 
0x00000000A3FB09C1( 7):                   FFFFFC022C4681 add              dword ptr [rsi + 0x2c], 0xfffffc02 
0x00000000A3FB09C8( 3):                           206E8B mov              ebp, dword ptr [rsi + 0x20] 
0x00000000A3FB09CB( 7):                   FFFFFC02244681 add              dword ptr [rsi + 0x24], 0xfffffc02 
0x00000000A3FB09D2( 3):                           00FD83 cmp              ebp, 0 
0x00000000A3FB09D5( 6):                     FFFFFF5C8F0F jg               0xa3fb0937 
0x00000000A3FB09DB( 7):                   001000002046C7 mov              dword ptr [rsi + 0x20], 0x100000 
0x00000000A3FB09E2( 3):                           40468B mov              eax, dword ptr [rsi + 0x40] 
0x00000000A3FB09E5( 3):                           204633 xor              eax, dword ptr [rsi + 0x20] 
0x00000000A3FB09E8( 3):                           404689 mov              dword ptr [rsi + 0x40], eax 
0x00000000A3FB09EB( 3):                           40468B mov              eax, dword ptr [rsi + 0x40] 
0x00000000A3FB09EE( 3):                           084689 mov              dword ptr [rsi + 8], eax 
0x00000000A3FB09F1( 7):                   000000002046C7 mov              dword ptr [rsi + 0x20], 0 
0x00000000A3FB09F8( 3):                           48468B mov              eax, dword ptr [rsi + 0x48] 
0x00000000A3FB09FB( 3):                           284689 mov              dword ptr [rsi + 0x28], eax 
0x00000000A3FB09FE( 3):                           40468B mov              eax, dword ptr [rsi + 0x40] 
0x00000000A3FB0A01( 3):                           104689 mov              dword ptr [rsi + 0x10], eax 
0x00000000A3FB0A04( 3):                           28468B mov              eax, dword ptr [rsi + 0x28] 
0x00000000A3FB0A07( 5):                       0000020005 add              eax, 0x200 
0x00000000A3FB0A0C( 3):                           2C4689 mov              dword ptr [rsi + 0x2c], eax 
0x00000000A3FB0A0F( 3):                           28568B mov              edx, dword ptr [rsi + 0x28] 
0x00000000A3FB0A12( 7):                   7FFF000082B60F movzx            eax, byte ptr [rdx + 0x7fff0000] 
0x00000000A3FB0A19( 3):                           084689 mov              dword ptr [rsi + 8], eax 
0x00000000A3FB0A1C( 3):                           10568B mov              edx, dword ptr [rsi + 0x10] 
0x00000000A3FB0A1F( 3):                           08468B mov              eax, dword ptr [rsi + 8] 
0x00000000A3FB0A22( 6):                     7FFF00008289 mov              dword ptr [rdx + 0x7fff0000], eax 
0x00000000A3FB0A28( 3):                           10568B mov              edx, dword ptr [rsi + 0x10] 
0x00000000A3FB0A2B( 3):                           08468B mov              eax, dword ptr [rsi + 8] 
0x00000000A3FB0A2E( 6):                     7FFF08008289 mov              dword ptr [rdx + 0x7fff0800], eax 
0x00000000A3FB0A34( 3):                           10568B mov              edx, dword ptr [rsi + 0x10] 
0x00000000A3FB0A37( 3):                           08468B mov              eax, dword ptr [rsi + 8] 
0x00000000A3FB0A3A( 6):                     7FFF10008289 mov              dword ptr [rdx + 0x7fff1000], eax 
0x00000000A3FB0A40( 4):                         01284683 add              dword ptr [rsi + 0x28], 1 
0x00000000A3FB0A44( 3):                           28468B mov              eax, dword ptr [rsi + 0x28] 
0x00000000A3FB0A47( 3):                           2C462B sub              eax, dword ptr [rsi + 0x2c] 
0x00000000A3FB0A4A( 3):                           1FE8C1 shr              eax, 0x1f 
0x00000000A3FB0A4D( 3):                           0C4689 mov              dword ptr [rsi + 0xc], eax 
0x00000000A3FB0A50( 3):                           0C6E8B mov              ebp, dword ptr [rsi + 0xc] 
0x00000000A3FB0A53( 4):                         04104683 add              dword ptr [rsi + 0x10], 4 
0x00000000A3FB0A57( 2):                             ED85 test             ebp, ebp 
0x00000000A3FB0A59( 2):                             B475 jne              0xa3fb0a0f 
0x00000000A3FB0A5B( 4):                         01204683 add              dword ptr [rsi + 0x20], 1 
0x00000000A3FB0A5F( 3):                           20468B mov              eax, dword ptr [rsi + 0x20] 
0x00000000A3FB0A62( 3):                           5AE883 sub              eax, 0x5a 
0x00000000A3FB0A65( 3):                           1FE8C1 shr              eax, 0x1f 
0x00000000A3FB0A68( 3):                           084689 mov              dword ptr [rsi + 8], eax 
0x00000000A3FB0A6B( 3):                           086E8B mov              ebp, dword ptr [rsi + 8] 
0x00000000A3FB0A6E( 7):                   00001000104681 add              dword ptr [rsi + 0x10], 0x1000 
0x00000000A3FB0A75( 2):                             ED85 test             ebp, ebp 
0x00000000A3FB0A77( 2):                             8B75 jne              0xa3fb0a04 
0x00000000A3FB0A79( 3):                           74468B mov              eax, dword ptr [rsi + 0x74] 
0x00000000A3FB0A7C( 5):                       000009D005 add              eax, 0x9d0 
0x00000000A3FB0A81( 3):                           104689 mov              dword ptr [rsi + 0x10], eax 
0x00000000A3FB0A84( 7):                   000000011446C7 mov              dword ptr [rsi + 0x14], 1 
0x00000000A3FB0A8B( 5):                       00002150BA mov              edx, 0x2150 
0x00000000A3FB0A90( 2):                             D7FF call             rdi 
0x00000000A3FB0A92( 3):                           74568B mov              edx, dword ptr [rsi + 0x74] 
0x00000000A3FB0A95( 6):                     7FFF09D4828B mov              eax, dword ptr [rdx + 0x7fff09d4] 
0x00000000A3FB0A9B( 3):                           204689 mov              dword ptr [rsi + 0x20], eax 
0x00000000A3FB0A9E( 4):                         00207E83 cmp              dword ptr [rsi + 0x20], 0 
0x00000000A3FB0AA2( 2):                             0774 je               0xa3fb0aab 
0x00000000A3FB0AA4( 5):                       000020EBBA mov              edx, 0x20eb 
0x00000000A3FB0AA9( 2):                             D7FF call             rdi 
0x00000000A3FB0AAB( 5):                       00002147BA mov              edx, 0x2147 
0x00000000A3FB0AB0( 2):                             D7FF call             rdi 
0x00000000A3FB0AB2( 3):                           40468B mov              eax, dword ptr [rsi + 0x40] 
0x00000000A3FB0AB5( 3):                           104689 mov              dword ptr [rsi + 0x10], eax 
0x00000000A3FB0AB8( 7):                   000002001446C7 mov              dword ptr [rsi + 0x14], 0x200 
0x00000000A3FB0ABF( 7):                   000000031846C7 mov              dword ptr [rsi + 0x18], 3 
0x00000000A3FB0AC6( 7):                   000000011C46C7 mov              dword ptr [rsi + 0x1c], 1 
0x00000000A3FB0ACD( 5):                       0000213FBA mov              edx, 0x213f 
0x00000000A3FB0AD2( 2):                             D7FF call             rdi 
0x00000000A3FB0AD4( 3):                           44468B mov              eax, dword ptr [rsi + 0x44] 
0x00000000A3FB0AD7( 3):                           204689 mov              dword ptr [rsi + 0x20], eax 
0x00000000A3FB0ADA( 3):                           48468B mov              eax, dword ptr [rsi + 0x48] 
0x00000000A3FB0ADD( 3):                           444689 mov              dword ptr [rsi + 0x44], eax 
0x00000000A3FB0AE0( 3):                           20468B mov              eax, dword ptr [rsi + 0x20] 
0x00000000A3FB0AE3( 3):                           484689 mov              dword ptr [rsi + 0x48], eax 
0x00000000A3FB0AE6( 5):                       FFFFFD71E9 jmp              0xa3fb085c 
```
In recompilation per instruction, the average size of code blocks is 16 bytes:
```
jitasm:  A3FB07F0 - 16
0x00000000A3FB07F0( 7):                   FFFFF620744681 add              dword ptr [rsi + 0x74], 0xfffff620 
0x00000000A3FB07F7( 5):                       988F0054BA mov              edx, 0x988f0054 
0x00000000A3FB07FC( 2):                             028B mov              eax, dword ptr [rdx] 
0x00000000A3FB07FE( 2):                             E0FF jmp              rax 
jitasm:  A3FB0810 - 15
0x00000000A3FB0810( 3):                           74468B mov              eax, dword ptr [rsi + 0x74] 
0x00000000A3FB0813( 3):                           104689 mov              dword ptr [rsi + 0x10], eax 
0x00000000A3FB0816( 5):                       988F0058BA mov              edx, 0x988f0058 
0x00000000A3FB081B( 2):                             028B mov              eax, dword ptr [rdx] 
0x00000000A3FB081D( 2):                             E0FF jmp              rax 
jitasm:  A3FB0830 - 16
0x00000000A3FB0830( 5):                       000020BFBA mov              edx, 0x20bf 
0x00000000A3FB0835( 2):                             D7FF call             rdi 
0x00000000A3FB0837( 5):                       988F005CBA mov              edx, 0x988f005c 
0x00000000A3FB083C( 2):                             028B mov              eax, dword ptr [rdx] 
0x00000000A3FB083E( 2):                             E0FF jmp              rax 
jitasm:  A3FB0850 - 16
0x00000000A3FB0850( 7):                   08A000004446C7 mov              dword ptr [rsi + 0x44], 0x8a00000 
0x00000000A3FB0857( 5):                       988F0060BA mov              edx, 0x988f0060 
0x00000000A3FB085C( 2):                             028B mov              eax, dword ptr [rdx] 
0x00000000A3FB085E( 2):                             E0FF jmp              rax 
jitasm:  A3FB0870 - 16
0x00000000A3FB0870( 7):                   08B000004846C7 mov              dword ptr [rsi + 0x48], 0x8b00000 
0x00000000A3FB0877( 5):                       988F0064BA mov              edx, 0x988f0064 
0x00000000A3FB087C( 2):                             028B mov              eax, dword ptr [rdx] 
0x00000000A3FB087E( 2):                             E0FF jmp              rax 
jitasm:  A3FB0890 - 16
0x00000000A3FB0890( 7):                   440000004046C7 mov              dword ptr [rsi + 0x40], 0x44000000 
0x00000000A3FB0897( 5):                       988F0068BA mov              edx, 0x988f0068 
0x00000000A3FB089C( 2):                             028B mov              eax, dword ptr [rdx] 
0x00000000A3FB089E( 2):                             E0FF jmp              rax 
jitasm:  A3FB08B0 - 16
0x00000000A3FB08B0( 7):                   000000001046C7 mov              dword ptr [rsi + 0x10], 0 
0x00000000A3FB08B7( 5):                       988F006CBA mov              edx, 0x988f006c 
0x00000000A3FB08BC( 2):                             028B mov              eax, dword ptr [rdx] 
0x00000000A3FB08BE( 2):                             E0FF jmp              rax 
jitasm:  A3FB08D0 - 16
0x00000000A3FB08D0( 7):                   000001E01446C7 mov              dword ptr [rsi + 0x14], 0x1e0 
0x00000000A3FB08D7( 5):                       988F0070BA mov              edx, 0x988f0070 
0x00000000A3FB08DC( 2):                             028B mov              eax, dword ptr [rdx] 
0x00000000A3FB08DE( 2):                             E0FF jmp              rax 
jitasm:  A3FB08F0 - 16
0x00000000A3FB08F0( 7):                   000001101846C7 mov              dword ptr [rsi + 0x18], 0x110 
0x00000000A3FB08F7( 5):                       988F0074BA mov              edx, 0x988f0074 
0x00000000A3FB08FC( 2):                             028B mov              eax, dword ptr [rdx] 
0x00000000A3FB08FE( 2):                             E0FF jmp              rax 
jitasm:  A3FB0910 - 16
0x00000000A3FB0910( 5):                       0000213ABA mov              edx, 0x213a 
0x00000000A3FB0915( 2):                             D7FF call             rdi 
0x00000000A3FB0917( 5):                       988F0078BA mov              edx, 0x988f0078 
0x00000000A3FB091C( 2):                             028B mov              eax, dword ptr [rdx] 
0x00000000A3FB091E( 2):                             E0FF jmp              rax 
jitasm:  A3FB0930 - 15
0x00000000A3FB0930( 3):                           44468B mov              eax, dword ptr [rsi + 0x44] 
0x00000000A3FB0933( 3):                           084689 mov              dword ptr [rsi + 8], eax 
0x00000000A3FB0936( 5):                       988F007CBA mov              edx, 0x988f007c 
0x00000000A3FB093B( 2):                             028B mov              eax, dword ptr [rdx] 
0x00000000A3FB093D( 2):                             E0FF jmp              rax 
jitasm:  A3FB0950 - 16
0x00000000A3FB0950( 7):                   0000B6002046C7 mov              dword ptr [rsi + 0x20], 0xb600 
0x00000000A3FB0957( 5):                       988F0080BA mov              edx, 0x988f0080 
0x00000000A3FB095C( 2):                             028B mov              eax, dword ptr [rdx] 
0x00000000A3FB095E( 2):                             E0FF jmp              rax 
jitasm:  A3FB0970 - 19
0x00000000A3FB0970( 3):                           08568B mov              edx, dword ptr [rsi + 8] 
0x00000000A3FB0973( 7):                   007FFF000082C6 mov              byte ptr [rdx + 0x7fff0000], 0 
0x00000000A3FB097A( 5):                       988F0084BA mov              edx, 0x988f0084 
0x00000000A3FB097F( 2):                             028B mov              eax, dword ptr [rdx] 
0x00000000A3FB0981( 2):                             E0FF jmp              rax 
jitasm:  A3FB09A0 - 13
0x00000000A3FB09A0( 4):                         FF204683 add              dword ptr [rsi + 0x20], -1 
0x00000000A3FB09A4( 5):                       988F0088BA mov              edx, 0x988f0088 
0x00000000A3FB09A9( 2):                             028B mov              eax, dword ptr [rdx] 
0x00000000A3FB09AB( 2):                             E0FF jmp              rax 
jitasm:  A3FB09C0 - 30
0x00000000A3FB09C0( 3):                           206E8B mov              ebp, dword ptr [rsi + 0x20] 
0x00000000A3FB09C3( 4):                         01084683 add              dword ptr [rsi + 8], 1 
0x00000000A3FB09C7( 3):                           00FD83 cmp              ebp, 0 
0x00000000A3FB09CA( 2):                             097D jge              0xa3fb09d5 
0x00000000A3FB09CC( 5):                       988F0090BA mov              edx, 0x988f0090 
0x00000000A3FB09D1( 2):                             028B mov              eax, dword ptr [rdx] 
0x00000000A3FB09D3( 2):                             E0FF jmp              rax 
0x00000000A3FB09D5( 5):                       988F0080BA mov              edx, 0x988f0080 
0x00000000A3FB09DA( 2):                             028B mov              eax, dword ptr [rdx] 
0x00000000A3FB09DC( 2):                             E0FF jmp              rax 
jitasm:  A3FB09F0 - 20
0x00000000A3FB09F0( 3):                           44468B mov              eax, dword ptr [rsi + 0x44] 
0x00000000A3FB09F3( 5):                       0000B4000D or               eax, 0xb400 
0x00000000A3FB09F8( 3):                           504689 mov              dword ptr [rsi + 0x50], eax 
0x00000000A3FB09FB( 5):                       988F0094BA mov              edx, 0x988f0094 
0x00000000A3FB0A00( 2):                             028B mov              eax, dword ptr [rdx] 
0x00000000A3FB0A02( 2):                             E0FF jmp              rax 
jitasm:  A3FB0A20 - 20
0x00000000A3FB0A20( 3):                           50468B mov              eax, dword ptr [rsi + 0x50] 
0x00000000A3FB0A23( 5):                       000001FF05 add              eax, 0x1ff 
0x00000000A3FB0A28( 3):                           4C4689 mov              dword ptr [rsi + 0x4c], eax 
0x00000000A3FB0A2B( 5):                       988F0098BA mov              edx, 0x988f0098 
0x00000000A3FB0A30( 2):                             028B mov              eax, dword ptr [rdx] 
0x00000000A3FB0A32( 2):                             E0FF jmp              rax 
jitasm:  A3FB0A50 - 15
0x00000000A3FB0A50( 3):                           74468B mov              eax, dword ptr [rsi + 0x74] 
0x00000000A3FB0A53( 3):                           104689 mov              dword ptr [rsi + 0x10], eax 
0x00000000A3FB0A56( 5):                       988F009CBA mov              edx, 0x988f009c 
0x00000000A3FB0A5B( 2):                             028B mov              eax, dword ptr [rdx] 
0x00000000A3FB0A5D( 2):                             E0FF jmp              rax 
jitasm:  A3FB0A70 - 16
0x00000000A3FB0A70( 5):                       000020C0BA mov              edx, 0x20c0 
0x00000000A3FB0A75( 2):                             D7FF call             rdi 
0x00000000A3FB0A77( 5):                       988F00A0BA mov              edx, 0x988f00a0 
0x00000000A3FB0A7C( 2):                             028B mov              eax, dword ptr [rdx] 
0x00000000A3FB0A7E( 2):                             E0FF jmp              rax 

... and so on...
```

I wondered if using register allocation could help dramatically to speed up. With optimizer on, I was able to shrink from 763 to 713 bytes by removing redundant instructions or rewriting instructions for a better usage of registers with less access to 'dword ptr [rsi + 4*reg]'. But even so, no visible gain.

After adding more HUD infos, I could determine I have 0.5 ms spent into video stuff (OpenGL - nVidia GeForce GTX 660 Ti) and 0.6 ms spent in CPU emulation (Haswell i7-4770K) for a frame of 1.1 ms. Less powerful graphics card worsens the time spent into video.

On a laptop having nVidia 710M and Haswell i5-4200M, 1.5 ms for video and 0.8 ms for CPU for a total of 2.3 ms in a frame.

700 bytes with recompiler using linear scanning register allocation on each basic blocks and also trying to coalesce registers if they lead to an unnecessary 'mov' (and so sharing a register between MIPS registers if they don't overlap). Possible allocatable physical registers are : RAX, RCX, RDX, RBX, R8, R9, R10, R11, R12, R13, R14 and R15. If a register is explicitly used in a basic block it is removed early from the allocatable registers. And finally, once physical registers are allocated, a greedy algorithm is applied to remap the allocated physical registers in decreasing order of their weights (their usage counts in the basic block) because physical registers R8-R15 generates longer instructions so RAX, RCX, RDX and RBX should be preferred to them if possible. 
I added a DOT file generator in the recompiler to get the CFG of super block:
![cfg_sb_0xa3fb0800](https://cloud.githubusercontent.com/assets/56785/3879328/90a0ef24-2177-11e4-9672-ae98c6a12b34.png)
