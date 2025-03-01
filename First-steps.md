# First steps in BosyOS
![](https://github.com/Kolya142/BosyOS/blob/main/non-kernel%20files/kis_warning.png?raw=true) \
Requirements: 
1. unix-like system (MacOS, Linux, BSD)
2. qemu
3. gcc
4. ld
5. make
6. nasm
7. space & time. Attempts to build os outside of time can destroy your reality

## Building on mac arm
[[Building on mac arm|Building-on-mac]]

## Build
```bash
make kernel # build only kernel
make boot # build only boot segment
```

## Run
```bash
make all # build all project and run
make run # just run
make kernelrun # build kernel and run
```

## Load to drive
```bash
make load
```