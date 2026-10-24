You may need to enable compressed audio passthrough and use alsa if your A/V receiver or speakers system doesn't support multichannel PCM.
<br/>➡️ To do so, **enable "Use S/PDIF when available" in Audio settings**. While in the Audio settings, **choose the correct [alsa] device**.

You may also need to encode multi-channel audio to AC-3 depending on your A/V receiver or speakers system capabilities.
<br/>➡️ To do so, **add `lavcac3enc=yes:640:2` to the custom mpv options in the Tweaks settings**<br/>
You may need to lower the 640 (kbps) bitrate setting and change the number of channels (:2) ([details](https://mpv.io/manual/master/#audio-filters-lavcac3enc[)).