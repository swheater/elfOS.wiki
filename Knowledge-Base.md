# Knowledge Base

## ELF Sections

* _.text_: code

* _.data_: data

* _.rodata_: read-only data

* _.bss_: uninitialised data (zeros)

## GCC Section Attributes

    extern void oper(void) __attribute__ ((section (".text.elfos.name")));

    extern int value __attribute__ ((section (".data.elfos.name")));

