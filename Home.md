# Table of Content

- [[Getting started with Yocto on UDOO boards|Getting-started]]
- [[Save some disk space during builds|Save-some-disk-space-during-builds]]
- [[Qt5.x Builds|Enabling-Qt5.x.x-support-by-meta-qt5]]
- [[KIT LCD 7" - Touch for NEO/Quad/Dual |KIT-LCD-7"---Touch-for-NEO-Quad-Dual]]
- [[UDOO Neo|UDOO-Neo]]


# Available Machines

To get the list of supported machines we can build for check the folder [conf/machine](https://github.com/graugans/meta-udoo/tree/jethro/conf/machine) of the branch you intend to build for. Most of the machines represent a family like the ``udooqdl`` which supports both the UDOO Quad and the Dual variant. During boot the bootloader check which board it runs on and load the appropriate DRAM settings. This u-boot feature is called [SPL](https://github.com/graugans/u-boot-seco/blob/seco-a62-v2016.01/doc/README.SPL)

- [udooneo](https://github.com/graugans/meta-udoo/blob/jethro/conf/machine/udooneo.conf) UDOO Neo SoloX based board
- [udooqdl](https://github.com/graugans/meta-udoo/blob/jethro/conf/machine/udooqdl.conf) UDOO Quad/Dual boards
- [secosbca62](https://github.com/graugans/meta-udoo/blob/jethro/conf/machine/secosbca62.conf) Seco SBC-A62 a UDOO like family of boards with i.mx6 Quad,Dual and Solo variant. 
