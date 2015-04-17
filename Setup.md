Always, always, always review scripts, before you run them.  Even these.

## Super Brief Version:

As with any project full of scripting, review those ant build.xml scripts and any shell scripts, before running any of them them.

Get the latest 'Apache Ant' working.

In the AIRvsCocos folder, run 'ant -f setup.xml', verify that it got started, and go have lunch, or watch TV, or something.  It will take a while.

Finish the Android SDK downloads in its tool, if you're working with Android (and take another break).

In the Cocos folder, run 'ant init'.  This builds a Cocos project, it is pretty quick, relative to the other steps, but slow on a mechanical hard disk, or over a network connection (some virtual machines treat their connections to 'host drives' as virtual network connections - unbelievably slow ones).

If you're targeting iOS, there are extra hoops to jump through, to make iOS certificates work with each.  On the AIR side, you need to get that '.mobileprovision' file, and make a '.p12' file from your developer certificate.  Then you can build under OS X or Windows.  On the Cocos side, you first need a Mac/OS X machine, and install Xcode from the App Store, along with some tinkering in Xcode's GUI, to configure developer key and mobileprovision, once that project is set up.

In both the AIR and Cocos folders, run 'ant all'.  Type 'ant -p' to get a list of build targets.  


## Specific Versions

[Setup for OS X](https://github.com/pingnak/AIRvsCocos/wiki/Setup-For-OS-X)

[Setup for Windows](https://github.com/pingnak/AIRvsCocos/wiki/Setup-For-Windows)

[Setup for Linux](https://github.com/pingnak/AIRvsCocos/wiki/Setup-For-Linux)

## Other Recommended Tools

https://github.com/libimobiledevice/ideviceinstaller

A third-party tool, to load ipa files on your iThings.  It will only work for debug and 'ad hoc', so don't get excited, pirates.  Very useful for testing and for setting up company phones with their internal software.  Way easier than jumping through the iTunes flaming hoops.

I was unable to make this build with Visual Studio (free).  I would definitely *not* recommend you search further abroad for 'installers', because of the number of 'helpful' creeps who install malware as the cost of tacking their Windows installers onto free products.

However, as a work-around, you might be able to create a 'scratch' Windows virtual machine, that reverts its settings each time it is shut down.  You could install it to that, copy the executable (all you should need) to your 'real' windows session (or 'real' development virtual machine), and it *might* be OK.  Most of them don't build their malware into the product.  

http://www.imagemagick.org/

Script/batch tools, to do operations on images.  I don't even know where to begin.  You'll have thousands of images to tweak.  This does *almost* everything.  Extremely quick, especially compared to Photoshop scripting.

http://pngquant.org/

A nice, simple tool to quantize (reduce 24 bit to 8 bit) pngs.  Lossy, but usually good results.

http://optipng.sourceforge.net/

Another nice, simple tool to automatically try out various (mostly lossless) compression techniques on png files to find the smallest result, and strip excess metadata off of them.

http://sox.sourceforge.net/

Similar to ImageMagick, except for sounds.  Converts one kind of sound file to another, stereo to mono, different bit rates, etc.  If you receive your sounds and music in 32 bit float WAV files, and nobody else can do anything with this pointlessly huge and alien format, this can convert it to something that your tools CAN open.  And in a script, where you don't have to dink with settings in a GUI, over and over again, if there are hundreds or thousands of them.

http://lame.sourceforge.net/

LAME Ain't an MP3 Encoder... but that's what it does.  A really good one to have.  Test the advanced settings thoroughly with your supported browsers, though.  Not every browser's MP3 player can play every interesting combination of settings.  Things like extremely low or variable bit rates, and mono output work on *almost* everything... but not on every browser.

http://audacity.sourceforge.net/ (The only GUI tool in the list)

This comes with a GUI.  It's a multi-channel sound editing tool, with lots of effects and features.  Easy to learn, easy to use.

##Initial Setup

Once you have a local copy of this project through git, run the 'setup' script.  Give the setup.properties and setup.xml a quick review.  The setup.xml mostly downloads and unzips things that are listed in the setup.properties.

ant -f setup.xml

The download is huge, and so are the file extractions.  "But the program will take me a little while to run."  At least you didn't have to do them all by hand, while glued to the computer.  Ant can't resume a download or 'fix' an archive, if you interrupt it.  So you'll have to clean out any intermediate, half finished downloads stuff in the depends folder, if you stop it, or your web connection gets dropped.  This will make creating the 'right' environment a lot easier, later on.  If you were clever, or at least *not stupid*, you will also back up what this downloads, somewhere.  Terabytes of backup are dirt cheap.  There's no excuse not to make snap shots of the whole project.  Especially since there is no day to day guarantee that the links defined in setup.properties will still be good, let alone a year from now.

The setup script will generate a configuration for ANT, and a 'configure' script, to run from your shell.  The script is just there to be 'handy', so that you can use what you downloaded for other builds.  Use 'source configure.sh', to load that configuration into BASH, or the like, or invoke 'configure.bat', for Windows CMD shell.  You don't need to do anything with it, to use the ant build.xml in either subdirectory.

At the end of the script, it will launch the 'android' tool, to pick out and download other bits of the Android SDK, for the Cocos2D side of things, and review what you got, by default. For instance, you need Android 5.0 SDK, or later, to support 64 bit runtime. The iOS side has similar requirements 5.1.1 was the first version compatible with an iPad. The Cocos2d project has earlier iOS and Android SDK targets configured, and the respective app stores will bounce it as soon as you try to submit, if you leave it configured the default way.

To re-generate just the configuration files, or re-launch the Android tools...

ant -DJustConfigure=true -f setup.xml 

I have verified that you can safely 're-extract' the Android zip on to of its destination, without losing the extra bits and pieces that you downloaded with their tools.

Exclude the 'depends' folder from version control, and your project IDE/editors.  It's just huge, and contains tens of thousands of files.  Back it up separately from version control.  All of your team can run the script to set up the same environment.  

You can copy the archive files back to the depends folder at a later date, and run the script, even if the original links stopped working.  

Doing it like this allows you to work on new stuff and old stuff at the same time, without the various libraries conflicting with each other, or trying to build 'the old version' with new tools.  Though the Windows/OS X/iOS builds are hopeless for that, without an archived virtual machine.

There are specific additional steps for [Adobe AIR](https://github.com/pingnak/AIRvsCocos/wiki/AIR) and [Cocos](https://github.com/pingnak/AIRvsCocos/wiki/Cocos).

## Customizing Things

Each build.xml has a build.properties.  In there, you can rename the project, set up details for the project, custom build settings, etc.  Lots of code comments in there, and the build.xml.

### Setup

If I haven't updated this project in a while, you'll probably want to update setup.xml and setup.properties.  It's mostly just a list of things, to download and unpack, then generate some definitions for Ant scripts and shell scripts to use.  Once you get past the ugly, it is pretty straight-forward.

The files are kept with the project, instead of being made 'global' for your system.  This way you can work on a 'current' game, and 'older' games, with the version of Cocos and all of the SDKs/APIs that you originally built that 'older' game on.

If you're making another project at the same time, you can copy the depends file/folder into that one, instead of re-downloading them.  Or copy from your own backups, since download links come with no guarantee that they'll still exist, later on.

### AIR

The deploy folder is a bit busy.  I just dumped everything in there, wholesale, including the build outputs.  The 'Descriptor-*.xml' files set up platform specific details.  The individual platform folders are for your icons and whatever other platform-specific resources get packaged into the app.

For the 'native' AIR installer, you need to run Windows/OS X to get one or the other.  Android/iOS and AIR apps (that rely on Adobe AIR already being installed) builds don't care what platform they are built on.

I include AIR because it's not only an alternative for building iOS/Android/PC/Mac things, but also because it is handy for building tools, like ones to export 2D artwork from Flash.

### Cocos

The Cocos content goes into a sub-folder, named the same as your project.  Treat the whole thing as 'intermediate files'.  Use the 'src' and the 'res' and the 'myframeworks' folders in the root.  The 'resource.js' and 'project.json' files are generated automatically for each build, and the files are copied+preprocessed into the appropriate locations.

The various icons and details come out from the 'myframeworks' folder, into the variously platform named folders, where you can maintain them.  Add these to version control.  Also, make any changes to 'AndroidManifest.xml' that you need to, if you're going to make an Android build.

The Android build is the only 'universal' build that works on all development platforms supported by Cocos2d-js.  The Cocos\myframeworks\android contains *your* copy of the AndroidManifest and your android key.

For iOS, there is an Xcode project buried in the Cocos\'Example'\frameworks\runtime-src\proj.ios_mac folder.  Under OS X, you'll need to import your mobileprovision and developer certificate, and tweak a few settings in there, especially when you finally get to submitting it to the iTunes store.

