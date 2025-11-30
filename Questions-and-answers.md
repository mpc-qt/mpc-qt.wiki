
**Q: Does MPC-QT support HDR?**

**A:** Yes, like mpv, MPC-QT does support HDR. By default, it uses the HDR metadata if available. You can also enable an [mpv feature](https://mpv.io/manual/master/#options-hdr-compute-peak) to compute the HDR peak and frame average brightness per-frame. This option is in Options > Playback > Output > Color correction > HDR Compute Peak.

**Q: Where are the settings stored?**

**A:** The settings are stored in `~/.config/mpc-qt/` (`~/` is the root folder of your user profile). MPC-QT doesn't use the `mpv.conf` file.

**Q: Does MPC-QT support loading the mpv config files?**

**A:** No, but you can set custom mpv options taken from those files (in the format option=value) in Options > Tweaks.

**Q: Does MPC-QT support Windows 7?**

**A:** Not directly, but [VxKex](https://github.com/i486/VxKex) says it adds support for it (64-bit version).
