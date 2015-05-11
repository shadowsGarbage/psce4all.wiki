A version of compilerPerf demo that just excludes VFPU tests was made so I can make some benchmarks and compare the results (all done on the same machine).

# PSPE4ALL (interpreter-like dynarec) benchmark: #
```
Empty loop               :    86 ms ( 1058%) @ 222 MHz
Empty loop               :    88 ms ( 1034%) @ 222 MHz
Empty loop               :    86 ms ( 1058%) @ 222 MHz
Simple loop              :   112 ms ( 1015%) @ 222 MHz
read32                   :    63 ms ( 1927%) @ 222 MHz
read16                   :    62 ms ( 1650%) @ 222 MHz
read8                    :    74 ms ( 1520%) @ 222 MHz
write32                  :    65 ms ( 1888%) @ 222 MHz
write16                  :    63 ms ( 1527%) @ 222 MHz
write8                   :    77 ms ( 1308%) @ 222 MHz
Function call no params  :    98 ms ( 1088%) @ 222 MHz
Function call with params:    63 ms ( 2165%) @ 222 MHz
FPU add.s                :    78 ms (  874%) @ 222 MHz
FPU mul.s                :    94 ms (  726%) @ 222 MHz
LWC1                     :    69 ms ( 1759%) @ 222 MHz
SWC1                     :    46 ms ( 2667%) @ 222 MHz
memcpy (native)          :    59 ms ( 1468%) @ 222 MHz
memset (native)          :    31 ms ( 3458%) @ 222 MHz
strcpy (native)          :    65 ms ( 2092%) @ 222 MHz
memcpy (non-native)      :    61 ms ( 1298%) @ 222 MHz
memset (non-native)      :    50 ms ( 1540%) @ 222 MHz
strcpy (non-native)      :    56 ms ( 1643%) @ 222 MHz
syscall, fast, no params :     2 ms ( 8150%) @ 222 MHz
syscall, fast, one param :     3 ms ( 8100%) @ 222 MHz
jalr                     :     9 ms ( 2522%) @ 222 MHz
Overall performance index:  1560 ms ( 1479%) @ 222 MHz
```

# JPCSP (64-bit, version bd345a4) benchmark: #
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

# PPSSPP (64-bit, version 1.0.1) benchmark: #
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

# JSPSPEMU (version unknown, 2015-05-05 08:58) benchmark: #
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