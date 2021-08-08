# Bluetooth standard
each cell contains `service UUID` : `characteristic UUID` / `handle`
```
|               | service: charac / handle |
| ------------- | :----------------------- |
|               | 0xffff : 0x???? / 0x???? |
```
# Beurer scales
each cell contains `service UUID` : `characteristic UUID` / `handle`
```
|               | BF105                    | BF600                    | BF850                    | BF950                    |
| ------------- | :----------------------- | :----------------------- | :----------------------- | :----------------------- |
| SCALE_SETTING | 0xffff : 0x0000 / 0x???? | 0xfff0 : 0xfff1 / 0x???? |
| USER_LIST     | 0xffff : 0x0001 / 0x???? | 0xfff0 : 0xfff2 / 0x???? |
| INITIALS      | 0xffff : 0x0002 / 0x???? |                          |
| TARGET_WEIGHT | 0xffff : 0x0003 / 0x???? |                          |
|               | 0xffff : 0x???? / 0x???? | 0xfff0 : 0x???? / 0x???? |
|               | 0xffff : 0x???? / 0x???? | 0xfff0 : 0x???? / 0x???? |
|               | 0xffff : 0x???? / 0x???? | 0xfff0 : 0x???? / 0x???? |
|               | 0xffff : 0x???? / 0x???? | 0xfff0 : 0x???? / 0x???? |
|               | 0xffff : 0x???? / 0x???? | 0xfff0 : 0x???? / 0x???? |
```