A common yocto builds consumes a lot of disk space **50GB+**. To lower the amount of disk space used you can inherit the ``rm_work.bbclass`` in your ``conf/local.conf`` The [rm_work.bbclass](http://www.yoctoproject.org/docs/2.0/ref-manual/ref-manual.html#ref-classes-rm-work) This will remove some of the temporary files generated during builds.

```
INHERIT += "rm_work"
```

To get all the bloody details check out the Yocto Reference Manual's description of [rm_work.bbclass](http://www.yoctoproject.org/docs/2.0/ref-manual/ref-manual.html#ref-classes-rm-work).

Another possibility to save some disk space **~5GB+** is to use a common download folder for all your Yocto/OpenEmbedded builds.

```
DL_DIR ?= "<common dir across all builds>/downloads/"
```