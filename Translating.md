# Using Weblate
You can use [Weblate](https://hosted.weblate.org/engage/mpc-qt/) for the translation.  
Then, Weblate will automatically make commits under your username with your translations.  
Once we add the new translation to the build list on master (don't hesitate to open a [discussion](https://github.com/mpc-qt/mpc-qt/discussions) if we forget to add it), you'll be able to test either the [AppImage](https://github.com/mpc-qt/mpc-qt/actions/workflows/appimage.yml) or the [Windows](https://github.com/mpc-qt/mpc-qt/actions/workflows/windows-msys2.yml) version after each commit from Weblate. You just have to click on the latest commit from Weblate in the list and download the artifact at the bottom.  
Weblate usually makes commits once a day.

# With a pull request
The alternative way is to modify directly the .ts file in /translations.
Even if you choose this (not recommended) way, you should at least start on Weblate so that the file is automatically created with the correct name and tag.  
You can then modify the `.ts` file of your language if you want to test the translation by compiling mpc-qt yourself or forking mpc-qt and pushing commits to your fork.  
Then you can make a pull request with the `mpc-qt_en.ts` renamed to the correct name for your language (and change the `language` tag inside).
The `vanished` strings don't show up in Weblate because they're old string (meaning not being used anymore in mpc-qt).
They're kept so that translators don't have to retranslate them in case they're used again in the future, so you don't have to translate them, you can safely ignore them.

# FAQ
**Q: How can I change the UI language?**

**A:** mpc-qt uses the language of your system if available.