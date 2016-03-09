# Table of Content

- [[Getting started with Yocto on UDOO boards|Getting-started]]

# Available Machines

To get the list of supported machines we can build for check the folder [conf/machine](https://github.com/graugans/meta-udoo/tree/jethro/conf/machine) of the branch you intend to build for. Most of the machines represent a family like the ``udooqdl`` which supports both the UDOO Quad and the Dual variant. During boot the bootloader check which board it runs on and load the appropriate DRAM settings. This u-boot feature is called ``SPL``
