You may have to mark the AppImage file as executable in the file properties (permissions tab). Then it will run like a normal executable on every distribution, without any additional software needed. 

It has embedded update information and will ask you if you want to enable it on first start. The auto update settings (development version or 27.01 and later) can be changed in `~/.config/auto-updates-policy/io.github.mpc_qt.mpc-qt-update-setting` (removing this file will reset them). 

The content of the AppImage can be extracted for inspection with `./[AppImage_name.AppImage] --appimage-extract`  
Since 27.01, the AppImage is made with [Anylinux-AppImages](https://github.com/pkgforge-dev/Anylinux-AppImages) and built with the latest upstream libraries, so it will only run in extracted form on [rolling release](https://en.wikipedia.org/wiki/Rolling_release) distributions.