The boot1 stage provided in vendor firmware is a small program responsible for
the following things:

- RAM init
- selecting which copy of boot2 to load (A/B boot)
- loading boot2 from flash
- LZMA decompressing it
- jumping into it


## A/B boot
