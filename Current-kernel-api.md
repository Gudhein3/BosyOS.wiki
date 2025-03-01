# Current kernel api

## Terms
![](https://github.com/Kolya142/BosyOS/blob/main/non-kernel%20files/kis_warning.png?raw=true) \
(SYSFUNCTION) - already called by system public function


## Files
**./kernel** - full code \
**./kernel/build** - build temp objects \
**./kernel/include** - headers

## TTY functions
```c
U0 TTYClear(); // Clear screen
Bool TTYRawPrint(Char c, VgaColor fg, VgaColor bg); // Put char <c> with foreground <fg> and background <bg>
U0 TTYPrintC(Char c); // Put ascii+ char
U0 TTYUPrintC(Char c); // Put mezex char
U0 TTYPrint(String s); // Print ascii+ text
U0 TTYUPrint(String s); // Print mezex text
U0 TTYUPrintHex(U32 i); // Print 32 bit unsigned variable
```

## DogWatch
```c
U0 KDogWatchInit(); // Init DogWatch (SYSFUNCTION)
U0 KDogWatchTick(); // Update DogWatch (SYSFUNCTION)

U0 KDogWatchLog(const String str, Bool panic); // Log using DogWatch
U0 KDogWatchPStart(U8 id, const String name); // Start DogWatch Profile with name <name> and id <id>
U0 KDogWatchPTick(U8 id); // Update DogWatch Profile
U0 KDogWatchPEnd(U8 id); // Stop DogWatch Profile
```

## SysCall
```c
extern Ptr SysCallT[256]; // SysCall callable table
U0 SysCallSet(Ptr func, U8 addr); // Set SysCall
U0 SysCallInit(); // Init Syscall (SYSFUNCTION)
```
SysCall can be called using this code:
```asm
mov al, <syscall id>
int 0x78
```
## ...