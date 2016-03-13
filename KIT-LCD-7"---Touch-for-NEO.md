The **KIT LCD 7" - Touch for NEO** support is to be considered unstable due to the fact I do not (yet) own such a screen. When building a Qt5.x.x image you can enable the touch support in [qt5-env](https://github.com/graugans/meta-udoo/blob/master/qt5-layer/recipes-qt/qt5-env/qt5-env.bb) by adding this to your ``conf/local.conf`` file.

```
MACHINE_FEATURES_append = " \
 lvds7 \
"
```