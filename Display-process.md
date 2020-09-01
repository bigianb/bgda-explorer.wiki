Notes about how the display is built

Code references are to SLES_506.72

0x2002c0 buildDisplayDMAProgram

        builds a DMA sequence which copies the back buffer to the frame buffer.
        Program is written to 0x63fce0
        c334(gp) is set to the address of the RGBA value
        c338(gp) is set to the address of the value for FRAME1
        c33c(gp) is set to the address of the FIX alpha value
        
        Source texture base is 0xA0000, width of 1280 and height of 512
        
        destination is 640 wide by 256 tall
        
0x201a50 displayFrameBuf

        uses the DMA program built by buildDisplayDMAProgam() to copy the back buffer to the frame buffer.
        FRAME1 is set to base address of 0, 640 wide
        