## Captured data packet format

```
0        1        2        3        4        5        6        7
 01234567 01234567 01234567 01234567 01234567 01234567 01234567 01234567
+--------+-----------------+-----------------+--------------------------+
|  0xA0  |      Flags      |       Size      |         Timestamp        |
+--------+-----------------+-----------------+--------------------------+
```

 * 0xA0 --- magic header
 * Flags --- 16-bit bitset
   * 0x0100 --- Physical layer error
   * 0x0200 --- RX path overflow
   * 0x0400 --- Clipped by filter
   * 0x0800 --- Clipped due to packet length (>800 bytes)
   * 0x1000 --- Capture hardware was enabled
   * 0x2000 --- Capture hardware was disabled
 * Size --- 16-bit MSB-first length of the data
 * Timestamp --- 24-bit MSB-first timestamp of the capture