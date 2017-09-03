A version of compilerPerf demo that just excludes VFPU tests was made so I can make some benchmarks and compare the results (all done on the same machine).

I must emphasize on one point: the other emulators are benchmarked with their dynarec activated (they are on the fastest emulation) and they are supposed to emit host code on a guest basic block basis and not per guest instruction. On the other hand, I benchmarked PSPE4ALL using interpreter-like dynarec, which means a host basic block is emitted per guest instruction (and so this is the slowest emulation PSPE4ALL dynarec offers).

The less (in ms) the overall performance index is, the best it is. 100% means same cycles as a true PSP at 222Mhz.

**Special note about PPSSPP:** this emulator has a way to emulate which seems to add off-cpu execution so the number of MIPS instructions is closer to the original frequency (222 Mhz) so the result cannot be used for comparison as the maximum frequency you can set is 1000Mhz on PPSSPP.       

# PSPE4ALL (C++, interpreter-like dynarec, version f2e985f) benchmark: #
```
Empty loop               :    84 ms ( 1083%) @ 222 MHz
Empty loop               :    83 ms ( 1096%) @ 222 MHz
Empty loop               :    82 ms ( 1110%) @ 222 MHz
Simple loop              :   106 ms ( 1073%) @ 222 MHz
read32                   :    61 ms ( 1990%) @ 222 MHz
read16                   :    61 ms ( 1677%) @ 222 MHz
read8                    :    71 ms ( 1585%) @ 222 MHz
write32                  :    65 ms ( 1888%) @ 222 MHz
write16                  :    62 ms ( 1552%) @ 222 MHz
write8                   :    77 ms ( 1308%) @ 222 MHz
Function call no params  :    91 ms ( 1171%) @ 222 MHz
Function call with params:    61 ms ( 2236%) @ 222 MHz
FPU add.s                :    74 ms (  922%) @ 222 MHz
FPU mul.s                :    93 ms (  733%) @ 222 MHz
LWC1                     :    66 ms ( 1839%) @ 222 MHz
SWC1                     :    45 ms ( 2727%) @ 222 MHz
memcpy (native)          :    57 ms ( 1519%) @ 222 MHz
memset (native)          :    31 ms ( 3458%) @ 222 MHz
strcpy (native)          :    73 ms ( 1863%) @ 222 MHz
memcpy (non-native)      :    58 ms ( 1366%) @ 222 MHz
memset (non-native)      :    47 ms ( 1638%) @ 222 MHz
strcpy (non-native)      :    54 ms ( 1704%) @ 222 MHz
syscall, fast, no params :     2 ms ( 8150%) @ 222 MHz
syscall, fast, one param :     3 ms ( 8100%) @ 222 MHz
jalr                     :     8 ms ( 2838%) @ 222 MHz
Overall performance index:  1515 ms ( 1523%) @ 222 MHz
```

# JPCSP (Java, 64-bit, version bd345a4) benchmark: #
```
Empty loop               :   174 ms (  523%) @ 222 MHz
Empty loop               :   230 ms (  396%) @ 222 MHz
Empty loop               :    87 ms ( 1046%) @ 222 MHz
Simple loop              :   118 ms (  964%) @ 222 MHz
read32                   :   126 ms (  963%) @ 222 MHz
read16                   :   132 ms (  775%) @ 222 MHz
read8                    :   154 ms (  731%) @ 222 MHz
write32                  :    97 ms ( 1265%) @ 222 MHz
write16                  :   164 ms (  587%) @ 222 MHz
write8                   :   187 ms (  539%) @ 222 MHz
Function call no params  :   166 ms (  642%) @ 222 MHz
Function call with params:   165 ms (  827%) @ 222 MHz
FPU add.s                :    84 ms (  812%) @ 222 MHz
FPU mul.s                :   193 ms (  353%) @ 222 MHz
LWC1                     :   144 ms (  843%) @ 222 MHz
SWC1                     :   113 ms ( 1086%) @ 222 MHz
memcpy (native)          :     7 ms (12371%) @ 222 MHz
memset (native)          :    10 ms (10720%) @ 222 MHz
strcpy (native)          :    96 ms ( 1417%) @ 222 MHz
memcpy (non-native)      :   161 ms (  492%) @ 222 MHz
memset (non-native)      :   106 ms (  726%) @ 222 MHz
strcpy (non-native)      :   189 ms (  487%) @ 222 MHz
syscall, fast, no params :    19 ms (  858%) @ 222 MHz
syscall, fast, one param :    55 ms (  442%) @ 222 MHz
jalr                     :    59 ms (  385%) @ 222 MHz
Overall performance index:  3036 ms (  760%) @ 222 MHz
```

