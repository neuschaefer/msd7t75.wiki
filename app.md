The last boot stage in vendor firmware is the application image, an eCos that's
a whopping 18 MiB in size (uncompressed). It contains all the drivers and
firmware blobs that one could ever want, as well as the actual TV viewing
application. Notably absent: any kind of privilege separation. The whole thing
still runs in kernel mode.


## A/B boot

Although there is only one copy of the app, it might participate in A/B boot by
switching between the A and B copies of boot2 when it detects a corruption.


## Patching

My general approach to this problem:

- TODO: figure out how the A/B copies of boot2 are selected (magic bytes in flash?)
- boot into patched boot2 (which starts lolmon after _loading_ the app, see `patch-ecos.py`)
  - copy lolmon to a safe location `L`
  - patch `j L` into locations in the app that I want to intercept
  - jump into app (`call 80000224`)
- Once in the app, do whatever (e.g. dump MMIO space)
