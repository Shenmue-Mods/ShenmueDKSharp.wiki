The MT7 format is a container for multiple sub formats.

# MT7 Types/Formats
| Type | Description |
| ------------- | ------------- |
| [MDCX/7](https://github.com/philyeahz/ShenmueDKSharp/wiki/MDCX-7) | Character Model |
| MDLX/7 | Map Geometry |
| MDOX/7 | Map Geometry |
| MDPX/7 | Static Prop Models |
| MDHX/7 | MDCX Node's for Hand models |

# Texture Dictionary
Often there is an texture dictionary present with the some information about the texture and the texture id/name.

## Texture Entry (16 Bytes)
| Position | Length | Description |
| ------------- | ------------- | ------------- |
| 0x00 | 0x02 | Width |
| 0x02 | 0x02 | Height |
| 0x04 | 0x04 | Unknown |
| 0x08 | 0x04 | Unknown |
| 0x0C | 0x04 | Entry Index |

### Texture Name Entry (8 Bytes)
These texture names come after the texture entries.

| Position | Length | Description |
| ------------- | ------------- | ------------- |
| 0x00 | 0x04 | ID |
| 0x04 | 0x04 | Name |

# Node Location Dictionary
Sometimes there is an dictionary with some of the node locations. I would ignore those and just use the first root node and go by the normal node tree structure.

## Node Dictionary Entry
| Position | Length | Description |
| ------------- | ------------- | ------------- |
| 0x00 | 0x04 | Offset |

# MT7 Node (64 Bytes)
Each node holds the transform values and the node structure.
Also if the node has an mesh an XB01 offset is also present.

| Position | Length | Description |
| ------------- | ------------- | ------------- |
| 0x00 | 0x04 | ID or some flags |
| 0x04 | 0x0C | Translate (X,Y,Z) |
| 0x10 | 0x0C | Rotation (X,Y,Z) |
| 0x1C | 0x0C | Scale (X,Y,Z) |
| 0x28 | 0x04 | XB01 Offset |
| 0x2C | 0x04 | Child Offset |
| 0x30 | 0x04 | Sibling Offset |
| 0x34 | 0x04 | Parent Offset |
| 0x38 | 0x08 | Reserved |

## Sub Nodes
In all formats except MDOX/7 and MDLX/7 there is an sub node present after the MT7 node.

# TXT7 (12 Bytes)
This segment holds the embedded textures for the model and is optional.
Often you don't get all the textures from the TXT7 segment, so always search for the texture ID/Name in other folders/files.

| Position | Length | Value | Description |
| ------------- | ------------- | ------------- | ------------- |
| 0x00 | 0x04 | 0x54585437 (TXT7) | TXT7 Identifier |
| 0x04 | 0x04 | - | TXT7 Size |
| 0x04 | 0x04 | - | TXT7 Entry Count |

## TXT7 Texture Offset Entry

| Position | Length | Description |
| ------------- | ------------- | ------------- |
| 0x00 | 0x04 | Offset |

## TXT7 Texture Name Entry
These texture names come after the texture entries.

| Position | Length | Description |
| ------------- | ------------- | ------------- |
| 0x00 | 0x04 | Texture ID |
| 0x04 | 0x04 | Texture Name |

# XB01
This segment is for the mesh data and holds the faces (strips) for the mesh and the vertices themself.

| Position | Length | Value | Description |
| ------------- | ------------- | ------------- | ------------- |
| 0x00 | 0x04 | 0x58423031 (XB01) | XB01 Identifier |
| 0x18 | 0x04 | - | Offset to first XB01 group |
| 0x1C | 0x04 | - | Offset to vertices (or size of strips) |

# FACE
This segment is only present in character models (MDCX/7).

# CLSG
This segment is only present in character models (MDCX/7).



# Tokens
| Identifier | Value | Value (Endianess Flip) | Description |
| ------------- | ------------- | ------------- | ------------- |
| MDCX | 0x4D444358 | 0x5843444D | Character Model (+sub_004CD570) |
| MDC7 | 0x4D444337 | 0x3743444D | Character Model (+sub_004CD570) |
| MDLX | 0x4D444C58 | 0x584C444D | Map "Skybox" Geometry |
| MDL7 | 0x4D444C37 | 0x374C444D | Map "Skybox" Geometry |
| MDOX | 0x4D444F58 | 0x584F444D | Map Geometry |
| MDO7 | 0x4D444F37 | 0x374F444D | Map Geometry |
| MDPX | 0x4D445058 | 0x5850444D | Static Models (Props) |
| MDP7 | 0x4D445037 | 0x3750444D | Static Models (Props) |
| MDHX | 0x4D444858 | 0x5848444D | MDCX SubNode for Hands |
| MDH7 | 0x4D444837 | 0x3748444D | MDC7 SubNode for Hands |
| TXT7 | 0x54585437 | 0x37545854 | Texture |
| XB01 | 0x58423031 | 0x31304258 | Mesh Data |
| WBTR | 0x57425452 | 0x52544257 | Skin Weight ? |
| WVTX | 0x57565458 | 0x58545657 | Skin Weight Vertex |
| WEVL | 0x5745564C | 0x4C564557 | Skin Weight ? |
| WIDX | 0x57494458 | 0x58444957 | Skin Weight ? |
| FACE | 0x46414345 | 0x45434146 | - |
| CLSG | 0x434C5347 | 0x47534C43 | - |
| FACX | 0x46414358 | 0x58434146 | - |
| CLSX | 0x434C5358 | 0x58534C43 | - |
| LIGT | 0x4C494754 | 0x5447494C | - |
| MAI  | 0x4D414920 | 0x2049414D | - |
| SVMD | 0x53564D44 | 0x444D5653 | - |
| SHDS | 0x53484453 | 0x53444853 | - |
| USE  | 0x55534520 | 0x20455355 | - |
| fREe | 0x66524565 | 0x65455266 | - |
| VMPL | 0x564D504C | 0x4C504D56 | - |
| SHDM | 0x5348444D | 0x4D444853 | - |