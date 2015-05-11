A version of compilerPerf demo that just excludes VFPU tests was made so I can make some benchmarks and compare the results (all done on the same machine).

# PSPE4ALL (interpreter-like dynarec) benchmark: #
```
Empty loop                :   83 ms ( 1096%) @ 222 MHz
Empty loop                :   83 ms ( 1096%) @ 222 MHz
Empty loop                :   83 ms ( 1096%) @ 222 MHz
Simple loop               :  105 ms ( 1083%) @ 222 MHz
read32                    :   62 ms ( 1958%) @ 222 MHz
read16                    :   66 ms ( 1550%) @ 222 MHz
read8                     :   73 ms ( 1541%) @ 222 MHz
write32                   :   66 ms ( 1859%) @ 222 MHz
write16                   :   95 ms ( 1013%) @ 222 MHz
write8                    :   75 ms ( 1343%) @ 222 MHz
Function call no params   :   85 ms ( 1254%) @ 222 MHz
Function call with params :   62 ms ( 2200%) @ 222 MHz
FPU add.s                 :   76 ms (  897%) @ 222 MHz
FPU mul.s                 :   92 ms (  741%) @ 222 MHz
LWC1                      :   69 ms ( 1759%) @ 222 MHz
SWC1                      :   46 ms ( 2667%) @ 222 MHz
memcpy (native)           :   58 ms ( 1493%) @ 222 MHz
memset (native)           :   31 ms ( 3458%) @ 222 MHz
strcpy (native)           :   65 ms ( 2092%) @ 222 MHz
memcpy (non-native)       :   58 ms ( 1366%) @ 222 MHz
memset (non-native)       :   50 ms ( 1540%) @ 222 MHz
strcpy (non-native)       :   54 ms ( 1704%) @ 222 MHz
jalr                      :   10 ms ( 2270%) @ 222 MHz
Overall performance index : 1547 ms ( 1465%) @ 222 MHz
```

# JPCSP (64-bit) benchmark: #
```
Empty loop                :  140 ms (  650%) @ 222 MHz
Empty loop                :  119 ms (  765%) @ 222 MHz
Empty loop                :  130 ms (  700%) @ 222 MHz
Simple loop               :  117 ms (  972%) @ 222 MHz
read32                    :  238 ms (  510%) @ 222 MHz
read16                    :  214 ms (  478%) @ 222 MHz
read8                     :  218 ms (  516%) @ 222 MHz
write32                   :  262 ms (  468%) @ 222 MHz
write16                   :  289 ms (  333%) @ 222 MHz
write8                    :  320 ms (  315%) @ 222 MHz
Function call no params   :  184 ms (  579%) @ 222 MHz
Function call with params :  392 ms (  348%) @ 222 MHz
FPU add.s                 :   87 ms (  784%) @ 222 MHz
FPU mul.s                 :  109 ms (  626%) @ 222 MHz
LWC1                      :  248 ms (  490%) @ 222 MHz
SWC1                      :  269 ms (  456%) @ 222 MHz
memcpy (native)           :   13 ms ( 6662%) @ 222 MHz
memset (native)           :   17 ms ( 6306%) @ 222 MHz
strcpy (native)           :  127 ms ( 1071%) @ 222 MHz
memcpy (non-native)       :  269 ms (  294%) @ 222 MHz
memset (non-native)       :  167 ms (  461%) @ 222 MHz
strcpy (non-native)       :  315 ms (  292%) @ 222 MHz
jalr                      :   82 ms (  277%) @ 222 MHz
Overall performance index : 4326 ms (  524%) @ 222 MHz
```

# PPSSPP (64-bit) benchmark: #
```
Empty loop                :   461 ms ( 197%) @ 222 MHz
Empty loop                :   464 ms ( 196%) @ 222 MHz
Empty loop                :   467 ms ( 195%) @ 222 MHz
Simple loop               :   703 ms ( 162%) @ 222 MHz
read32                    :   606 ms ( 200%) @ 222 MHz
read16                    :   610 ms ( 168%) @ 222 MHz
read8                     :   738 ms ( 152%) @ 222 MHz
write32                   :   485 ms ( 253%) @ 222 MHz
write16                   :   487 ms ( 198%) @ 222 MHz
write8                    :   588 ms ( 171%) @ 222 MHz
Function call no params   :   779 ms ( 137%) @ 222 MHz
Function call with params :  1023 ms ( 133%) @ 222 MHz
FPU add.s                 :   422 ms ( 162%) @ 222 MHz
FPU mul.s                 :   421 ms ( 162%) @ 222 MHz
LWC1                      :   607 ms ( 200%) @ 222 MHz
SWC1                      :   489 ms ( 251%) @ 222 MHz
memcpy (native)           :   230 ms ( 377%) @ 222 MHz
memset (native)           :   307 ms ( 349%) @ 222 MHz
strcpy (native)           :   564 ms ( 241%) @ 222 MHz
memcpy (non-native)       :   511 ms ( 155%) @ 222 MHz
memset (non-native)       :   489 ms ( 157%) @ 222 MHz
strcpy (non-native)       :   532 ms ( 173%) @ 222 MHz
jalr                      :   141 ms ( 161%) @ 222 MHz
Overall performance index : 12124 ms ( 187%) @ 222 MHz
```

# JSPSPEMU benchmark: #
*(unfair comparison with a different compilerPerf.elf, need to be redone as I wasn't able to get the output file with our compilerPerf.elf)*
```
Empty loop                :   85 ms ( 1071%) @ 222 MHz
Simple loop               :  100 ms ( 1137%) @ 222 MHz
read32                    :   61 ms ( 1990%) @ 222 MHz
read16                    :   61 ms ( 1677%) @ 222 MHz
read8                     :   73 ms ( 1541%) @ 222 MHz
write32                   :   61 ms ( 2011%) @ 222 MHz
write16                   :   63 ms ( 1527%) @ 222 MHz
write8                    :   75 ms ( 1343%) @ 222 MHz
Function call no params   :  431 ms (  247%) @ 222 MHz
Function call with params :  292 ms (  467%) @ 222 MHz
FPU add.s                 :  131 ms (  521%) @ 222 MHz
FPU mul.s                 :  143 ms (  477%) @ 222 MHz
VFPU vadd.s               :  151 ms (  542%) @ 222 MHz
VFPU vadd.p               :  183 ms (  448%) @ 222 MHz
VFPU vadd.t               :  222 ms (  369%) @ 222 MHz
VFPU vadd.q               :  262 ms (  313%) @ 222 MHz
VFPU vadd.q sequence      :  433 ms (  158%) @ 222 MHz
LWC1                      :  114 ms ( 1065%) @ 222 MHz
SWC1                      :   58 ms ( 2116%) @ 222 MHz
memcpy (native)           :   88 ms (  984%) @ 222 MHz
memset (native)           :   41 ms ( 2615%) @ 222 MHz
strcpy (native)           :   86 ms ( 1545%) @ 222 MHz
memcpy (non-native)       :  115 ms (  689%) @ 222 MHz
memset (non-native)       :   54 ms ( 1426%) @ 222 MHz
strcpy (non-native)       :   61 ms ( 1508%) @ 222 MHz
syscall, fast, no params  :   37 ms (  441%) @ 222 MHz
syscall, fast, one param  :  118 ms (  206%) @ 222 MHz
jalr                      :   80 ms (  284%) @ 222 MHz
Overall performance index : 3681 ms (  685%) @ 222 MHz
```