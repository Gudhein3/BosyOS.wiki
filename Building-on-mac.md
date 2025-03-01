![](https://github.com/Kolya142/BosyOS/blob/main/non-kernel%20files/kis_warning.png?raw=true)
1. Install **real** gcc: `brew install i686-elf-gcc`
2. Install **qemu**: `brew install qemu`
3. Replace `gcc` in [kernel/build.py](https://github.com/Kolya142/BosyOS/blob/main/kernel/build.py) with `i686-elf-gcc`