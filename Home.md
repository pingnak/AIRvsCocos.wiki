#Adobe AIR vs Cocos2d-js
This implements some build schemes for common middleware, based on recent work with Cocos2D-js and Adobe AIR, specifically.

I decided to share because this is handy stuff, and I wanted a quick way to start into either kind of project.  

* I will make 'hands off' project scripts for Cocos2d-js, to keep the source code, art, etc. from being scattered among tens of thousands of intermediate garbage files, and corrects some nasty gotchas, present in version 3.3.

* Share a 'correct' Apache Ant build script for AIR SDK, which builds all of the supported targets, and deploys/tests/debugs them.

* Document every step.  This should be useful as an example, for migrating between these environments, and keeping your code safe and portable.

##Cocos2d-js-v3.3
http://www.cocos2d-x.org/download

From the family of Cocos2d.

###Pros
* Free, Open Source
* Supports: Linux (SteamOS), Windows, Windows Phone, OS X, Android, iOS and WebGL/HTML5 on most newer devices
* Lots of community/web support
* Some plugins... not well supported
* Works with Cocos Studio
* Downright snappy performance, even on mobile browsers
* Admob support currently broken/absent, pending 'AnyAPI 1.5' release

###Cons
There look like a lot of 'cons', but many of these may be 'minor'.
* Cocos Studio needs external art from *somewhere*.  Make it, chop it up, put it back together... and I haven't found a way to run animations from Cocos Studio, in a game.  Just rebuild lists of cc.Sprite frames, to play with an Animator.
* Text .json CCS resources are slow to load, when somewhat complex.  I would prefer it exported source code, rather than text, to parse and assemble objects.
* Generates iOS file name that Apple won't accept.  You can't just rename the file.  It's built that way to the bones.
* Changing how it *generates* filenames is no simple task.
* You are *required* to use XCODE, for iOS/OSX builds.
* You are *required* to use Visual Studio, for Microsoft builds.
* Generates around a gigabyte of crap in its project, once you've built every bit.
* That 'crap' is mixed with things that you 'need'.
* Project is very unlikely to come back down from version control, and build on another machine, without re-creating it and copy/pasting content from the 'original'.
* Content in the 'src' folder can vanish, if you interrupt the build process.  Yes, that's your source code that 'vanishes'.  A pretty serious bug.
* Steep learning curve.  It's not a complex library, but there is only a modest likelihood that what works in Javascript will work on other builds, without modification.  Test before you commit.
* Required LOTS of external tools/dependencies, as you add platform outputs to the build.  Android SDK, NDK, XCODE.  Keep track of what version of what you used for a multi-platform release.  There's over a hundred combinations to get it 'wrong'.

##Adobe AIR SDK v17
http://www.adobe.com/devnet/air/air-sdk-download.html

###Pros
* Free (not open source)
* Supports: Windows, OS X, Android, iOS and desktop web (Adobe Flash plugin)
* Reasonably mature
* Lots of plugins and support
* Plays well with Adobe Flash (any version you have)
* No need to deal with external libraries/toolkits, to build.

###Cons
* Quietly dropped Linux support a few years back, so there goes Steam
* Lackadaisical platform support, in general
* Flash plugin is much maligned nowadays, so 'everyone wants' web compliant apps, now.
* Mediocre performance, according to what you allow the artists to do.  Beware of letting your artists use lots of detailed 'vector' art.  It looks pretty, it's compact, but it's costly at runtime.

## Apache Flex SDK
http://flex.apache.org/dev-faq.html
An open sourced fork of Adobe's Flex SDK.  I have not used it (yet), but it is very similar, and it's been around for a while.

###Pros
* Free, Open Source
* Supports: Linux, Windows, OS X, Android, iOS, BlackBerry QNX. 'Coming Soon': Javascript/HTML5
* Apparently works with Adobe's AIR tools.
* Slightly more agile platform targeting than Adobe

##Cons
* I haven't used Apache Flex (yet).  I'm sure there are some.

