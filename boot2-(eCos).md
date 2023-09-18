The vendor-provided boot2 stage is a eCos image at 2.9 MiB uncompressed, which
is responsible for the following things:

- Load the app image from flash
- decrypt it(?)
- LZMA decompress it
- disable all interrupts and jump into it


## A/B boot

- There are two copies of boot2, at flash offsets 0x20100 and 0x720100.
- boot2 itself doesn't switch between A/B copies
