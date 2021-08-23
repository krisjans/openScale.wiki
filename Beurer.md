# Bluetooth standard characteristics typically used by scales
```
| characteristic name          | service : characteristic |
| ---------------------------- | :----------------------- |
| MANUFACTURER_NAME_STRING     |  0x180a : 0x2a29         | 
| MODEL_NUMBER_STRING          |  0x180a : 0x2a24         |
| CURRENT_TIME                 |  0x1805 : 0x2a2b         |
| BATTERY_LEVEL                |  0x180f : 0x2a19         |
|                              |                          |
| USER_CONTROL_POINT           |  0x181c : 0x2a9f         |
| USER_AGE                     |  0x181c : 0x2a80         |
| USER_DATE_OF_BIRTH           |  0x181c : 0x2a85         |
| USER_GENDER                  |  0x181c : 0x2a8c         |
| USER_HEIGHT                  |  0x181c : 0x2a8e         |
| CHANGE_INCREMENT             |  0x181c : 0x2a99         |
|                              |                          |
| BODY_COMPOSITION_MEASUREMENT |  0x181b : 0x2a9c         |
| WEIGHT_MEASUREMENT           |  0x181d : 0x2a9d         |
```
# Beurer scales
each cell contains `service UUID` : `characteristic UUID`
```
|                  | BF105           | BF600           | BF850           | BF950           | Silvercrest SBF77 |
| ---------------- | :-------------- | :-------------- | :-------------- | :-------------- | :---------------- |
| ?SCALE_SETTING   | 0xffff : 0x0000 | 0xfff0 : 0xfff1 | 0xfff0 : 0xfff1 | 0xffff : 0x0000 | 0xffff : 0x0000   |
| USER_LIST        | 0xffff : 0x0001 | 0xfff0 : 0xfff2 | 0xfff0 : 0xfff2 | 0xffff : 0x0001 | 0xffff : 0x0001   |
| INITIALS         | 0xffff : 0x0002 |                 | 0xfff0 : 0xfff6 | 0xffff : 0x0002 | 0xffff : 0x0002   |
| ?TARGET_WEIGHT   | 0xffff : 0x0003 |                 |                 | 0xffff : 0x0003 | 0xffff : 0x0003   |
| ACTIVITY_LEVEL   | 0xffff : 0x0004 | 0xfff0 : 0xfff3 | 0xfff0 : 0xfff3 | 0xffff : 0x0004 | 0xffff : 0x0004   |
| TAKE_MEASUREMENT | 0xffff : 0x0006 | 0xfff0 : 0xfff4 | 0xfff0 : 0xfff4 | 0xffff : 0x0006 | 0xffff : 0x0006   |
| ?REFER_WEIGHT_BF | 0xffff : 0x000b | 0xfff0 : 0xfff5 | 0xfff0 : 0xfff5 | 0xffff : 0x000b | 0xffff : 0x000b   |
```