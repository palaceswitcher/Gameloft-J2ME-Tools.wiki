# Gameloft BSprite Format

**THIS DOCUMENT IS CURRENTLY UNFINISHED & MESSY**

*Last updated 2025-4-23*

Gameloft generally used the BSprite format for their games, and were created with [AuroraGT](https://github.com/SmithGoll/dia_data/tree/main/AuroraGT), which is the source of most of this documentation. This document goes over BSprite v3 in particular.

BSprites contain both bitmap sprite data and animation data. Bitmap data can be represented as either indexed or direct pixel data of varying bit depth and can optionally be compressed with RLE.

## Color Formats

These are the formats colors can be represented with. 

- RGBA8888 (4 bytes per color)
- RGB888 (3 bytes per color, no alpha, not supported by all games)
- RGB444 (2 bytes per color
- ARGB1555 (2 bytes per color)
- RGB565 (2 bytes per color, no alpha)
- RGB332 (1 byte per color, no alpha, not supported by all games)

## Data Formats

These are all the possible representations of bitmap data. Please note that many of these may be unsupported by certain games as implementations of this format may be cut down for the game's needs. Unattested formats are formats that do not have known use in a game and don't have known identifiers (SEE BELOW, [ADD LINK]).

|Format|Depth|Attested|
|-|-|-|
|1-bit indexed|1 bit per pixel|Yes
|2-bit indexed|2bpp|Yes
|3-bit indexed|3bpp|No
|4-bit indexed|4bpp|Yes
|5-bit indexed|5bpp|No
|6-bit indexed|6bpp|No
|7-bit indexed|7bpp|No
|8-bit indexed|8bpp|Yes
|6-bit indexed RLE|6bpp, RLE-compressed|No
|7-bit indexed RLE|7bpp, RLE-compressed|Yes
|8-bit indexed RLE|8bpp, RLE-compressed|Yes
|6-bit alpha + 8-bit indexed RLE|8bpp, RLE-compressed|No
|7-bit alpha + 8-bit indexed RLE|8bpp, RLE-compressed|Unknown
|8-bit alpha + 8-bit indexed RLE|8bpp, RLE-compressed|Unknown
|5-bit alpha + 3-bit indexed|8bpp|No
|3-bit alpha + 5-bit indexed|8bpp|No
|8-bit alpha + 6-bit indexed|16bpp?|No
|8-bit alpha + 7-bit indexed|16bpp?|No
|8-bit alpha + 8-bit indexed|16bpp?|No
|Raw|8bpp?|Unknown
|GIF Data|N/A|No

## Structure

|Field|Size|Type|Description
|-|-|-|-|
|Signature|6 bytes|binary|File signature, is always `DF 03 01 01 01 01`.
|Sprite Count|2 bytes|int16|Amount of sprites
|Sprite Dimensions|2 * {Sprite Count} bytes|int8[2] array|The width and height of each sprite in pairs
|Subsprite Count|2 bytes|int16|Amount of defined subsprites
|Subsprite Definitions|4 * {Subsprite Count}|struct array|Every defined subsprite (SEE BELOW)
|Unknown Count|2 bytes|int16||
|Unknown Struct|4 * {Unknown Count} bytes|int16[2] array|Unknown, first member is treated as padded int8|
|Unknown Count 2|2 bytes|int16||
|Unknown Struct 2|5 * {Unknown Count 2} bytes|struct array||
|Unknown Count 3|2 bytes|int16||
|Unknown Struct 3|4 * {Unknown Count 3} bytes|int16[2] array||
|Palette Format|2 bytes|int16|Color format code of the palette (see [below](#palette-format-codes))
|Palette Count|1 byte|int8|Number of palettes, up to 16|
|Palette Size|1 byte|int8|Size of each palette|
|Palette Data|(2 or 4) * 16 * {Palette Size} bytes|struct|A 2D array of each palette. Each color is 16 bits wide unless the palette is in ARGB8888 format, making each color 32 bits wide
|Bit Depth|2 bytes|int16|The bitmap format of the sprite (see [below](#bitmap-format-codes))
|Bitmap Data|variable|Minimal Pack|Bitmap data, stored as a minimal pack (see [here](https://github.com/palaceswitcher/Gameloft-J2ME-Tools/wiki/Asset-Pack-Format#minimal-size-format))

### Subsprite Definition

- `0x0`: Dimensions Index
- `0x1`: X Position in image
- `0x2`: Y Position in image
- `0x3`: Transformation flags. Bit 0 is for vertical mirroring and bit 1 is for horizontal mirroring

### Palette Format Codes

`0x8888`: ARGB8888  
`0x4444`: ARGB4444  
`0x5515`: ARGB1555  
`0x6505`: RGB565  

## Bitmap Format

Bitmaps are palette-indexed, and can be 1-bit, 2-bit, 4-bit, or 8-bit in depth. They can be either raw or compressed via RLE, with RLE compression being exclusive to the 8-bit format.

### Bitmap Format Codes

`0x1600`: 4-bit (Uncompressed)  
`0x0400`: 2-bit (Uncompressed)  
`0x0200`: 1-bit (Uncompressed)  
`0x5602`: 8-bit (Uncompressed)  
`0x56F2`: 8-bit (RLE Compressed)  
`0x27F1`: 7-bit (RLE Compressed)

## RLE Format 1

RLE consists of sets of repeat tags occasionally interrupted by "stop" tags that are followed by a specified length of uncompressed bytes. The only distinction between the two is that "stop" tags have their 7th bit set, so a certain value can only repeat with one tag 127 times and only 127 uncompressed bytes can repeat after a tag. The count values for both is equal to the tag value itself, minus the 7th bit.

### RLE Format 1 Example

Compressed: `04 1C 82 23 22`  
Uncompressed: `1C 1C 1C 1C 23 22`

## RLE Format 2

This is essentially a more limited, inverted version of the previous format. All bytes are assumed to be uncompressed, and are interrupted by occasional RLE tags that have their 7th bit set. This does not allow values over 128 for bitmap data, since they are treated as RLE tags, so this format effectively makes bitmaps 7-bit.

### RLE Format 2 Example

Compressed: `14 5A 28 85 34 06`  
Compressed: `14 5A 28 34 34 34 34 34 06`
