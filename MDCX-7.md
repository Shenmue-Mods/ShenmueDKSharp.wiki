# MDCX/7
## Header
| Position | Length | Value | Description |
| ------------- | ------------- | ------------- | ------------- |
| 0x00 | 0x04 | 0x4D444358 (MDCX) | MDCX Identifier |
| 0x04 | 0x04 | - | TEX7 Offset |
| 0x08 | 0x04 | - | Offset to first MDCX Entry |
| 0x0C | 0x04 | - | Count of texture entries |

### MDCX Entry
| Position | Length | Description |
| ------------- | ------------- | ------------- |
| 0x40 | 0x04 | MDCX Identifier |
| 0x44 | 0x40 | 4x4 Matrix |
| 0x84 | 0x04 | Count of some Entries |
| 0x88 | 0x08 * Count | Entries |
| 0x?? | 0x?? | Optional other tokens |