Files:
- [boot-max32.hex](https://raw.githubusercontent.com/wiki/sergev/qemu/binaries/boot-max32.hex) - bootloader image for chipKIT Max32 board
- [unix.hex](https://raw.githubusercontent.com/wiki/sergev/qemu/binaries/unix.hex) - kernel of RetroBSD operating system for Max32 board
- [retrobsd.img](https://raw.githubusercontent.com/wiki/sergev/qemu/binaries/retrobsd.zip) - filesystem image for RetroBSD (download and unzip)
- [Sources](https://github.com/RetroBSD/retrobsd)

Run RetroBSD on on Max32 board:
```
/usr/local/qemu-mips/bin/qemu-system-mipsel -machine pic32mx7-max32 \
    -nographic \
    -monitor none \
    -serial stdio \
    -bios boot-max32.hex \
    -kernel unix.hex \
    -sd retrobsd.img
```

Result:
```
Board: chipKIT Max32
Processor: M4K
RAM size: 128 kbytes
Load file: '/local/BSD/pic32sim/demo/retrobsd/boot-max32.hex', 6720 bytes
Load file: '/local/BSD/retrobsd-github/sys/pic32/max32/unix.hex', 143216 bytes
Card0 image '/local/BSD/retrobsd-github/sdcard.img', 206849 kbytes

2.11 BSD Unix for PIC32, revision G190 build 1:
     Compiled 2015-01-20 by sergev@ubuntu-sergev:
     /local/BSD/retrobsd-github/sys/pic32/max32
cpu: 795F512L 80 MHz, bus 80 MHz
oscillator: HS crystal, PLL div 1:2 mult x20
console: tty0 (5,0)
sd0: port SPI4, select pin D3
sd1: port SPI4, select pin D4
sd1: no SD/MMC card detected
sd0: type I, size 206848 kbytes, speed 13 Mbit/sec
phys mem  = 128 kbytes
user mem  = 96 kbytes
root dev  = rd0a (0,1)
root size = 102400 kbytes
swap dev  = rd0b (0,2)
swap size = 2048 kbytes
/dev/rd0a: 666 files, 11137 used, 90862 free
Starting daemons: update cron 


2.11 BSD UNIX (pic32) (console)

login: root
Password:
Welcome to RetroBSD!
erase, kill ^U, intr ^C
# ps alx
  F S   UID   PID  PPID CPU PRI NICE  ADDR  SZ WCHAN    TTY  TIME COMMAND
  3 S     0     0     0   5   0   0 0x6800   3 runout   ?    0:00 swapper
200 S     0     1     0   2  30   0   0x69  45 proc     ?    0:00 init - 
200 S     0    11     1   0  40   0    0xd   6 u        ?    0:00 update 
200 S     0    13     1   3  26   0    0x9  73 selwait  ?    0:00 cron 
200 S     0    14     1   1  30   0   0x19  56 proc     0    0:00 -sh 
  1 R     0    17    14   4  50   0 0x7400  52          0    0:00 ps alx 
# halt
killing processes... done
syncing disks... done
halted
```