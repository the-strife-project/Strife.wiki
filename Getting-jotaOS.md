# The immediate way - Getting a build
Automated builds (through Travis CI, therefore trustworthy) are available to the public.
* Click [here](https://github.com/jotaOS/jotaOS/releases/latest/download/jotaOS.iso.xz) to get the latest compressed (xz) version.
* Click [here](https://github.com/jotaOS/jotaOS/releases/latest/download/jotaOS.iso) to get the latest uncompressed version.

# The easy way - Using the docker image
A docker image is available to build jotaOS yourself. Pull it with:
```
docker pull jlxip/jotaos-build-tools
```
Once pulled, clone the repository somewhere with:
```
git clone --recurse https://github.com/jotaOS/jotaOS
```
To compile it, run:
```
cd jotaOS && docker run --rm -v `pwd`:/root/jotaOS -w /root/jotaOS -t jlxip/jotaos-build-tools sh /root/build-travis.sh
```

# The hard way - Compiling it yourself
First, you have to clone the repository. As jotaOS uses git submodules, it's different than usual.
- Clone with `git clone --recursive https://github.com/jotaOS/jotaOS`
- Pull with `git pull --recurse-submodules`

Before you can compile it, you need the following things:
- `i686-elf-gcc`
- `nasm`
- `qemu` and/or `bochs` and/or `VirtualBox`
- `python`, `genisoimage`
- `bison`, `flex`, `gmp3`, `mpc`, `mpfr`, `texinfo`, `xorriso`, `mtools`

In order to compile `i686-elf-gcc`, do the following (do NOT copy paste):
```
export PREFIX="$HOME/opt/cross"
export TARGET=i686-elf
export PATH="$PREFIX/bin:$PATH"
mkdir -p /tmp/src && cd /tmp/src

wget https://ftp.gnu.org/gnu/binutils/binutils-2.32.tar.xz
wget https://ftp.gnu.org/gnu/gcc/gcc-9.1.0/gcc-9.1.0.tar.gz

tar xvf binutils-2.32.tar.xz
tar xvf gcc-9.1.0.tar.gz

cd binutils-2.32
./configure --target=$TARGET --prefix="$PREFIX" --with-sysroot --disable-nls --disable-werror

make -j8
make install

cd ../gcc-9.1.0
./configure --target=$TARGET --prefix="$PREFIX" --disable-nls --enable-languages=c,c++ --without-headers
make all-gcc -j8
make all-target-libgcc -j8
make install-gcc
```

Now write `PATH="$HOME/opt/cross/bin:$PATH"` at the end of your shell profile (.bashrc, .zshrc...)

To compile jotaOS, open a new terminal in the directory, and run `make`. For faster compile times, use `make -jN` where `N` is the number of cores + 1 of your computer.

You can use `make run` to compile and run `qemu`, `make runHDD` to run with `qemu` twice (once from the CD, the second one from the virtual HDD), or `make debug` to compile and run `bochs` (same with `make debugHDD`).