## c: gattlib

see readme.md in this repository.

## nodejs: [Noble](https://github.com/noble/noble)

- Could not get Noble to work on MacOS High Sierra. Discovers and connects to device, but can't read data or subscribe to notifications. Works on Raspberry Pi though.

## command line: gatttool

```
gatttool -b <MAC> --char-read --handle=0x000e --listen
```

