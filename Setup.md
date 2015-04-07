Always, always, always review scripts, before you run them.  Even these.

## Super Brief Version:

Get the latest 'Apache Ant' working.

Run 'ant -f setup.xml', and go have lunch, or watch TV, or something.

Finish the Android SDK downloads in its tool, if you're working with Android (and take another break).

In the Cocos folder, run 'ant init'.  This builds a Cocos project, it is pretty quick, relative to the other steps.

##JAVA JDK

JAVA JDK required by ant, almost almost all of the other krazy-glue, too.  It is probably already installed, but if not, get it from here...

https://www.java.com/en/download/faq/develop.xml

For OS X+AIR, see the notes about another JAVA runtime that you may want or need.

## Apache Ant

Download and install Apache ANT first.  

http://ant.apache.org/

## Other Recommended Tools

https://github.com/libimobiledevice/ideviceinstaller

http://www.imagemagick.org/

http://pngquant.org/

http://optipng.sourceforge.net/

http://sox.sourceforge.net/

http://lame.sourceforge.net/

http://audacity.sourceforge.net/ (The only GUI tool in the list)

###ANT for Windows

https://ant.apache.org/manual/platform.html

You'll have to do this one step manually.  Unzip it somewhere, and add it to your PATH.  Don't go looking for a 'Windows installer'.  Practically everything good and free and open source and beautiful in the world has a third party 'Windows Installer' tacked onto it, that is chock full of malware, to turn it all into... poop.

To build any Windows native targets, Cocos2D requires Windows Vista or later, running Visual Studio 2012, or later. In practice, it complained specifically for 2011, 2012, when building. If you're just targetting Web/Android, you don't need it. Also note that the 'Community' edition ONLY supports Win32.

http://www.cocos2d-x.org/wiki/Cocos2d-x

###ANT for OS X 

I can't recommend Homebrew enough, for these things...

http://brew.sh/

brew install ant

Recommend: 

brew install ant imagemagick pngquant optipng sox lame ideviceinstaller

If you already have 'MacPorts' installed, do it that way.

https://www.macports.org

###Debian Linux (Ubuntu/Mint/etc.):

sudo apt-get install ant

Recommend:

sudo apt-get install audacity ant imagemagick pngquant optipng sox lame audacity ideviceinstaller  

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

### Adobe AIR SDK

To work in the AIR folder, you're done, other than the .p12 certificate fun and games for iOS.  The AIR and Android .p12 files will be auto-generated.  I will write a separate wiki page for that....

For OS X, you will probably need the legacy JVM, to debug or generate a document.

https://support.apple.com/kb/DL1572?locale=en_US

Read the build.xml in the AIR folder, for details.

### Cocos2d-js

In the Cocos folder, invoke 'ant init'.  This will create the Cocos2d project.  Like the AIR version, the Android .p12 file will be auto-generated, if you don't provide them.

cd Cocos

ant init

After a minute or so of churning, be sure to exclude that 'Example' folder from your version control.  It has a couple of leftover settings for the XCODE project that you'll have to re-do, but everything else will be generated for you.

If that Cocos2d project melts down, or you're fickle, and want to move it somewhere else, you can always delete that folder, and run 'ant init' on it, again.  That is part of the reason why it's structured that way.  Once you've built a couple of different kinds of revisions, there will be tens of thousands of files in there.  Even if you painstakingly included/excluded all of the right files, just scanning it for differences takes a long time.  Your editor or IDE's 'Project Tree' will be negatively impacted with all of that stuff in there, as well.

## Customizing Things And Setting Up

Each build.xml has a build.properties.  In there, you can rename the project, set up details for the project, custom build settings, etc.  Lots of code comments in there, and the build.xml.

### AIR

The deploy folder is a bit busy.  I just dumped everything in there, wholesale, including the build outputs.  The 'Descriptor-*.xml' files set up platform specific details.  The individual platform folders are for your icons and whatever other platform-specific resources.

### Cocos

The Cocos code goes into a sub-folder, named the same as your project.  Treat the whole thing as 'intermediate files'.  

The various icons and details come out into the 'myframeworks' folder, into the variously platform named folders, where you can maintain them.  Add these to version control.  Also, make any changes to 'AndroidManifest.xml' that you need to, if you're going to make an Android build.

## A Note About Virtual Machines

It's super convenient to have a virtual machine.  VirtualBox (free) works on all platforms, and inexpensive programs, like Parallels (Mac) work really well.  Setting something like this up, and building/testing on multiple projects is a big enough job, without setting up multiple, physical computers.

Also, a virtual machine makes an excellent project backup. After you put those man-years of time and bushels of cash, blood sweat and tears into developing something, about three years is the limit. That is, before the latest compiler thinks your code is 'malformed', the tools, and everything else related to the project either can't be found, or can't be installed on a modern machine anymore. 

With this in mind, be sure to make a virtual machine as a 'snapshot' of the development environment you used. It should contain the 'right' version of every tool you ever used to edit art, animation, audio, code, and all of the APIs and dependencies to build it right, from scratch. Ten years from now, you should still be able to 'boot' that virtual machine, and you'll be damned glad you had it. It makes one file or folder of easily backed up content, and becomes a preconfigured art/sound/development environment in a can.

How cheap are terabytes of storage on external media?  Super cheap!  There's no excuse.  MAKE them cough up the original contents.  It's inexcusable to have 'flat' bitmaps or mp3 files, with all of the elements baked in.  It's the same as a programmer giving you an executable, but no source code.

Back it up properly. Nobody likes getting a bunch of stray bits and pieces, and a job of piecing a game back together from that. Back up the PDF files with the layers. Back up the raw sound and music multitrack projects with their samples.  The 3D models and meshes and textures and animations in the original format.  Back up the tools that know how to open it all, without *importing* 'old' data (in a buggy way), as well. Or you (or someone else) will suffer. It'll certainly cost a lot less to make that 'minor update', or rebuild to support a new platform, later on.

**VirtualBox** is Free, Open Source Software, so it will never disappear.  Even if Oracle has yet another big fit of stupiditis, it will just be forked.  It has in fact already been forked.

https://www.virtualbox.org/

https://github.com/vboxme/Portable-VirtualBox

http://www.twistedlincoln.com/projects/icebox-virtual-machine

**Parallels** is long established on OS X.  Really nice integration.  You need this,
if you have a Mac.

https://www.parallels.com/

**VMWare** has been around a long, long time.

http://www.vmware.com/

**Microsoft's Virtual PC**  I can't guarantee they'll continue to support it in six months, or make you pay to use it later, or whether it will support your older VM files, later on.  Long, bitter experience as a Microsoft developer taught that this is just how they tend to operate with these 'accessories' to their OS.  It will work, right now, for now, and probably work well, like all of their developer tools.  For now.  Roll the dice on whether this is a good tool to choose, for 'the future'?  Not me.  Too much scar tissue from being burned.

http://www.microsoft.com/en-us/download/details.aspx?id=3702