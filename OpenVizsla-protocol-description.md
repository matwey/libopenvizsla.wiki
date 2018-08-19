## Captured data packet format
```
0xA0    magic header
Flags1
Flags2
SizeHi
SizeLo
TimeHi
TimeMe
TimeLo
```

```
0        1        2        3        4        5        6        7
 01234567 01234567 01234567 01234567 01234567 01234567 01234567 01234567
+--------+-----------------+-----------------+--------------------------+
|  0xA0  |      Flags      |       Size      |         Timestamp        |
+--------+-----------------+-----------------+--------------------------+
```

 * 0xA0 -- magic header
 * Flags -- 16-bit bitset
 * Size -- 16-bit MSB-first length of the data
 * Timestamp -- 24-bit MSB-first timestamp of the capture