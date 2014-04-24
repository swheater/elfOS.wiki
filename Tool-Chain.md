# Tool Chain

## Build and install binutils

    ../binutils-2.23.2/configure --target=arm-none-eabi --prefix=/opt/arm-eabi
    make all
    sudo make install

## Build and install gcc

    ../gcc-4.8.1/configure --target=arm-none-eabi --prefix=/opt/arm-eabi --enable-languages=c --disable-threads --with-gnu-as --with-gnu-ld --with-newlib --disable-libssp --disable-libgcc
    make all
    sudo make install

May require packages: gmp-devel, mpfr-devel and libmpc-devel, to be installed.

## Build and install qemu

    ../qemu-1.6.0/configure --prefix=/opt/qemu-1.6.0
    make all
    sudo make install