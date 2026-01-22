# GRaCE

##  Description:
    GRaCE is a PAL-compatible video controller inspired by classic home
    computer custom chips of the 1980s such as the VIC-II from the C64
    and the VDC from C128. It provides several bitmap graphics modes,
    hardware sprites, palette-based color lookup for both the bitmap
    graphics as well as sprites, double-buffered framebuffers, collision
    detection for sprites against other sprites as well as background
    graphics, raster interrupts and a simple blitter engine.

##  Video Output:
    - PAL timing (15.6kHz, 50hz)
    - Analog RGB output to be used with external DAC such as R-2R
    - Separate HSYNC and VSYNC

##  Supported Video Modes:
    - 320 x 200   : 8-bit true RGB (1 byte per pixel, format: 3-3-2)
    - 320 x 400   : 4-bit indexed color, interlaced (2 pixels per byte)
    - 640 x 200   : 4-bit indexed color (2 pixels per byte)
    - 640 x 400   : 2-bit indexed color, interlaced (4 pixels per byte)

##  Sprites:
    - 16 hardware sprites
    - VIC-II compatible sprite size (21x24)
    - Independent RGB sprite palette (16 entries)
    - Per-sprite priority control
    - Sprite-to-sprite and sprite-to-background collision detection
    - IRQ on both collision types if enabled.

##  Framebuffer:
    - External SRAM interface
    - 128 KB total (2 x 64 KB pages)
    - Double buffering support via page select
    - CPU access arbitrated internally

##  Blitter:
    - Memory copy and pattern fill operations
    - Auto-incrementing source and destination
    - 256-byte maximum transfer size
    - IRQ on completion if enabled.

##  CPU Interface:
    - Designed for WDC 65816
    - Byte-wide data bus
    - 8-bit register select
    - External address decoding
    - Interrupt generation
    - CPU stall capability with RDY

##  Target FPGA:
    - Xilinx Spartan-3E (xc3s500e)
    

