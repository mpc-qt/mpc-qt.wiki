# Using Weblate
You can use [Weblate](https://hosted.weblate.org/engage/mpc-qt/) for the translation.  
You can either translate string by string or upload directly the translation file (in Files > Upload translation).  
Then, Weblate will automatically make commits once a day under your username with your translations.  
You'll be able to test one of the [development versions](https://mpc-qt.github.io/downloads#dev-builds) after each commit from Weblate.  

# With a pull request
The alternative way is to modify directly the .ts file in /translations.  
Even if you choose this way, you should at least start on Weblate so that the file is automatically created with the correct name and tag.  
If you didn't start the translation on Weblate, make sure you rename the `mpc-qt_en.ts` file (or whichever file you use as a source) to the correct name for your language (and change the `language` tag inside) then make a pull request.  
The `vanished` strings don't show up in Weblate because they're old string (meaning not being used anymore in MPC-QT).  
They're kept so that translators don't have to retranslate them in case they're used again in the future, so you don't have to translate them, you can safely ignore them.

# Initial translation
You can optionally start the translation by using an [LLM](https://en.wikipedia.org/wiki/Large_language_model) (also called "AI"). Make sure you check the translation as they tend to make obvious errors.  

# Testing your translation
You can download your translation from Weblate (in Files > Download translation).  
Then you can [fork MPC-QT](https://github.com/mpc-qt/mpc-qt/fork), [enable test builds in your fork](https://github.com/mpc-qt/mpc-qt/wiki/Contributing#enable-test-builds-in-your-fork) and upload the translation to your fork (in [`/translations`](https://github.com/mpc-qt/mpc-qt/tree/master/translations)) with Add file > Upload file).  After a few minutes, you'll find test builds in the Actions tab of your fork.  
You can also [compile MPC-QT](https://github.com/mpc-qt/mpc-qt#compiling) yourself.  

# FAQ
**Q: How can I change the language of MPC-QT?**

**A:** MPC-QT uses the language of your system if available. You can force it to use English in the options.

**Q: I don't understand English very well, can I use a different language as a source?**

**A:** Yes, if you use Weblate you can add secondary languages to [your profile](https://hosted.weblate.org/accounts/profile/) and they'll be shown as source strings.

# Translation status

[![Translation status](https://hosted.weblate.org/widget/mpc-qt/multi-auto.svg)](https://hosted.weblate.org/engage/mpc-qt/)