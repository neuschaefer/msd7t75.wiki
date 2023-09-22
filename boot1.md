The boot1 stage provided in vendor firmware is a small program responsible for
the following things:

- RAM init
- loading boot2 from flash
- LZMA decompressing it
- jumping into it
