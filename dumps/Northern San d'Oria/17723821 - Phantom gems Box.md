# 17723821 - Phantom gems Box

## Common Data

| Field            | Value                         |
|------------------|-------------------------------|
| Zone             | Northern San d'Oria (ID: 231) |
| Block Size       | 560 bytes                     |
| Total Events     | 2                             |
| References Count | 40                            |

## List of Events

| Event ID              | Entrypoint   |   Size |   Instructions |
|-----------------------|--------------|--------|----------------|
| [65535](#event-65535) | 0x0000       |      1 |              1 |
| [3002](#event-3002)   | 0x0001       |    373 |             71 |

## DAT References (imed_data)

|   Index | Hex Value   |   Dec Value |
|---------|-------------|-------------|
|       0 | 0x000A      |          10 |
|       1 | 0x0000      |           0 |
|       2 | 0x001B      |          27 |
|       3 | 0x0001      |           1 |
|       4 | 0x001C      |          28 |
|       5 | 0x001D      |          29 |
|       6 | 0x001E      |          30 |
|       7 | 0x47C0      |       18368 |
|       8 | 0x47C1      |       18369 |
|       9 | 0x001F      |          31 |
|      10 | 0x000F      |          15 |
|      11 | 0x0010      |          16 |
|      12 | 0x47C2      |       18370 |
|      13 | 0x09A4      |        2468 |
|      14 | 0x09A6      |        2470 |
|      15 | 0x09A5      |        2469 |
|      16 | 0x09A7      |        2471 |
|      17 | 0x09A8      |        2472 |
|      18 | 0x09A9      |        2473 |
|      19 | 0x09AA      |        2474 |
|      20 | 0x09AB      |        2475 |
|      21 | 0x09AC      |        2476 |
|      22 | 0x09F1      |        2545 |
|      23 | 0x09F2      |        2546 |
|      24 | 0x09FC      |        2556 |
|      25 | 0x09FD      |        2557 |
|      26 | 0x0A23      |        2595 |
|      27 | 0x0A3B      |        2619 |
|      28 | 0x0B6B      |        2923 |
|      29 | 0x0B6C      |        2924 |
|      30 | 0x0B6D      |        2925 |
|      31 | 0x0BAB      |        2987 |
|      32 | 0x0BAC      |        2988 |
|      33 | 0x0C71      |        3185 |
|      34 | 0x0C72      |        3186 |
|      35 | 0x0C73      |        3187 |
|      36 | 0x0C74      |        3188 |
|      37 | 0x0CBD      |        3261 |
|      38 | 0x0D1C      |        3356 |
|      39 | 0x0D35      |        3381 |

## String References

- **18368**: Select a phantom gem to receive.
- **18369**: Which would you like? ($31 left) [3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./Never mind.]
- **18370**: Receive the $3? [Yes./No.]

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

### Event 3002

#### Metadata

| Field        | Value     |
|--------------|-----------|
| Entrypoint   | 0x0001    |
| Data Size    | 373 bytes |
| Instructions | 44        |

```
      00 01 02 03 04 05 06 07  08 09 0A 0B 0C 0D 0E 0F
      -- -- -- -- -- -- -- --  -- -- -- -- -- -- -- --
0000:    03 01 00 02 10 03 04  00 03 10 2C F8 FF FF 7F   ..........,....
0010: F8 FF FF 7F 6F 70 65 6E  1C 00 80 03 00 00 01 80  ....open........
0020: 3C 00 00 02 80 03 80 3C  00 00 04 80 03 80 3C 00  <......<......<.
0030: 00 05 80 03 80 3C 00 00  06 80 03 80 03 06 00 01  .....<..........
0040: 80 48 07 80 23 03 02 00  01 80 03 05 00 02 80 0C  .H..#...........
0050: 05 00 02 02 00 05 00 05  85 00 3E 01 00 02 00 78  ..........>....x
0060: 00 9D 0A F6 00 03 00 02  00 02 80 9D 0F 36 01 03  .............6..
0070: 00 02 00 02 80 01 7F 00  3C 00 00 02 00 03 80 0B  ........<.......
0080: 02 00 01 52 00 03 17 17  04 00 24 08 80 06 00 00  ...R......$.....
0090: 00 25 02 00 10 09 80 00  A2 00 03 01 10 01 80 01  .%..............
00A0: B9 00 03 06 00 00 10 40  01 80 0A 80 01 10 00 10  .......@........
00B0: 40 0B 80 09 80 01 10 03  80 02 01 10 01 80 00 C4  @...............
00C0: 00 01 F4 00 9D 0A F6 00  02 10 00 10 02 80 24 0C  ..............$.
00D0: 80 03 80 01 80 25 02 00  10 01 80 00 E1 00 01 F4  .....%..........
00E0: 00 02 00 10 03 80 00 F4  00 03 01 10 01 80 01 45  ...............E
00F0: 00 01 F4 00 21 00 0D 80  0E 80 0F 80 10 80 11 80  ....!...........
0100: 12 80 13 80 14 80 15 80  16 80 17 80 18 80 19 80  ................
0110: 1A 80 1B 80 1C 80 1D 80  1E 80 1F 80 20 80 21 80  ............ .!.
0120: 22 80 23 80 24 80 25 80  26 80 27 80 01 80 01 80  ".#.$.%.&.'.....
0130: 01 80 01 80 01 80 02 10  03 10 04 10 05 10 06 10  ................
0140: 07 10 08 10 09 10 00 17  01 17 02 17 03 17 04 17  ................
0150: 05 17 06 17 07 17 08 17  09 17 0A 17 0B 17 0C 17  ................
0160: 0D 17 0E 17 0F 17 10 17  11 17 12 17 13 17 14 17  ................
0170: 15 17 16 17 01 80                                 ......          
```

#### Opcodes

```
  0: 0x0001 [0x03] ExtData[1]->WorkLocal[1] = Work_Zone[2]
  1: 0x0006 [0x03] ExtData[1]->WorkLocal[4] = Work_Zone[3]
  2: 0x000B [0x2C] CREATE_SCHEDULER_TASK: Create scheduler "open" with entities [EventEntity, EventEntity]
  3: 0x0018 [0x1C] WAIT(10* ticks)
  4: 0x001B [0x03] ExtData[1]->WorkLocal[0] = 0*
  5: 0x0020 [0x3C] SET_BIT_FLAG_CONDITIONAL(target_work_offset=ExtData[1]->WorkLocal[0], bit_index_work_offset=27*, condition_work_offset=1*)
  6: 0x0027 [0x3C] SET_BIT_FLAG_CONDITIONAL(target_work_offset=ExtData[1]->WorkLocal[0], bit_index_work_offset=28*, condition_work_offset=1*)
  7: 0x002E [0x3C] SET_BIT_FLAG_CONDITIONAL(target_work_offset=ExtData[1]->WorkLocal[0], bit_index_work_offset=29*, condition_work_offset=1*)
  8: 0x0035 [0x3C] SET_BIT_FLAG_CONDITIONAL(target_work_offset=ExtData[1]->WorkLocal[0], bit_index_work_offset=30*, condition_work_offset=1*)
  9: 0x003C [0x03] ExtData[1]->WorkLocal[6] = 0*
 10: 0x0041 [0x48] [System] [18368*]:
    → "Select a phantom gem to receive."
 11: 0x0044 [0x23] WAIT_FOR_DIALOG_INTERACTION
 12: 0x0045 [0x03] ExtData[1]->WorkLocal[2] = 0*
 13: 0x004A [0x03] ExtData[1]->WorkLocal[5] = 27*
 14: 0x004F [0x0C] ExtData[1]->WorkLocal[5]--
 15: 0x0052 [0x02] IF !(ExtData[1]->WorkLocal[2] > ExtData[1]->WorkLocal[5]) GOTO 0x0085
 16: 0x005A [0x3E] IF !(ExtData[1]->WorkLocal[1] bit ExtData[1]->WorkLocal[2]) GOTO 0x0078
 17: 0x0061 [0x9D] IF (0xF6) ExtData[1]->WorkLocal[2] = ExtData[1]->WorkLocal[3] // extra=0x8002
 18: 0x006B [0x9D] Table[0x0136] = ExtData[1]->WorkLocal[3] // p3=ExtData[1]->WorkLocal[2], p4=0x8002
 19: 0x0075 [0x01] GOTO 0x007F
 20: 0x0078 [0x3C] SET_BIT_FLAG_CONDITIONAL(target_work_offset=ExtData[1]->WorkLocal[0], bit_index_work_offset=ExtData[1]->WorkLocal[2], condition_work_offset=1*)

SUBROUTINE_007F:
 21: 0x007F [0x0B] ExtData[1]->WorkLocal[2]++
 22: 0x0082 [0x01] GOTO 0x0052
 23: 0x0085 [0x03] Work_Zone_1700[23] = ExtData[1]->WorkLocal[4]
 24: 0x008A [0x24] CREATE_DIALOG(message_id=18369*, default_option=ExtData[1]->WorkLocal[6], option_flags=ExtData[1]->WorkLocal[0])
    → "Which would you like? ($31 left) [3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./$3./Never mind.]"
 25: 0x0091 [0x25] WAIT_DIALOG_SELECT()
 26: 0x0092 [0x02] IF !(Work_Zone[0] == 31*) GOTO 0x00A2
 27: 0x009A [0x03] Work_Zone[1] = 0*
 28: 0x009F [0x01] GOTO 0x00B9
 29: 0x00A2 [0x03] ExtData[1]->WorkLocal[6] = Work_Zone[0]
 30: 0x00A7 [0x40] SET_BIT_WORK_RANGE(start_bit=0*, end_bit=15*, target=Work_Zone[1], source=Work_Zone[0])
 31: 0x00B0 [0x40] SET_BIT_WORK_RANGE(start_bit=16*, end_bit=31*, target=Work_Zone[1], source=1*)

SUBROUTINE_00B9:
 32: 0x00B9 [0x02] IF !(Work_Zone[1] == 0*) GOTO 0x00C4
 33: 0x00C1 [0x01] GOTO 0x00F4
 34: 0x00C4 [0x9D] IF (0xF6) Work_Zone[0] = Work_Zone[2] // extra=0x8002
 35: 0x00CE [0x24] CREATE_DIALOG(message_id=18370*, default_option=1*, option_flags=0*)
    → "Receive the $3? [Yes./No.]"
 36: 0x00D5 [0x25] WAIT_DIALOG_SELECT()
 37: 0x00D6 [0x02] IF !(Work_Zone[0] == 0*) GOTO 0x00E1
 38: 0x00DE [0x01] GOTO 0x00F4
 39: 0x00E1 [0x02] IF !(Work_Zone[0] == 1*) GOTO 0x00F4
 40: 0x00E9 [0x03] Work_Zone[1] = 0*
 41: 0x00EE [0x01] GOTO 0x0045

SUBROUTINE_00F4:
 42: 0x00F4 [0x21] END_EVENT
 43: 0x00F5 [0x00] END_REQSTACK()
```

#### Data or dead code:

```
# Dead code (unreachable instructions):
     0x00F1 [0x01] GOTO 0x00F4
# Dead code (unreachable instructions):
     0x00F6 [0x0D] 0x0E80 &= 0x0F80
     0x00FB [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2148630544/0x80118010))
     0x0100 [0x12] 0x1380 = rand()
     0x0103 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2148892692/0x80158014))
     0x0108 [0x16] 0x1780 = sin(0x1880) * 0x1980
     0x010F [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2149285914/0x801B801A))
     0x0114 [0x1C] WAIT(0x1D80 ticks)
     0x0117 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2149548062/0x801F801E))
     0x011C [0x20] SET_CLI_EVENT_UC_FLAG: Unknown flag value 0x80
     0x011E [0x21] END_EVENT
     0x011F [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2149810210/0x80238022))
     0x0124 [0x24] CREATE_DIALOG(message_id=0x2580, default_option=0x2680, option_flags=0x2780)
     0x012B [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 2147581953/0x80018001))
     0x0130 [0x01] GOTO 0x0180
     0x0133 [0x80] LOAD_WAIT(entity=Unknown NPC (ID: 268599297/0x10028001))
     0x0138 [0x03] 0x0410 = 0x0510
     0x013D [0x10] Work_Zone[6] <<= Work_Zone[7]
     0x0142 [0x08] 0x0910 -= ExtData[1]->WorkLocal[16]
     0x0147 [0x17] Work_Zone_1700[1] = cos(Work_Zone_1700[2]) * Work_Zone_1700[3]
     0x014E [0x04] DEPRECATED_NOP(unused=0x0517)
     0x0151 [0x17] Work_Zone_1700[6] = cos(Work_Zone_1700[7]) * Work_Zone_1700[8]
     0x0158 [0x09] 0x0A17 |= (1 << 0x0B17)
     0x015D [0x17] Work_Zone_1700[12] = cos(Work_Zone_1700[13]) * Work_Zone_1700[14]
     0x0164 [0x0F] Work_Zone[23] ^= Work_Zone_Memorize[23]
     0x0169 [0x17] Work_Zone_1700[18] = cos(Work_Zone_1700[19]) * Work_Zone_1700[20]
     0x0170 [0x15] 0x1617 /= 0x0117
```
