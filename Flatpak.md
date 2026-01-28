## My mouse cursor isn't shown correctly with the flatpak version
If the [flatpak version](https://flathub.org/apps/io.github.mpc_qt.mpc-qt) doesn't use your custom mouse cursor or displays a small cursor, it means that it is stored in a path not accessible to the flatpak, `~/.icons` instead of `~/.local/share/icons/`.
The solution is to do the following:
1.  Move cursor themes from `~/.icons` to `~/.local/share/icons/`
2. Remove the now empty `~/.icons` directory
3. And finally create a symbolic link from `~/.icons` to `~/.local/share/icons/` so that future cursor themes will be installed in the correct path
````
mv ~/.icons/* ~/.local/share/icons/
rmdir ~/.icons
ln -s ~/.local/share/icons/ ~/.icons
````

## "Remove File" doesn't work
If the file isn't mounted in /media, /run/media or /mnt or in a standard XDG location of your profile, you may need to use Flatseal to allow write access to MPC-QT.<br />
Note that the Flatpak version removes files directly instead of moving them to the recycle bin.