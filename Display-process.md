Notes about how the display is built

Code references are to SLES_506.72

# Overview

In general, content is drawn to the framebuffer at address `0xA0000` in the GS memory.
On vblank this is copied over to the display buffer which is located at address 0 in the GS memory.

The actual copy is performed by lots of 64x64 pixel sprites and the display is down-scaled by a factor of 2
in each direction during the copy. The back buffer is 1280x512 and it is scaled to a destination of 640x256.

Whilst the back buffer is one large texture, the copy function sets the base buffer to `0xb4000` when copying the
right hand side of the screen ... I guess that is more efficient on the hardware ... it did used to trick some
emulators into rendering only the left hand half of the screen though as they did not recognise the second texture
base as an offset into the first texture.

## Interlacing

Some parts of the game are interlaced and some are not ... generally when a video is playing such as in the
background of the menu screen, interlacing is disabled.

`a4d0(gp)` is the interlaced flag. 1 for interlaced, 0 for non-interlaced.

`bd18(gp)` is toggled between 0 and 1 in the vblank handler

`be14(gp)` is the opposite of `bd18(gp)`. It's used to calculate the y-offset when interlacing.

in `drawSprite 0x140eb0`, `be14(gp)` is used to add or subtract 1 from the y coordinate if it is odd
(the difference in fields is 2 because the frame buffer is scaled down by 2 during the transfer to the display buffer).
I don't really understand why the adjustment only happens for odd y values though.

# Progressive patching

If we're using bob de-interlacing then keeping `be14(gp)` at zero should stop the shaking with the smallest patch.

It's annoying though that the back buffer is scaled down before we see it. It also annoying that the y resolution is
half the x resolution.

We could patch `buildDisplayDMAProgam` to not scale the output (assuming we have enough GS memory free to hold the display buffer).
I think this is effectively what happens when we use 2x internal resolution in the Play! openGL driver.

From a performance perspective under emulation, we may wish to patch `buildDisplayDMAProgam` to just do the transfer as a single sprite.

# Details

## 0x2002c0 buildDisplayDMAProgram

builds a DMA sequence which copies the back buffer to the frame buffer and then clears the back buffer.
Program is written to `0x63fce0`

`c334(gp)` is set to the address of the RGBA value

`c338(gp)` is set to the address of the value for FRAME1

`c33c(gp)` is set to the address of the FIX alpha value

Source texture base is 0xA0000, width of 1280 and height of 512

destination is 640 wide by 256 tall
        
## 0x201a50 displayFrameBuf

uses the DMA program built by `buildDisplayDMAProgam()` to copy the back buffer to the frame buffer.
FRAME1 is set to base address of 0, 640 wide
        