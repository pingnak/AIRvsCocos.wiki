## Virtual Machines

It's super convenient to have a virtual machine, especially when performing cross-platform development.  Setting up a game project, and building/testing on multiple platforms is a big enough job, without setting up multiple, physical computers, to do it.

Also, a virtual machine makes an excellent project backup. After you put those man-years of time and bushels of cash, blood sweat and tears into developing something... about three years is the limit. That is, before the latest compilers think your 'old' code is full of errors, the tools, and everything else related to the project either can't be found, or can't be installed on a modern machine anymore, and a thousand other woes beset attempting to resurrect that 'old' project.  If you're unlucky, this can actually happen right away.  

With this in mind, be sure to make a virtual machine as a 'snapshot' of the development environment you used. It should contain the 'right' version of every tool you ever used to edit art, animation, audio, code, and all of the APIs and dependencies to build it right, from scratch. Ten years from now, you should still be able to 'boot' that virtual machine, and you'll be damned glad you have it. It makes one file or folder of easily backed up content, and becomes a preconfigured art/sound/development environment that you can hand to someone on a flash drive.

How cheap are terabytes of storage on external media?  Super cheap!  There's no excuse if you fail to back up ALL of your project.  Mini 'installers' that download the rest of a product, like Developer Studio can be backed up, and some people never even notice that it's a couple of megabytes, but once the server on the back-end of that installer is taken down, it's useless.  Make sure you get a complete backup of whatever you had to download.  Strictly demand that your artists and subcontractors cough up the original project contents.  It's inexcusable to have 'flat' bitmaps or mp3 files, with all of the elements baked in.  It's the same as a programmer giving you an executable, but no source code.  Put it in their contract, and if necessary, buy copies of the software that they used, and install it all into the virtual machine.  It sounds like a lot of work and expense, but it's as nothing, compared to re-creating some or all of the project from scratch, because you didn't take this one simple step.

Back it up properly and test it well. Nobody likes getting a bunch of stray bits and pieces that 'used to build', and a job of piecing a game back together from that. Back up the Photoshop and Illustrated files with the layers. Back up the raw sound and music multitrack projects with their samples.  The 3D models and meshes and textures and animations in the original format.  Back up the tools that know how to open and edit and build it all, without *importing* 'old' data (in a buggy way), as well. Or you (or someone else) will suffer. It'll certainly cost a lot less to make that 'minor update', or fix a bug, or rebuild to support a new platform, later on, if you have *all of the pieces*.

## A Few Virtual Machines

There are many to choose from.  Choose well.  

### bochs

The bochs emulator is a little different.  It emulates everything in software, including the CPU.  From the latest Windows, to the oldest DOS.  Even on non-Intel machines.  It's 'slow', compared to native virtual machines, but you can be certain a bochs VM will boot up, even 30 years down the line.  Well before that, you won't see much of a difference between the original native computer, and the emulated one, on the 'computers of the future'.  It's open source, and the utmost future-proof option.

http://bochs.sourceforge.net/

### VirtualBox

VirtualBox is Free, Open Source Software, so it will never disappear.  Even if Oracle has yet another big fit of stupidity, it will just be forked.  It has in fact already been forked.

https://www.virtualbox.org/

https://github.com/vboxme/Portable-VirtualBox

http://www.twistedlincoln.com/projects/icebox-virtual-machine

### Parallels

Parallels is long established on OS X.  Really nice integration.  You need this, if you have a Mac.  Period.  It even runs OS X well, as a virtual machine, which means you can archive those iOS builds with the version of Xcode that last knew how to build them.  Along with everything else.  In a couple of years, you'll probably be damned glad you did.

https://www.parallels.com/

### VMWare

VMWare has been around a long, long time on Windows and Linux boxes.

http://www.vmware.com/

### Microsoft Virtual PC

I can't guarantee they'll continue to support this even in six months, or make you pay to use it later, or whether it will support your older VM files, later on.  Long, bitter experience as a Microsoft developer taught that this is just how they tend to operate with these 'accessories' to their OS, as well as their developer products.  It will work, right now, for now, and work well, like all of their developer tools.  For now.  Roll the dice on whether this is a good tool to choose, for 'the future'?  Not me.  Too much scar tissue from being burned.

http://www.microsoft.com/en-us/download/details.aspx?id=3702
