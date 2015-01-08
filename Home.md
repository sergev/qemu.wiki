# How to build

```
sudo apt-get install libpixman-1-dev libfdt-dev
git clone https://github.com/prplfoundation/qemu.git
cd qemu
./configure --prefix=/usr/local/qemu-mips --target-list=mipsel-softmmu
make
make install
```
