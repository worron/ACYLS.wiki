ACYLS structure allow you use one icon for several purpose. For example, many terminal emulators may have the same icon. That's why this icon pack include real SVG icons and soft links. There is special `real_icons` directory for original images while standard icon pack folders filled with links.

So you can expand field of application of existing icons just making new links. Quick example
```
$ cd ~/.icons/ACYLS/scalable/apps/
$ ln -s ../real_icons/apps/gdict.svg stardict.svg
```