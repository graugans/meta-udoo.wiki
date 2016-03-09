# Yocto on the UDOO Boards

This ASCII Cinema displays the basic set-up and layer configuration. For the complete guide scroll down.
 
[![asciicast](https://asciinema.org/a/1qw2v6eidaze34gty5yi3254d.png)](https://asciinema.org/a/1qw2v6eidaze34gty5yi3254d)

## Install the repo utility:
If not already done you have to install the ``repo`` utility

```bash
$ mkdir ~/bin
$ curl http://commondatastorage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
$ chmod a+x ~/bin/repo
$ PATH=${PATH}:~/bin
```
## Clone the BSP sources

This will download all required layers needed to build Yocto for the UDOO boards

```
$ mkdir udoo-community-bsp
$ cd udoo-community-bsp
$ repo init -u https://github.com/graugans/fsl-community-bsp-platform -b jethro
$ repo sync
```

# Prepare the build environment

To form a warm and cosy build environment you have to decide which board to start with.

##For UDOO Quad and Dual development

```
$ MACHINE=udooqdl source ./setup-environment build
```

## For UDOO Neo development

```
$ MACHINE=udooneo source ./setup-environment build
```
