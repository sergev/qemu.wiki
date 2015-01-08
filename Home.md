## How to build

```
$ sudo apt-get install libpixman-1-dev libfdt-dev
$ git clone https://github.com/sergev/qemu.git
$ cd qemu
$ ./configure --prefix=/usr/local/qemu-mips --target-list=mipsel-softmmu
$ make
$ make install
```

## Supported machines
```
$ qemu-system-mipsel -machine help
Supported machines are:
magnum               MIPS Magnum
malta                MIPS Malta Core LV (default)
mips                 mips r4k platform
mipssim              MIPS MIPSsim platform
none                 empty machine
pica61               Acer Pica 61
```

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