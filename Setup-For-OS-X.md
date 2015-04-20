##JAVA JDK

JAVA JDK required by ant, and almost almost all of the other build-time krazy-glue, too.  

If you open a shell, and type 'java' into it, and see 'No Java runtime present, requesting install.', as well as a popup, disregard the popup.  It doesn't make anything happen.

Under OS X, it is probably already installed, but if not, get it from here...  

http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

... or do an internet search for 'JDK', and make sure you land on Oracle's web site.

For [Adobe AIR](https://github.com/pingnak/AIRvsCocos/wiki/AIR), see the notes about the 32 bit JAVA runtime that you may want or need, for compatibility with the AIR tools that Adobe has decided not to keep up-to-date.

You can get a 32 bit Java runtime for 'old stuff' from https://support.apple.com/kb/DL1572?locale=en_US

##Apache Ant

I recommend using Homebrew for the shell tools, from http://brew.sh/

It requires Xcode, but since the iOS and OS X builds also do, you'll need to do this step anyway.  Xcode is installed from the 'App Store', buried under that Apple icon on the left edge of the menu bar.

Once you've installed Xcode, run it.  It will make you 'agree', and download some more stuff for its self.

Once you have gotten a clean bill of health from 'brew doctor', type...

brew install ant ideviceinstaller

I recommend other tools, but they're only extremely useful, not mandatory...

brew install ant ideviceinstaller imagemagick pngquant optipng sox lame

If you already have 'MacPorts' installed, it's much the same as 'Homebrew', do it that way, if you like.

https://www.macports.org

