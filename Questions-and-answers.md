
### Q: Does MPC-QT support HDR?

**A:** Yes, like mpv, MPC-QT does support HDR (HDR10 - [libmpv doesn’t support Dolby Vision yet](https://github.com/mpc-qt/mpc-qt/issues/591)). By default, it uses the HDR metadata if available. You can also enable an [mpv feature](https://mpv.io/manual/master/#options-hdr-compute-peak) to compute the HDR peak and frame average brightness per-frame. This option is in Options > Playback > Output > Color correction > HDR Compute Peak.

### Q: Where are the settings stored?

**A:** Linux: the settings are stored in `~/.config/mpc-qt/` (`~/` is the root folder of your user profile).
<br/>Windows: the settings are stored in `%APPDATA%\Roaming\mpc-qt\`

### Q: Does MPC-QT support loading the mpv config file (mpv.conf)?

**A:** Yes (development version), and you can also set custom mpv options taken from that file (in the format option=value with a space between them) in Options > Tweaks.

### Q: Does MPC-QT support loading the mpv script files?

**A:** Only very partially, if they are in a newly created scripts folder in the MPC-QT settings folder (see above). You can also enable options to send key and mouse events to mpv in Tweaks settings. You can check for errors in the MPC-QT log.

### Q: Do I need to uninstall the previous version of MPC-QT before installing the newer one (Windows installer)?

**A:** No, the installer removes all files from the installation folder before installing the new version. It's also faster as the file associations don't need to be set again.

### Q: Does MPC-QT support Windows 7?

**A:** Not directly, but [VxKex](https://github.com/i486/VxKex) says it adds support for it (64-bit version).

### Q: Why don't you provide a package for my Linux distribution?

**A:** There's not much sense to provide distribution-specific packages as they wouldn't get updated automatically.  

We already provide a standard AppImage file executable (you just need to mark it as executable) - with embedded update information - which works on every distribution. The auto update settings (development version) can be changed in `~/.config/auto-updates-policy/io.github.mpc_qt.mpc-qt-update-setting` (removing this file will reset them).  

The [Flatpak version available on Flathub](https://flathub.org/apps/io.github.mpc_qt.mpc-qt) can be updated automatically like packages provided by your distribution.  

If you'd like an official package for your distribution, see [Maintaining a distribution package](https://github.com/mpc-qt/mpc-qt/wiki/Contributing#maintaining-a-distribution-package).  

### Q: Can I change the colors of the interface?

**A:** Yes, there's a [guide which explains how to customize the colors](https://github.com/mpc-qt/mpc-qt/wiki/Customize-the-colors-of-the-interface).

### Q: Is MPC-QT compatible with SVP (SmoothVideo Project)?

**A:** Yes! You just need to change two SVP settings:
- the path to mpv's JSON IPC to point to `/tmp/cmdrkotori.mpc-qt.mpv`
- the path to the player to point to `/usr/bin/mpc-qt`