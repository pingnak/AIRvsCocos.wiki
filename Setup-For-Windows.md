# Setup For Windows

What would any conglomeration of build tools be, without a special, dedicated setup instructions for backslashes and several completely different, wonky shells and GUI-only configuration steps?

To build any Windows native targets, Cocos2D requires Windows Vista or later, running Visual Studio 2012, or later. In practice, it complained specifically for 2011, 2012, when building different targets. Also note that the 'Community' edition ONLY supports Win32.  You need to *pay* to support their Phone and other targets.

http://www.cocos2d-x.org/wiki/Cocos2d-x

##JAVA JDK

JAVA JDK required by ant, and almost almost all of the other krazy-glue, too.  It is probably already installed, but if not, get it from here...

http://www.oracle.com/technetwork/java/javase/downloads/index.html

Also, add that 'C:\Program Files\Java\jdk1.8.0_45\bin' (or wherever 'bin') folder, from wherever JAVA JDK installed its self, to your PATH.  That contains some extra, useful tools, especially 'keytool', which can be used to generate the self-signed certificate for Android.

## Editing Path, under Windows

You have to do this through 'Control Panel'.

Open Control Panel, squint real hard at the tiny text, and find 'Edit the system environment variables' (or type 'path' into the search box, if you have one).  If you have a 'My Computer' icon on your desktop, right-click on that, system settings, 'Advanced' system settings.

Add something like 'C:\config\apache-ant-1.9.4\bin;C:\Program Files\Java\jdk1.8.0_45\bin;%Path%' to the 'User variables for...' pane).  Not in the 'System' pane.  It will work there, but it's a lot of clutter to scroll through on a one line editable field that Microsoft sadistically provides, here.  The JDK needs to appear before JRE in the path.

## Apache Ant

https://ant.apache.org/manual/platform.html

You'll have to do this all manually.  Unzip the Ant binary distribution somewhere, wherever you're going to keep it, and add it to your Path.

## Visual Studio Community 2013

https://www.visualstudio.com/products/ (in the 'Downloads' tab)

With a freshly baked Windows 7 virtual machine, Visual Studio 2013 Community won't install on Windows 7.  It wants SP1, so be sure to install that through Windows Update.

## 'Helpful' installers

Don't go looking for a 'Windows installer' for Ant, or really any free tools.  Practically everything good and free and open source and beautiful in the world has a third party 'Windows Installer' tacked onto it by creeps.  It will probably be chock full of malware, to turn it all, including your computer into... poop.  Take the extra time to find the *actual* project home web site, and only get the software from there.

