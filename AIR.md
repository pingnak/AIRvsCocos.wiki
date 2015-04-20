# Setting up the Adobe AIR SDK

## General

The AIR folder has the example for an AIR package.

The AIR/deploy folder is a bit busy.  I just dumped everything in there, wholesale, including the build outputs.  The 'Descriptor-*.xml' files set up platform specific details.  The individual platform folders are for your icons and whatever other platform-specific resources get packaged into the app.

For the 'native' AIR installer, you need to run Windows/OS X to get one or the other.  Android/iOS and AIR apps (that rely on Adobe AIR already being installed) builds don't care what platform they are built on.

I include AIR because it's not only an alternative for building iOS/Android/PC/Mac things, but also because it is handy for building tools, like ones to export 2D artwork from Flash.

You DO NOT need 'xcode' or the Android developer kit, to build from AIR SDK, exclusively.

## 32 Bit Java

There are a couple of more things you might have to do with AIR.

Type 'fdb'.  If you see a complaint about it not having a 32 bit JAVA runtime, you have more steps.

On OS X, go get a 32 bit Java runtime from https://support.apple.com/kb/DL1572?locale=en_US

On Windows, google a bit.  You'll find a 32 bit version that should be usable.

Note: This doesn't overwrite your current, 'latest, greatest' java runtime.  It installs it in parallel.  A bunch of stuff, like older Adobe Flash versions and jEdit will work, again.

Edit the 'fdb' and 'asdoc' scripts in the bin folder, wherever you unzipped the AIR SKD.  

You'll find a line like this one, at the bottom of 'fdb'...

java $VMARGS $D32 $SETUP_SH_VMARGS -Dapplication.home="$FALCON_HOME" -jar "${FALCON_HOME}/lib/legacy/fdb.jar" "$@"

Tack an absolute path onto the front of that, to the 32 bit java runtime.

/System/Library/Frameworks/JavaVM.framework/Versions/1.6.0/Commands/java $VMARGS -D32 $SETUP_SH_VMARGS -Dapplication.home="$FALCON_HOME" -jar "${FALCON_HOME}/lib/legacy/fdb.jar" "$@"

Do the same for 'asdoc'.

## Configuring build.properties

This is where you customize things, as well as the 'Descriptor' files in the 'deploy' folder.  Most of the properties are straight-forward, or commented there, as well as in build.xml.  If there is something that I had to search around for an answer to, I tend to drop the link into the code/script, too.

Mostly 'build.xml' is not meant to be edited.  You reuse that, and make changes in build.properties.

Type 'ant -p', to see a list of targets.

Building either the air or android targets will generate self-signed keys, so they can be deployed immediately.  

An iOS build requires you to go to https://developer.apple.com, sign up for the developer program, and get+install a developer certificate, then define an app and make mobileprofile from it, then download it and export a p12 file from the certificate.  Lots of help online for that.

You can mostly build and debug for the AIR target all the time, and test on the iOS/Android targets, between commits.  It's pretty reliable that what you do in AIR will run in the other builds.

Another minor caveat for iOS is that you need to add the resources to the app at compile time.  There will be no loading of swf content.  Just export as swc.  It's possible to transcribe the settings to later, CC versions of Adobe Flash, and build the AIR/iOS/Android apps, directly.

Building it with the AIR SDK, versions going back to Macromedia Flash 8 will work with AIR, loading a .swf from your project into the main app, but I believe only versions of Flash since CS5 include 'swc' export support.  Which means you'll need at least Flash CS5, to develop for iOS.


##Manual
You can build a manual for the project source from 'ant manual'.  It also does a sneaky syntax check on everything that mxmlc skips, which is nice.  I excluded it from version control, because you can just generate it.

##You don't need Flash

The other important little tidbit is that Flash is not necessary to make an Adobe AIR application.  It certainly makes it *convenient* for gaming and animation, but it's not strictly needed.

The mxmlc compiler supports an 'Embed' keyword, that lets it import sounds, images, fonts, swf files and arbitrary text/binary stuff, in any class you like, such as a 'Resource' class.  Just keep in mind that you can't really use a swf (especially MovieClips in it), with an iOS build.

http://help.adobe.com/en_US/flex/using/WS2db454920e96a9e51e63e3d11c0bf60546-7ff2.html

    
    package 
    {
        public class Resource 
        {
            [Embed(source="./res/mysprite.png")]
            public static const MtSprite:Class;
        
            [Embed(source='./res/MyriadWebPro-Bold.ttf', 
                fontWeight='bold', 
                fontName='myBoldMyriadFont', 
                mimeType='application/x-font', 
                embedAsCFF='true'
            )]
            public static const myfont : Class;
    
            [Embed(source="./res/sample.mp3")]
            public static const myNoise : Class;
        }
    }

It works in 'regular' actionscript source code.  I don't understand what Adobe loves so much about that abominable 'mxml' script that they dump all of their examples into, but whatever.  It's still readable, between the crud.

