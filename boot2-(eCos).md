The vendor-provided boot2 stage is a eCos image at 2.9 MiB uncompressed, which
is responsible for the following things:

- Load the app image from flash
- decrypt it(?)
- LZMA decompress it
- disable all interrupts and jump into it
