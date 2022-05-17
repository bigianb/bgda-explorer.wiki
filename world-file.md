Each level is stored in a .gob file (same structure as a .lmp file). Within that gob there is a .world file which describes the level. The structure as best as it is known is described here.

In the representation below, all entries are little endian. ints are 32 bits, shorts are 16 and floats are 32 bit.

```C
struct world
{
    int numElements;
    int offset4;
    int val8;
    int valC;

    int numRows;
    int numCols;

    // Each cell can contain a number of height patches.
    // The HeightPatchList is a zero terminated array of shorts where each entry is an index
    // into pHeightPatches.
    HeightPatchList[numRows*numCols] heightPatchesPerCell;

    int numHeightPatches;
    HeightPatch* pHeightPatches;

    WorldElement* pElements;
    int unk_x28;
    int unk_x2c;

    int numCols_38;
    int numRows_38;
    short* p38Array;   // Each entry is interpreted as a byte

    int unk_3c, unk_40, unk_44, unk48;

    int len_x50;
    void* p_x50;

    int texMin;   // format is y0*100+x0
    int texMax;   // format is y1*100+x1

    void* p60;

    // Each entry is 2 integers.
    //    First one gives the offset into the texture file,
    //    Second one gives the length.
    //
    // Each row is 100 entries long.
    // The number of rows is given by the values in texMin and texMax.
    WorldTexTile[100][] pTexArray;

    float float68;
    void* p6c;
}
```

```C
struct WorldTexTile
{
    int offsetIntoTexFile;
    int length;
}
```

```C
struct WorldElement
{
    WorldVif* pVifData;
    int tex2;      
    int vifLen;    // in 16 byte units
    BBox bbox;
    int texId;         // 0x40 * texture number
    short texCellxy;  // y * 100 + x
    short posX, posY, posZ;
    short flags;      // bit 6 means negate y axis
    short cosAlpha;   // Rot flags if bit 0 of flags is set, fixed point, divide by 32767
    short sinAlpha;   // divide by 32767 to get real sine value
}
```

```C
struct BBox
{
    float x0,y0,z0,x1,y1,z1;
}
```

```C
// Height patches. Height data with position, rotation and base offset.
struct HeightPatch
{
    short a,b,c,d,e;
    HeightData* pHeightData;
    short flags;
    short x0, y0;
    short baseHeight;
    short cosAlpha;
    short sinAlpha;
}

struct HeightData
{
    int x;
    int y;
    int w;
    int h;
    short minHeight;
    short maxHeight;
    short[w*h] heights;
}