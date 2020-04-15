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

    int offset_x18;

    int count_x1c;
    int offset_x20;
}
```