# PPSSPP (C++, 64-bit, version 1.0.1) benchmark: #
```
Empty loop               :   461 ms (  197%) @ 222 MHz
Empty loop               :   464 ms (  196%) @ 222 MHz
Empty loop               :   467 ms (  195%) @ 222 MHz
Simple loop              :   703 ms (  162%) @ 222 MHz
read32                   :   606 ms (  200%) @ 222 MHz
read16                   :   610 ms (  168%) @ 222 MHz
read8                    :   738 ms (  152%) @ 222 MHz
write32                  :   485 ms (  253%) @ 222 MHz
write16                  :   487 ms (  198%) @ 222 MHz
write8                   :   588 ms (  171%) @ 222 MHz
Function call no params  :   779 ms (  137%) @ 222 MHz
Function call with params:  1023 ms (  133%) @ 222 MHz
FPU add.s                :   422 ms (  162%) @ 222 MHz
FPU mul.s                :   421 ms (  162%) @ 222 MHz
LWC1                     :   607 ms (  200%) @ 222 MHz
SWC1                     :   489 ms (  251%) @ 222 MHz
memcpy (native)          :   230 ms (  377%) @ 222 MHz
memset (native)          :   307 ms (  349%) @ 222 MHz
strcpy (native)          :   564 ms (  241%) @ 222 MHz
memcpy (non-native)      :   511 ms (  155%) @ 222 MHz
memset (non-native)      :   489 ms (  157%) @ 222 MHz
strcpy (non-native)      :   532 ms (  173%) @ 222 MHz
syscall, fast, no params :   154 ms (  106%) @ 222 MHz
syscall, fast, one param :   245 ms (   99%) @ 222 MHz
jalr                     :   139 ms (  163%) @ 222 MHz
Overall performance index: 12521 ms (  184%) @ 222 MHz
```

# JSPSPEMU (Javascript, version unknown, 2015-05-05 08:58) benchmark: #
```
Empty loop                :   90 ms ( 1011%) @ 222 MHz
Empty loop                :   88 ms ( 1034%) @ 222 MHz
Empty loop                :   85 ms ( 1071%) @ 222 MHz
Simple loop               :  104 ms ( 1093%) @ 222 MHz
read32                    :   63 ms ( 1927%) @ 222 MHz
read16                    :   62 ms ( 1650%) @ 222 MHz
read8                     :   75 ms ( 1500%) @ 222 MHz
write32                   :   64 ms ( 1917%) @ 222 MHz
write16                   :   65 ms ( 1480%) @ 222 MHz
write8                    :   76 ms ( 1325%) @ 222 MHz
Function call no params   :  442 ms (  241%) @ 222 MHz
Function call with params :  295 ms (  462%) @ 222 MHz
FPU add.s                 :  130 ms (  525%) @ 222 MHz
FPU mul.s                 :  146 ms (  467%) @ 222 MHz
LWC1                      :  116 ms ( 1047%) @ 222 MHz
SWC1                      :   61 ms ( 2011%) @ 222 MHz
memcpy (native)           :   89 ms (  973%) @ 222 MHz
memset (native)           :   35 ms ( 3063%) @ 222 MHz
strcpy (native)           :   90 ms ( 1511%) @ 222 MHz
memcpy (non-native)       :  118 ms (  671%) @ 222 MHz
memset (non-native)       :   58 ms ( 1328%) @ 222 MHz
strcpy (non-native)       :   60 ms ( 1533%) @ 222 MHz
syscall, fast, no params  :   49 ms (  407%) @ 222 MHz
syscall, fast, one param  :  123 ms (  198%) @ 222 MHz
jalr                      :   87 ms (  261%) @ 222 MHz
Overall performance index : 2662 ms (  867%) @ 222 MHz
```

Those benchmarks were done with Intel i7-4770K@3.69 Ghz.

Now PSPE4ALL with Intel N4200@2.40 Ghz:
```
Empty loop               :   173 ms (  526%) @ 222 MHz
Empty loop               :   131 ms (  695%) @ 222 MHz
Empty loop               :   130 ms (  700%) @ 222 MHz
Simple loop              :   211 ms (  539%) @ 222 MHz
read32                   :   163 ms (  745%) @ 222 MHz
read16                   :   161 ms (  635%) @ 222 MHz
read8                    :   185 ms (  608%) @ 222 MHz
write32                  :   180 ms (  682%) @ 222 MHz
write16                  :   178 ms (  540%) @ 222 MHz
write8                   :   206 ms (  489%) @ 222 MHz
Function call no params  :   467 ms (  228%) @ 222 MHz
Function call with params:   224 ms (  609%) @ 222 MHz
FPU add.s                :   144 ms (  474%) @ 222 MHz
FPU mul.s                :   160 ms (  426%) @ 222 MHz
LWC1                     :   168 ms (  723%) @ 222 MHz
SWC1                     :   202 ms (  607%) @ 222 MHz
memcpy (native)          :   197 ms (  440%) @ 222 MHz
memset (native)          :   147 ms (  729%) @ 222 MHz
strcpy (native)          :   316 ms (  430%) @ 222 MHz
memcpy (non-native)      :   196 ms (  404%) @ 222 MHz
memset (non-native)      :   161 ms (  478%) @ 222 MHz
strcpy (non-native)      :   213 ms (  432%) @ 222 MHz
syscall, fast, no params :    55 ms (  296%) @ 222 MHz
syscall, fast, one param :    68 ms (  357%) @ 222 MHz
jalr                     :    50 ms (  454%) @ 222 MHz
Overall performance index:  4486 ms (  514%) @ 222 MHz
```