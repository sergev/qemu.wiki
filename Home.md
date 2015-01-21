## How to build

```
$ sudo apt-get install libpixman-1-dev libfdt-dev
$ git clone https://github.com/sergev/qemu.git
$ cd qemu
$ ./configure --prefix=/usr/local/qemu-mips --target-list=mipsel-softmmu
$ make
$ make install
```

## Supported PIC32 microcontrollers and boards
Machine selector    | Microcontroller and board
--------------------|------------------------------------
pic32mx7-explorer16 | PIC32MX7 on Microchip Explorer-16 board
pic32mx7-max32      | PIC32MX7 on chipKIT Max32 board
pic32mx7-maximite   | PIC32MX7 on Geoff's Maximite board
pic32mz-explorer16  | PIC32MZ on Microchip Explorer-16 board
pic32mz-meb2        | PIC32MZ on Microchip MEB-II board
pic32mz-wifire      | PIC32MZ on chipKIT WiFire board

## Supported CPUs
```
$ qemu-system-mipsel -cpu help
MIPS '4Kc'
MIPS '4Km'
MIPS '4KEcR1'
MIPS '4KEmR1'
MIPS '4KEc'
MIPS '4KEm'
MIPS '24Kc'
MIPS '24Kf'
MIPS '34Kf'
MIPS '74Kf'
MIPS 'mips32r5-generic'
```

## Running pic32 simulation
(TODO)
```
qemu-system-mipsel -cpu 4KEc -M pic32 -nographic
```