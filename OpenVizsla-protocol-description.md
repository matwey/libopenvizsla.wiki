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
+--------+---------------+-----------------+--------------------------+
|  0xA0  |     Flags     |       Size      |         Timestamp        |
+--------+---------------+-----------------+--------------------------+
```