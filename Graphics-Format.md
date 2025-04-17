# Gameloft J2ME Graphics Format

*Last updated 2025-4-9*

Graphics are typically represented as optionally compressed, indexed bitmaps with palettes that can be one of 4 color formats: ARGB8888, ARGB4444, ARGB1555, or RGB565. The bitmaps themselves can be either 1-bit, 2-bits, 4-bits or 8-bits in depth, and can either be stored raw or compressed via RLE (7-bit or 8-bit only). The size of the palette is dependent on the bit depth of the bitmap, with the amount of colors per palette being 2 to the power of the bit width.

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
