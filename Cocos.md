# Cocos2d-js

In the Cocos folder, invoke 'ant init'.  This will create the Cocos2d project.  Like the AIR version, the Android .p12 file will be auto-generated, if you don't provide them, though you should add a consistent .p12.

cd Cocos

ant init

After a minute or so of churning (several minutes on a mechanical hard disk, or over a network), you'll get the 'Example' project, along with a '.gitignore' exclusion for it.  Ignore that 'Example' folder from your version control.  It has a couple of leftover settings for the XCODE project that you'll have to re-do, if you re-create it, but everything else will be generated for you.

ant all

This will build all of the targets that your platform can build.  

## Configuring build.xml and build.properties

You'll probably want to remove targets that you won't be building from the build.xml.  If you don't like the way cocos or I launch it, change it.  I was only able to build the win32 target for Windows (since Microsoft wants a fortune for 'full' Visual Studio), and have not yet tested the native Linux target, except to build Android with it.  I didn't have the right VM set up.  When Cocos2d-js says 'At least Ubuntu 14.xxyyzz', they really mean *that version, and only that version*.  It should be straight-forward to set up a VM just for this.

The build.properties has most of the configuration details set up in it.  Set it up for your game.

There are some build.preprocess.xml, build.debug.xml and build.release.xml files, that are defined as entities and token-pasted into the build script copies of source files, as regular expression substitutions.  If you're just going to make a constant, put it into build.preprocess.xml.  The debug/release versions are for selectively adding/removing code for those general cases.  Pay attention especially to the code in build.xml that constructs the project.json.  You may wish to add/remove dependencies for your game.

## Where To Find Other Things

The Cocos content goes into a sub-folder, named the same as your project.  Treat the whole thing as 'intermediate files'.  Use the 'src' and the 'res' and the 'myframeworks' folders in the root.  The 'resource.js' and 'project.json' files are generated automatically for each build, and the files are copied+preprocessed into the appropriate locations.

The various icons and details come out from the 'myframeworks' folder, into the variously platform named folders, where you can maintain them.  Add these to version control.  Also, make any changes to 'AndroidManifest.xml' that you need to, if you're going to make an Android build.

The Android build is the only 'universal' build that works on all development platforms supported by Cocos2d-js.  The Cocos\myframeworks\android contains *your* copy of the AndroidManifest and your android key.

For iOS, there is an Xcode project buried in the Cocos\'Example'\frameworks\runtime-src\proj.ios_mac folder.  Under OS X, you'll need to import your mobileprovision and developer certificate, and tweak a few settings in there, especially when you finally get to submitting it to the iTunes store.

#


# Managing Change With 'ant init'

If you make seemingly minor changes *after* you've built the project, it will often break things.  There's no way to 'clean up' or repair the build through Cocos.  Moving/renaming folders, like someone else checking out the project, and attempting to build it, will also cause Cocos to break.

Except you can always invoke 'ant init' again.  Just blow away the whole 'Example' folder, and you can have a fresh build.  You'll still have to go in and dink a couple of things in XCODE, if you're doing iOS stuff, but that's about it.

If that Cocos2d project melts down, or you're changing settings, or you want to move it somewhere else, you can always delete that 'Example' folder, and run 'ant init' on it, again.  That is part of the reason why it's structured this way.  The other part, was that Cocos literally moves around the contents of its 'src' folder, while building.  If you interrupt a build (or attempt multiple concurrent builds), the contents of that 'Example/src' folder can turn up *empty*.  How scary is that?  Even with version control, it can be hours between check-ins.  Interrupting builds often made later builds break, too.

Another reason it's structured this way is that once you've built a couple of different kinds of platforms, there will be tens of thousands of files and gigabytes of intermediate content buried in there.  Even if you painstakingly included/excluded all of the right files, just scanning it for differences takes a long time.  Your editor or version control or IDE's 'Project Tree' will be negatively impacted with all of that stuff in there.  Besides, they wouldn't be the 'right' files with the right paths, on someone else's computer, anyway.  Or maybe your own computer, at some future date.

So, I copy/preprocess content into the 'Example' project folder, and copy the results out, and treat it all as 'intermediate junk'.

