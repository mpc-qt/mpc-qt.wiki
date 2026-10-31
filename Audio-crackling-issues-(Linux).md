Audio crackling issues on Linux can mean that the audio buffer runs out.

For pipewire, you can check if that's the cause by running MPC-QT with the command
```
PIPEWIRE_DEBUG=3 mpc-qt
```
Then entering the following command in a different console to watch the errors:
```
journalctl -f -g missed
```

Every time the audio buffer runs out, you'll see an entry like
```
pw.node: (Media Player Classic Qute Theater-99) client missed 1 wakeups
```

You can check that MPC-QT isn't being forced to use a smaller buffer by using the following command while MPC-QT is **actively playing**:
```
pw-top
```
Check if the QUANT value of the line just above "Media Player Classic Qute Theater" is around 512 (for a default pipewire buffer of 20). If it's much lower, it may mean that an other application is lowering the buffer size.

In either case, you can increase the pipewire buffer in the MPC-QT settings (in Audio > Pipewire).

Using the [scx_lavd](https://docs.rs/crate/scx_lavd/latest) (as of its version 1.0.19) CPU scheduler in combination with the Flatpak version of MPC-QT is a known cause of audio buffer problems. You can then either use a different scheduler (or the default Linux one) or increase the pipewire buffer.