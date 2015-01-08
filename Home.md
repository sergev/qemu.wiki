# How to build

```
git clone https://github.com/prplfoundation/qemu.git
cd qemu
sudo apt-get install libpixman-1-dev libfdt-dev
./configure --prefix=/usr/local/qemu-mips --target-list=mipsel-softmmu
make
make install
```
