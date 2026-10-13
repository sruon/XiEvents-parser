# 17731706 - Curator Moogle

## Common Data

| Field            | Value                         |
|------------------|-------------------------------|
| Zone             | Chateau d'Oraguille (ID: 233) |
| Block Size       | 1500 bytes                    |
| Total Events     | 2                             |
| References Count | 71                            |

## List of Events

| Event ID              | Entrypoint   |   Size |   Instructions |
|-----------------------|--------------|--------|----------------|
| [65535](#event-65535) | 0x0000       |      1 |              1 |
| [611](#event-611)     | 0x0001       |   1189 |            208 |

## DAT References (imed_data)

|   Index | Hex Value   |   Dec Value |
|---------|-------------|-------------|
|       0 | 0x2463      |        9315 |
|       1 | 0x0000      |           0 |
|       2 | 0x0001      |           1 |
|       3 | 0xFFFFFFFF  |  4294967295 |
|       4 | 0x0012      |          18 |
|       5 | 0x0008      |           8 |
|       6 | 0x0014      |          20 |
|       7 | 0x2464      |        9316 |
|       8 | 0x2468      |        9320 |
|       9 | 0x2465      |        9317 |
|      10 | 0x0002      |           2 |
|      11 | 0x2467      |        9319 |
|      12 | 0x0004      |           4 |
|      13 | 0x2466      |        9318 |
|      14 | 0x6795      |       26517 |
|      15 | 0x010D      |         269 |
|      16 | 0x0003      |           3 |
|      17 | 0x54ED      |       21741 |
|      18 | 0x0005      |           5 |
|      19 | 0x56DE      |       22238 |
|      20 | 0x01C9      |         457 |
|      21 | 0x64D6      |       25814 |
|      22 | 0x6501      |       25857 |
|      23 | 0x170C      |        5900 |
|      24 | 0x170E      |        5902 |
|      25 | 0x170D      |        5901 |
|      26 | 0x170B      |        5899 |
|      27 | 0x170A      |        5898 |
|      28 | 0x1708      |        5896 |
|      29 | 0x1707      |        5895 |
|      30 | 0x1709      |        5897 |
|      31 | 0x170F      |        5903 |
|      32 | 0x1710      |        5904 |
|      33 | 0x1711      |        5905 |
|      34 | 0x54B2      |       21682 |
|      35 | 0x5486      |       21638 |
|      36 | 0x0339      |         825 |
|      37 | 0x112B      |        4395 |
|      38 | 0x5484      |       21636 |
|      39 | 0x05B0      |        1456 |
|      40 | 0x09E3      |        2531 |
|      41 | 0x02BD      |         701 |
|      42 | 0x0868      |        2152 |
|      43 | 0x07AD      |        1965 |
|      44 | 0x3C60      |       15456 |
|      45 | 0x4091      |       16529 |
|      46 | 0x3134      |       12596 |
|      47 | 0x112A      |        4394 |
|      48 | 0x0CF4      |        3316 |
|      49 | 0x01CA      |         458 |
|      50 | 0x3ECC      |       16076 |
|      51 | 0x0682      |        1666 |
|      52 | 0x048B      |        1163 |
|      53 | 0x065A      |        1626 |
|      54 | 0x00CC      |         204 |
|      55 | 0x00CB      |         203 |
|      56 | 0x00CD      |         205 |
|      57 | 0x05A9      |        1449 |
|      58 | 0x0381      |         897 |
|      59 | 0x03A2      |         930 |
|      60 | 0x039C      |         924 |
|      61 | 0x0457      |        1111 |
|      62 | 0x0370      |         880 |
|      63 | 0x05AC      |        1452 |
|      64 | 0x026E      |         622 |
|      65 | 0x1046      |        4166 |
|      66 | 0x039B      |         923 |
|      67 | 0x05AF      |        1455 |
|      68 | 0x03AF      |         943 |
|      69 | 0x039A      |         922 |
|      70 | 0x006E      |         110 |

## String References

- **9315**: Hail, adventurer! Take a look and see if there's anything you like, kupo! No gil necessary, just a quick little item in exchange!
- **9317**: If so, then I require that you trade me the following all at once in exchange for the $30.
- **9318**: $ $0 .
- **9319**: $ $0 .
- **9320**: Come again soon, kupo!

## Events

### Event 65535

#### Metadata

| Field        | Value   |
|--------------|---------|
| Entrypoint   | 0x0000  |
| Data Size    | 1 bytes |
| Instructions | 1       |

```
      00 01 02 03 04 05 06 07  08 09 0A 0B 0C 0D 0E 0F
      -- -- -- -- -- -- -- --  -- -- -- -- -- -- -- --
0000: 00                                                .               
```

#### Opcodes

```
  0: 0x0000 [0x00] END_REQSTACK()
```

### Event 611

#### Metadata

| Field        | Value      |
|--------------|------------|
| Entrypoint   | 0x0001     |
| Data Size    | 1189 bytes |
| Instructions | 18         |

```
      00 01 02 03 04 05 06 07  08 09 0A 0B 0C 0D 0E 0F
      -- -- -- -- -- -- -- --  -- -- -- -- -- -- -- --
0000:    1E F0 FF FF 7F 6F 70  1D 00 80 23 05 03 00 03   .....op...#....
0010: 04 00 01 80 02 03 00 02  80 00 A2 00 03 00 00 03  ................
0020: 80 03 02 00 01 80 03 0D  00 01 80 02 02 00 04 80  ................
0030: 03 5B 00 3D 00 00 02 00  02 80 9D 00 46 01 01 00  .[.=........F...
0040: 0D 00 9D 05 16 01 01 00  02 00 D4 03 02 00 01 00  ................
0050: 0B 02 00 07 0D 00 05 80  01 2B 00 3D 00 00 06 80  .........+.=....
0060: 02 80 D4 02 07 80 04 00  00 00 25 02 00 10 06 80  ..........%.....
0070: 00 7D 00 1D 08 80 23 06  03 00 01 9F 00 02 00 10  .}....#.........
0080: 06 80 03 9C 00 03 04 00  00 10 9D 00 16 01 16 17  ................
0090: 04 00 1D 09 80 23 1A A4  00 01 9F 00 06 03 00 01  .....#..........
00A0: 14 00 21 00 03 0D 00 04  00 14 0D 00 05 80 07 0D  ..!.............
00B0: 00 0A 80 9D 00 46 01 10  00 0D 00 03 0D 00 04 00  .....F..........
00C0: 14 0D 00 05 80 03 0E 00  01 80 03 18 00 01 80 02  ................
00D0: 0E 00 10 00 03 15 01 9D  00 66 02 17 17 0D 00 9D  .........f......
00E0: 00 86 03 18 17 0D 00 0B  18 00 0B 0D 00 02 18 00  ................
00F0: 10 00 00 FC 00 48 0B 80  23 01 0F 01 02 18 00 0C  .....H..#.......
0100: 80 00 0B 01 48 0B 80 23  01 0F 01 48 0D 80 23 0B  ....H..#...H..#.
0110: 0E 00 01 CF 00 1B 02 10  03 10 04 10 05 10 06 10  ................
0120: 07 10 08 10 09 10 00 17  01 17 02 17 03 17 04 17  ................
0130: 05 17 06 17 07 17 08 17  09 17 0A 17 0B 17 0C 17  ................
0140: 0D 17 0E 17 0F 17 0E 80  02 80 0C 80 01 80 01 80  ................
0150: 01 80 01 80 01 80 0F 80  02 80 10 80 01 80 01 80  ................
0160: 01 80 01 80 01 80 11 80  02 80 12 80 01 80 01 80  ................
0170: 01 80 01 80 01 80 13 80  02 80 0C 80 01 80 01 80  ................
0180: 01 80 01 80 01 80 14 80  02 80 10 80 01 80 01 80  ................
0190: 01 80 01 80 01 80 15 80  02 80 0C 80 01 80 01 80  ................
01A0: 01 80 01 80 01 80 16 80  02 80 10 80 01 80 01 80  ................
01B0: 01 80 01 80 01 80 17 80  02 80 0A 80 01 80 01 80  ................
01C0: 01 80 01 80 01 80 18 80  02 80 0A 80 01 80 01 80  ................
01D0: 01 80 01 80 01 80 19 80  02 80 0A 80 01 80 01 80  ................
01E0: 01 80 01 80 01 80 1A 80  02 80 0A 80 01 80 01 80  ................
01F0: 01 80 01 80 01 80 1B 80  02 80 0A 80 01 80 01 80  ................
0200: 01 80 01 80 01 80 1C 80  02 80 0A 80 01 80 01 80  ................
0210: 01 80 01 80 01 80 1D 80  02 80 0A 80 01 80 01 80  ................
0220: 01 80 01 80 01 80 1E 80  02 80 0A 80 01 80 01 80  ................
0230: 01 80 01 80 01 80 1F 80  02 80 0A 80 01 80 01 80  ................
0240: 01 80 01 80 01 80 20 80  02 80 0A 80 01 80 01 80  ...... .........
0250: 01 80 01 80 01 80 21 80  02 80 0A 80 01 80 01 80  ......!.........
0260: 01 80 01 80 01 80 22 80  23 80 24 80 25 80 01 80  ......".#.$.%...
0270: 01 80 01 80 01 80 22 80  26 80 27 80 01 80 01 80  ......".&.'.....
0280: 01 80 01 80 01 80 28 80  29 80 2A 80 2B 80 2C 80  ......(.).*.+.,.
0290: 01 80 01 80 01 80 22 80  2D 80 2E 80 2F 80 01 80  ......".-.../...
02A0: 01 80 01 80 01 80 23 80  30 80 31 80 01 80 01 80  ......#.0.1.....
02B0: 01 80 01 80 01 80 32 80  33 80 34 80 35 80 01 80  ......2.3.4.5...
02C0: 01 80 01 80 01 80 36 80  37 80 38 80 01 80 01 80  ......6.7.8.....
02D0: 01 80 01 80 01 80 39 80  3A 80 01 80 01 80 01 80  ......9.:.......
02E0: 01 80 01 80 01 80 39 80  3B 80 01 80 01 80 01 80  ......9.;.......
02F0: 01 80 01 80 01 80 39 80  3C 80 01 80 01 80 01 80  ......9.<.......
0300: 01 80 01 80 01 80 39 80  3D 80 01 80 01 80 01 80  ......9.=.......
0310: 01 80 01 80 01 80 39 80  3E 80 01 80 01 80 01 80  ......9.>.......
0320: 01 80 01 80 01 80 3F 80  40 80 01 80 01 80 01 80  ......?.@.......
0330: 01 80 01 80 01 80 3F 80  41 80 01 80 01 80 01 80  ......?.A.......
0340: 01 80 01 80 01 80 3F 80  42 80 01 80 01 80 01 80  ......?.B.......
0350: 01 80 01 80 01 80 43 80  44 80 01 80 01 80 01 80  ......C.D.......
0360: 01 80 01 80 01 80 43 80  45 80 01 80 01 80 01 80  ......C.E.......
0370: 01 80 01 80 01 80 43 80  46 80 01 80 01 80 01 80  ......C.F.......
0380: 01 80 01 80 01 80 02 80  02 80 10 80 02 80 01 80  ................
0390: 01 80 01 80 01 80 02 80  02 80 02 80 01 80 01 80  ................
03A0: 01 80 01 80 01 80 0A 80  02 80 02 80 02 80 02 80  ................
03B0: 01 80 01 80 01 80 02 80  02 80 02 80 02 80 01 80  ................
03C0: 01 80 01 80 01 80 02 80  02 80 02 80 01 80 01 80  ................
03D0: 01 80 01 80 01 80 02 80  02 80 02 80 02 80 01 80  ................
03E0: 01 80 01 80 01 80 02 80  02 80 02 80 01 80 01 80  ................
03F0: 01 80 01 80 01 80 02 80  02 80 01 80 01 80 01 80  ................
0400: 01 80 01 80 01 80 02 80  02 80 01 80 01 80 01 80  ................
0410: 01 80 01 80 01 80 02 80  02 80 01 80 01 80 01 80  ................
0420: 01 80 01 80 01 80 02 80  02 80 01 80 01 80 01 80  ................
0430: 01 80 01 80 01 80 02 80  02 80 01 80 01 80 01 80  ................
0440: 01 80 01 80 01 80 02 80  02 80 01 80 01 80 01 80  ................
0450: 01 80 01 80 01 80 02 80  02 80 01 80 01 80 01 80  ................
0460: 01 80 01 80 01 80 02 80  02 80 01 80 01 80 01 80  ................
0470: 01 80 01 80 01 80 02 80  02 80 01 80 01 80 01 80  ................
0480: 01 80 01 80 01 80 02 80  02 80 01 80 01 80 01 80  ................
0490: 01 80 01 80 01 80 02 80  02 80 01 80 01 80 01 80  ................
04A0: 01 80 01 80 01 80                                 ......          
```

#### Opcodes

```
  0: 0x0001 [0x1E] EventEntity looks at LocalPlayer and starts talking
  1: 0x0006 [0x6F] WAIT_FRAME_DELAY: Yield until WaitTime reaches zero
  2: 0x0007 [0x70] WAIT_ENTITY_RENDER_FLAG: Wait while EventEntity->Render.Flags3 bit 2 is set (cancel turn if not)
  3: 0x0008 [0x1D] PRINT_EVENT_MESSAGE(message_id=9315*)
    → "Hail, adventurer! Take a look and see if there's anything you like, kupo! No gil necessary, just a quick little item in exchange!"
  4: 0x000B [0x23] WAIT_FOR_DIALOG_INTERACTION
  5: 0x000C [0x05] ExtData[1]->WorkLocal[3] = 1
  6: 0x000F [0x03] ExtData[1]->WorkLocal[4] = 0*
  7: 0x0014 [0x02] IF !(ExtData[1]->WorkLocal[3] == 1*) GOTO 0x00A2
  8: 0x001C [0x03] ExtData[1]->WorkLocal[0] = 4294967295*
  9: 0x0021 [0x03] ExtData[1]->WorkLocal[2] = 0*
 10: 0x0026 [0x03] ExtData[1]->WorkLocal[13] = 0*
 11: 0x002B [0x02] IF !(ExtData[1]->WorkLocal[2] >= 18*) GOTO 0x005B
 12: 0x0033 [0x3D] CLEAR_BIT_FLAG_CONDITIONAL(target_work_offset=ExtData[1]->WorkLocal[0], bit_index_work_offset=ExtData[1]->WorkLocal[2], condition_work_offset=1*)
 13: 0x003A [0x9D] ExtData[1]->WorkLocal[1] = 0x0146[ExtData[1]->WorkLocal[13]] // Read WORD
 14: 0x0042 [0x9D] 0x0116[ExtData[1]->WorkLocal[2] * 2] = ExtData[1]->WorkLocal[1] // Write WORD
 15: 0x004A [0xD4] MAP_QUERY_WINDOW: Prepare buffer configuration A (buffer=[02 00 01 00 0B 02 00 07...])
 16: 0x0068 [0x00] END_REQSTACK()
 17: 0x0069 [0x00] END_REQSTACK()
```

#### Data or dead code:

```
# Data Section: 0x0116 (306 bytes)
     0x0116: 02 10 03 10 04 10 05 10 06 10 07 10 08 10 09 10
     0x0126: 00 17 01 17 02 17 03 17 04 17 05 17 06 17 07 17
     0x0136: 08 17 09 17 0A 17 0B 17 0C 17 0D 17 0E 17 0F 17
     0x0146: 0E 80 02 80 0C 80 01 80 01 80 01 80 01 80 01 80
     0x0156: 0F 80 02 80 10 80 01 80 01 80 01 80 01 80 01 80
     0x0166: 11 80 02 80 12 80 01 80 01 80 01 80 01 80 01 80
     0x0176: 13 80 02 80 0C 80 01 80 01 80 01 80 01 80 01 80
     0x0186: 14 80 02 80 10 80 01 80 01 80 01 80 01 80 01 80
     0x0196: 15 80 02 80 0C 80 01 80 01 80 01 80 01 80 01 80
     0x01A6: 16 80 02 80 10 80 01 80 01 80 01 80 01 80 01 80
     0x01B6: 17 80 02 80 0A 80 01 80 01 80 01 80 01 80 01 80
     0x01C6: 18 80 02 80 0A 80 01 80 01 80 01 80 01 80 01 80
     0x01D6: 19 80 02 80 0A 80 01 80 01 80 01 80 01 80 01 80
     0x01E6: 1A 80 02 80 0A 80 01 80 01 80 01 80 01 80 01 80
     0x01F6: 1B 80 02 80 0A 80 01 80 01 80 01 80 01 80 01 80
     0x0206: 1C 80 02 80 0A 80 01 80 01 80 01 80 01 80 01 80
     0x0216: 1D 80 02 80 0A 80 01 80 01 80 01 80 01 80 01 80
     0x0226: 1E 80 02 80 0A 80 01 80 01 80 01 80 01 80 01 80
     0x0236: 1F 80 02 80 0A 80 01 80 01 80 01 80 01 80 01 80
     0x0246: 20 80
# Dead code (unreachable instructions):
     0x006A [0x25] WAIT_DIALOG_SELECT()
     0x006B [0x02] IF !(Work_Zone[0] == 20*) GOTO 0x007D
     0x0073 [0x1D] PRINT_EVENT_MESSAGE(message_id=9320*)
    → "Come again soon, kupo!"
     0x0076 [0x23] WAIT_FOR_DIALOG_INTERACTION
     0x0077 [0x06] ExtData[1]->WorkLocal[3] = 0
     0x007A [0x01] GOTO 0x009F
     0x007D [0x02] IF !(Work_Zone[0] >= 20*) GOTO 0x009C
     0x0085 [0x03] ExtData[1]->WorkLocal[4] = Work_Zone[0]
     0x008A [0x9D] Work_Zone_1700[22] = 0x0116[ExtData[1]->WorkLocal[4]] // Read WORD
     0x0092 [0x1D] PRINT_EVENT_MESSAGE(message_id=9317*)
    → "If so, then I require that you trade me the following all at once in exchange for the $30."
     0x0095 [0x23] WAIT_FOR_DIALOG_INTERACTION
     0x0096 [0x1A] CALL_SUBROUTINE(address=0x00A4)
     0x0099 [0x01] GOTO 0x009F
     0x009C [0x06] ExtData[1]->WorkLocal[3] = 0
     0x009F [0x01] GOTO 0x0014
     0x00A4 [0x03] ExtData[1]->WorkLocal[13] = ExtData[1]->WorkLocal[4]
     0x00A9 [0x14] ExtData[1]->WorkLocal[13] *= 8*
     0x00AE [0x07] ExtData[1]->WorkLocal[13] += 2*
     0x00B3 [0x9D] ExtData[1]->WorkLocal[16] = 0x0146[ExtData[1]->WorkLocal[13]] // Read WORD
     0x00BB [0x03] ExtData[1]->WorkLocal[13] = ExtData[1]->WorkLocal[4]
     0x00C0 [0x14] ExtData[1]->WorkLocal[13] *= 8*
     0x00C5 [0x03] ExtData[1]->WorkLocal[14] = 0*
     0x00CA [0x03] ExtData[1]->WorkLocal[24] = 0*
     0x00CF [0x02] IF !(ExtData[1]->WorkLocal[14] >= ExtData[1]->WorkLocal[16]) GOTO 0x0115
     0x00D7 [0x9D] Work_Zone_1700[23] = 0x0266[ExtData[1]->WorkLocal[13]] // Read WORD
     0x00DF [0x9D] Work_Zone_1700[24] = 0x0386[ExtData[1]->WorkLocal[13]] // Read WORD
     0x00E7 [0x0B] ExtData[1]->WorkLocal[24]++
     0x00EA [0x0B] ExtData[1]->WorkLocal[13]++
     0x00ED [0x02] IF !(ExtData[1]->WorkLocal[24] == ExtData[1]->WorkLocal[16]) GOTO 0x00FC
     0x00F5 [0x48] [System] [9319*]:
    → "$ $0 ."
     0x00F8 [0x23] WAIT_FOR_DIALOG_INTERACTION
     0x00F9 [0x01] GOTO 0x010F
     0x00FC [0x02] IF !(ExtData[1]->WorkLocal[24] == 4*) GOTO 0x010B
     0x0104 [0x48] [System] [9319*]:
    → "$ $0 ."
     0x0107 [0x23] WAIT_FOR_DIALOG_INTERACTION
     0x0108 [0x01] GOTO 0x010F
     0x010B [0x48] [System] [9318*]:
    → "$ $0 ."
     0x010E [0x23] WAIT_FOR_DIALOG_INTERACTION
     0x010F [0x0B] ExtData[1]->WorkLocal[14]++
     0x0112 [0x01] GOTO 0x00CF
     0x0115 [0x1B] RETURN
# Dead code (unreachable instructions):
     0x0248 [0x02] IF !(0x0A80 == 0x0180) GOTO 0x8001
     0x0250 [0x01] GOTO 0x0180
     0x0253 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2149679105/0x80218001))
     0x0258 [0x02] IF !(0x0A80 == 0x0180) GOTO 0x8001
     0x0260 [0x01] GOTO 0x0180
     0x0263 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2149744641/0x80228001))
     0x0268 [0x23] WAIT_FOR_DIALOG_INTERACTION
     0x0269 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2149941284/0x80258024))
     0x026E [0x01] GOTO 0x0180
     0x0271 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0276 [0x22] ENTITY_HIDE_FLAG(enabled=0x80)
     0x0278 [0x26] DEPRECATED_YIELD
     0x0279 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581991/0x80018027))
     0x027E [0x01] GOTO 0x0180
     0x0281 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0286 [0x28] REQ_SET_WITH_CONDITIONS(priority=0x80, target_entity=Unknown NPC (ID: 2150268969/0x802A8029), tag_num=0x2B)
     0x028D [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581996/0x8001802C))
     0x0292 [0x01] GOTO 0x0180
     0x0295 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2150465570/0x802D8022))
     0x029A [0x2E] SET_CLI_EVENT_CANCEL_FLAGS()
     0x029B [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581999/0x8001802F))
     0x02A0 [0x01] GOTO 0x0180
     0x02A3 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2149810177/0x80238001))
     0x02A8 [0x30] SET_UCOFF_CONTINUE_ZERO()
     0x02A9 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147582001/0x80018031))
     0x02AE [0x01] GOTO 0x0180
     0x02B1 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x02B6 [0x32] ExtData[1]->MainSpeed = 0x3380 * 0.1
     0x02B9 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2150989876/0x80358034))
     0x02BE [0x01] GOTO 0x0180
     0x02C1 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x02C6 [0x36] SET_ENTITY_EVENT_POSITION(pos_x=0x3780, pos_z=0x3880, pos_y=0x0180)
     0x02CD [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x02D2 [0x01] GOTO 0x0180
     0x02D5 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2151317561/0x803A8039))
     0x02DA [0x01] GOTO 0x0180
     0x02DD [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x02E2 [0x01] GOTO 0x0180
     0x02E5 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2151383097/0x803B8039))
     0x02EA [0x01] GOTO 0x0180
     0x02ED [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x02F2 [0x01] GOTO 0x0180
     0x02F5 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2151448633/0x803C8039))
     0x02FA [0x01] GOTO 0x0180
     0x02FD [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0302 [0x01] GOTO 0x0180
     0x0305 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2151514169/0x803D8039))
     0x030A [0x01] GOTO 0x0180
     0x030D [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0312 [0x01] GOTO 0x0180
     0x0315 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2151579705/0x803E8039))
     0x031A [0x01] GOTO 0x0180
     0x031D [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0322 [0x01] GOTO 0x0180
     0x0325 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2151710783/0x8040803F))
     0x032A [0x01] GOTO 0x0180
     0x032D [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0332 [0x01] GOTO 0x0180
     0x0335 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2151776319/0x8041803F))
     0x033A [0x01] GOTO 0x0180
     0x033D [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0342 [0x01] GOTO 0x0180
     0x0345 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2151841855/0x8042803F))
     0x034A [0x01] GOTO 0x0180
     0x034D [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0352 [0x01] GOTO 0x0180
     0x0355 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2151972931/0x80448043))
     0x035A [0x01] GOTO 0x0180
     0x035D [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0362 [0x01] GOTO 0x0180
     0x0365 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2152038467/0x80458043))
     0x036A [0x01] GOTO 0x0180
     0x036D [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0372 [0x01] GOTO 0x0180
     0x0375 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2152104003/0x80468043))
     0x037A [0x01] GOTO 0x0180
     0x037D [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0382 [0x01] GOTO 0x0180
     0x0385 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147647490/0x80028002))
     0x038A [0x10] 0x0280 <<= 0x0180
     0x038F [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0394 [0x01] GOTO 0x0280
     0x0397 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147647490/0x80028002))
     0x039C [0x01] GOTO 0x0180
     0x039F [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x03A4 [0x01] GOTO 0x0A80
     0x03A7 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147647490/0x80028002))
     0x03AC [0x02] IF !(0x0280 == 0x0180) GOTO 0x8001
     0x03B4 [0x01] GOTO 0x0280
     0x03B7 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147647490/0x80028002))
     0x03BC [0x02] IF !(0x0180 == 0x0180) GOTO 0x8001
     0x03C4 [0x01] GOTO 0x0280
     0x03C7 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147647490/0x80028002))
     0x03CC [0x01] GOTO 0x0180
     0x03CF [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x03D4 [0x01] GOTO 0x0280
     0x03D7 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147647490/0x80028002))
     0x03DC [0x02] IF !(0x0180 == 0x0180) GOTO 0x8001
     0x03E4 [0x01] GOTO 0x0280
     0x03E7 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147647490/0x80028002))
     0x03EC [0x01] GOTO 0x0180
     0x03EF [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x03F4 [0x01] GOTO 0x0280
     0x03F7 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581954/0x80018002))
     0x03FC [0x01] GOTO 0x0180
     0x03FF [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0404 [0x01] GOTO 0x0280
     0x0407 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581954/0x80018002))
     0x040C [0x01] GOTO 0x0180
     0x040F [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0414 [0x01] GOTO 0x0280
     0x0417 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581954/0x80018002))
     0x041C [0x01] GOTO 0x0180
     0x041F [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0424 [0x01] GOTO 0x0280
     0x0427 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581954/0x80018002))
     0x042C [0x01] GOTO 0x0180
     0x042F [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0434 [0x01] GOTO 0x0280
     0x0437 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581954/0x80018002))
     0x043C [0x01] GOTO 0x0180
     0x043F [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0444 [0x01] GOTO 0x0280
     0x0447 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581954/0x80018002))
     0x044C [0x01] GOTO 0x0180
     0x044F [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0454 [0x01] GOTO 0x0280
     0x0457 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581954/0x80018002))
     0x045C [0x01] GOTO 0x0180
     0x045F [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0464 [0x01] GOTO 0x0280
     0x0467 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581954/0x80018002))
     0x046C [0x01] GOTO 0x0180
     0x046F [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0474 [0x01] GOTO 0x0280
     0x0477 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581954/0x80018002))
     0x047C [0x01] GOTO 0x0180
     0x047F [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0484 [0x01] GOTO 0x0280
     0x0487 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581954/0x80018002))
     0x048C [0x01] GOTO 0x0180
     0x048F [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0494 [0x01] GOTO 0x0280
     0x0497 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581954/0x80018002))
     0x049C [0x01] GOTO 0x0180
     0x049F [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
```
