This wiki attempts to document those aspects of the MStar MSD7T75 SoC and its
firmware that don't fit into <linux-chenxing.org>.


## Firmware overview

The vendor firmware on the M7T75B-ZC01-01 DVB-T2 receiver board is organized into multiple stages:

 stage    | location           | format             | size (raw) | description
----------|--------------------|--------------------|------------|--------------------------------------
 boot0    | mask ROM (SoC)     | ?                  | ?          | Boot ROM in the SoC
 boot1    | flash @ 0x4000     | raw                | 19 KiB     | small first bootloader stage, handles RAM init
 boot2    | flash @ 0x(7)20100 | LZMA               | 2.9 MiB    | eCos, acts as bootloader; two copies (at 0x20100 and 0x720100)
 app      | flash @ 0x1a0000   | LZMA, encrypted(?) | 18 MiB     | eCos/"UTOPIA", full application image with all drivers and lots of strings


## Resources 

- [Linux Chenxing](https://linux-chenxing.org/)
- [Daniel Palmer's mstar branch (6.5 rebase)](https://github.com/torvalds/linux/compare/master...fifteenhex:linux:mstar_v6_5_rebase)
- [Discussion about MSD7816](https://github.com/linux-chenxing/linux-chenxing.org/discussions/73), a different MStar MIPS SoC
- [Wiki page about MSD7T75 board](https://github.com/neuschaefer/linux/wiki/M7T75B%E2%80%94ZC01%E2%80%9401/)
