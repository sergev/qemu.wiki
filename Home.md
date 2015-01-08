# How to build

```
$ sudo apt-get install libpixman-1-dev libfdt-dev
$ git clone https://github.com/prplfoundation/qemu.git
$ cd qemu
$ ./configure --prefix=/usr/local/qemu-mips --target-list=mipsel-softmmu
$ make
$ make install
```

# Supported machines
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
