# Windows

To make a portable installation:

* Create an empty `portable.txt` file inside the MPC-QT folder.

MPC-QT will then use the settings from the `config` subfolder. It will create one if it doesn't exist and use default settings.  
You can replace these settings with existing ones from your profile in `%APPDATA%\Roaming\mpc-qt\`.

This lets you use MPC-QT with various configurations.

# Linux

The Linux versions don't support portable installation.  
However, if you want to use two installations with separate settings, you can alternate the native or the AppImage version, which store the settings in `~/.config/mpc-qt/` and the Flatpak version which stores the settings in `~/.var/app/io.github.mpc_qt.mpc-qt/config/mpc-qt/`.