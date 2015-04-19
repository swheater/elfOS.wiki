# Tool Chain

## Build and install binutils

    ../binutils-2.24/configure --target=arm-none-eabi --prefix=/opt/arm-eabi
    make all
    sudo make install

## Build and install gcc

    ../gcc-4.9.0/configure --target=arm-none-eabi --prefix=/opt/arm-eabi --enable-languages=c --disable-threads --with-gnu-as --with-gnu-ld --with-newlib --disable-libssp --disable-libgcc
    make all
    sudo make install

May require packages: gmp-devel, mpfr-devel and libmpc-devel (libgmp-dev libmpfr-dev and libmpc-dev for raspbian) to be installed.

## Build and install qemu

    ../qemu-2.0.0/configure --prefix=/opt/qemu-2.0.0
    make all
    sudo make install

May require packages: zlib-devel and glib2-devel, to be installed.