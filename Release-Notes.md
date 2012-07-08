## 1.0p1m2.1 Release

### Release date: 8th July 2012

This is a feature release to the second milestone release towards the 1.0p1 prototype release.

* Allow the deployment and execution of multiple ELF files.

    * The ELF sections types _.text_, _.bss_ _.data_ and _.rodata_ will be supported.

    * No memory protection will be provided.

* Provide pre-emptive multi-threading mechanism.

## 1.0p1m2 Release

### Release date: 4th July 2012

This is the second milestone release towards the 1.0p1 prototype release.

* Allow the deployment and execution of multiple ELF files.

    * The ELF sections types _.text_, _.bss_ and _.data_ will be supported.

    * No memory protection will be provided.

* Provide simple execution yield mechanism.

## 1.0p1m1.1 Release

### Release date: 11th June 2012

This is a feature release to the first milestone release towards the 1.0p1 prototype release.

* Allow the debugging on the Raspberry Pi by adding device drivers.

    * GPIO output driver, for LED output.

    * mini UART output, for console output.

## 1.0p1m1 Release

### Release date: 7th May 2012

This is the first milestone release towards the 1.0p1 prototype release.

* Allows the deployment and execution of a single ELF file.

    * The ELF sections types _.text_, _.bss_, _.rodata_ and _.data_ will be supported.

    * No memory protection will be provided.

### Notes:

* Sections are limited to 64kB

* Only the ELF32 relocation types: _ELF32_RELOCATIONTYPE_ARM_EABI_ABS32_, _ELF32_RELOCATIONTYPE_ARM_EABI_REL32_ and _ELF32_RELOCATIONTYPE_ARM_EABI_CALL_, are supported.