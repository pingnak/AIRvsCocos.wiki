
##JAVA JDK

JAVA JDK required by ant, and almost almost all of the other krazy-glue, too.  Under OS X, it is probably already installed, but if not, get it from here...

http://www.oracle.com/technetwork/java/javase/downloads/index.html

For [Adobe AIR](https://github.com/pingnak/AIRvsCocos/wiki/AIR), see the notes about the 32 bit JAVA runtime that you may want or need, for compatibility with the AIR tools that Adobe has decided not to keep up-to-date.

##Apache Ant

I recommend using Homebrew for the shell tools, from http://brew.sh/

It requires Xcode, but since the iOS and OS X builds also do, you'll need to do this step anyway.  Xcode is installed from the 'App Store', buried under that Apple icon on the left edge of the menu bar.

Once you've installed Xcode and ant, and gotten a clean bill of health from 'brew doctor', type...

brew install ant ideviceinstaller

Though I recommend other tools...

brew install ant imagemagick pngquant optipng sox lame

If you already have 'MacPorts' installed, it's much the same as 'Homebrew', do it that way, if you like.

https://www.macports.org
