#Adobe AIR vs Cocos2d-js

##Introduction/History

Overall this package came from a compromise.  I had a finished project in Cocos2D-js-v3.3, but I couldn't get an 'AdMob' plugin to work in a timely fashion.  Google recommended a tool, completely in Chinese.  I tried several versions of Android NDK/SDK, and versions of Cocos2D-js, every available example on the web, and the permutations thereof.  Nothing worked.

So I ended up porting the whole thing to Flash, in about four days, and using a commercial library to do it.  It was quicker than solving an 'impossible' problem, that nobody else had any solution to.  

Cocos2D-js has a lot going for it.  It runs on lots of browsers.  It runs on lots of platforms as 'apps'.  It runs well.

Rewriting the whole game was faster than getting 'iTunes Connect' to review the 'no ads' version, and complain about having 'iOS' in the title, too.  That's from ONE SINGLE FILE, that Cocos copies into its project.  It's trivial to fix... but not after you've touched it with XCODE, and used the project in any way.  In the build.xml, it's repaired like this...

    <replaceregexp match="${targetname} iOS" replace="${targetname}" flags="g" byline="true">
        <fileset file="${targetname}/frameworks/runtime-src/proj.ios_mac/Example.xcodeproj/project.pbxproj" />
    </replaceregexp>

(That's replacing 'Example iOS' with 'Example', in that *one file*.)

The 'iTunes Connect' submission tool also automatically complains about missing icons, and a minimum version required for iPads.  Those need to be fixed in the XCODE project, manually.

The Eclipse based 'IDE' debuggers were little better than their trace log window.  I could set breakpoints, but I couldn't inspect anything from the Javascript.  It would crash in the depths of the Cocos2D native code, with nothing to reference back to in the original source code, or any indication of what I did 'wrong'.  I could only effectively debug in Javascript, in any web browser's debugger, but the IDE's debugger for 'native' apps was worthless.  Both debuggers were.  Fortunately, I have decades of experience with shotgun debugging and logging, without debuggers, at all.  So no problem for me.  Just a bit inconvenient to be ready to commit a day's work, build the 'app', and see I had another couple of hours of work... every single time.

While 'Cocos Studio' looks promising, so far I have yet to figure out how to make a simple cel animation play from its output.  It shouldn't be that hard.  But it seemed to be that hard.  It's still extremely handy for layout and design and getting a convenient 'sprite sheet'.  Hopefully something will work 'out of the box', the next time that I try using it, with new versions of Cocos2d-js and Cocos Studio.  I'll definitely 'try harder', assuming I have the time to on the next project.

The single most awful thing, was watching the content of the 'src' folder disappear.  It still does it in 3.5.  Interrupt a build ('Oh, one more thing... Ctrl+C'), or run more than one build, in different shells, and things go very, very wrong.  Especially don't interrupt the initial build for your targets.

##What I did for Cocos2D: A Gauntlet Build

In the past, using various 'wizzard' tools, but supporting a client who was... not very technical, but insisted on 'build requirements', I kept two copies of the source.  One version that I used, with all kinds of useful 'magic', like code generation from macro templates, and another version that it made, that conformed to their precise requirements for an absolutely crappy development environment.  I got away with it, because they really couldn't tell the code was preprocessed and pretty-printed.

So, for Cocos2d-js, I added an ant script on top of the Cocos invocation, and treat the entire Cocos project folder (made with 'Cocos new...') as an 'intermediate' build stage.

* Pull out the icons and android manifest to a 'myframeworks' folder, and publish them back to where 'cocos compile' is looking for them, and where they can be comfortably added to version control.

* Put the scattered bits of source code in one folder.  Where they won't disappear, and also where I can *preprocess* them on the way back into the intermediate project, when built.  I always disliked not having some hard constants and copy/pasting trivial things between html/js/etc. bits.  Now I can bake certain things into the code, instead of making javascript 'find' them in a dictionary.  I can also do some limited conditional compilation.  You know, so 'assert' and 'trace' statements don't evaluate their parameters, before being ignored.

* Collect the outputs into a folder that can either be added or ignored from version control, separately from the Cocos 'Publish' folder.

* Put the res folder under *my* control.  While this is little more than 'copy', at the moment, I would like to control what certain editions of the game publish (or not), or probably do some png optimizations, and other things to the sounds on the way over, for a 'web' version to be smaller, while the 'app' versions are allowed to be 'bigger'.  This will be in my personal build, since it adds a lot of tool dependencies (which I mention in the [Setup](https://github.com/pingnak/AIRvsCocos/wiki/Setup) wiki page).  I'm not sharing in this project, because I probably can't make it work under Windows/CMD.

* I wanted to make sure any other team member could pick up the project from version control, and have at least a fighting chance of building it.  Rather than checking that Cocos2d tree from version control, or an archive, only to discover a bunch of intermediate 'crud' and mixed build source and dependencies, some that all want a specific path on the machine that they were created on, and perhaps only worked with one specific version of the SDK.

* Above all, since I ended up 'replacing' Cocos so many times, while troubleshooting and trying to add ads, I wanted to make sure I could replace it at will, for older/newer versions, without having to do too much 'fixing'.

##Comparing Cocos2D-js and Adobe AIR

###Pros

* Free, Open Source
* Supports: Linux (SteamOS), Windows, Windows Phone, OS X, Android, iOS and WebGL/HTML5 on most newer devices
* Lots of community/web support
* Some plugins... not well supported.  May be better supported in Chinese.
* Works with Cocos Studio
* Downright snappy performance, even on mobile browsers.  Surprisingly so.

###Cons

There look like a lot of 'cons', but many of these may be 'minor', and many are addressed by this project.
* Cocos Studio needs external art from *somewhere*.  Make it, chop it up, put it back together... and I haven't found a way to run animations from Cocos Studio, in a game, yet.  Just rebuild lists of cc.Sprite frames, to play with a cc.Animator, manually.  Then I noticed 'ccs', but there are no examples.
* Text .json CCS resources are slow to load, when somewhat complex.  I would prefer it exported source code, rather than text, to parse and assemble objects.
* Generates ' iOS' in file name, that Apple won't accept.  You can't just rename the file.  It's built that way to the bones.  Changing how it *generates* filenames is no simple task, once you've already built on the default project.
* You are *required* to use XCODE, for iOS/OSX builds.
* You are *required* to use Visual Studio, for Microsoft platform builds.  That costs a fortune, beyond win32 builds.
* Generates around a gigabyte of crap in its project, once you've built every bit.
* That 'crap' is mixed with a very few things that you 'need', but are hard to find.
* A project is very unlikely to come back down from version control, and build on another machine, without re-creating it and copy/pasting content from the 'original'.
* Content in the 'src' folder can vanish, if you interrupt the build process, or attempt more than one build.  Yes, that's *your source code* that 'vanishes'.  A pretty serious bug.
* Steep learning curve.  It's not a complex library, but there is only a modest likelihood that what works in Javascript will work on other builds, the first time.  Test before you commit!
* Required LOTS of external tools/dependencies, as you add platform outputs to the build.  Android SDK, NDK, XCODE.  Keep track of what version of what you used for a multi-platform release.  There's over a hundred combinations to get it 'wrong', for every 'right' way.
* Admob support currently broken/absent, pending 'AnyAPI 1.5' release.  AnyAPI came out, in English, but it is dependent on Chinese web pages, in Chinese.  If you are bloody-minded and persistent enough, it's actually possible to make things happen with Google Translate.  I have not verified if it is working.

##Adobe AIR SDK v17

http://www.adobe.com/devnet/air/air-sdk-download.html

###Pros
* Free (though not free, open source)
* Supports: Windows, OS X, Android, and iOS
* Builds iOS apps under Windows
* Reasonably mature
* Lots of plugins and support
* Plays well with Adobe Flash (any version you have)
* No need to deal with lots of external libraries/toolkits, to build.
* Builds quickly

###Cons
* Quietly dropped Linux support a few years back, so there goes Steam, as a target.
* No longer supports building a Flash plugin app.  The Adobe Flex SDK is nearly identical, however.  AIR just seems to lacks the libraries from Flex SDK.
* Lackadaisical platform support, in general.  I get the impression that Adobe has given up on competing for any kind of platform dominance, let alone market share.
* Flash plugin is much maligned nowadays, so 'everyone wants' web compliant apps, now.
* They actually dropped the Flash target from AIR SDK.  Flex SDK still works.  Adobe Flash will build from this code, too, as long as you set the project up right.
* Mediocre performance, according to what you allow the artists to get away with.  Beware of letting your artists use lots of detailed 'vector' art.  It looks pretty, it's compact, but it's costly at runtime, and mobile platforms will suffer.
* If you are exporting Flash animations to Javascript through a tool, most libraries (including Cocos2d) require some very specific kinds of compromises... the sort that are nearly impossible to explain to most artists/animators.
* The native Linux build has some... very complex configuration requirements.  Only certain versions of certain Debian (Ubuntu) releases.  It was easy enough to get the Android build working, but I'll need to configure a new virtual machine to build a native Linux target.  You could only possibly get that version of Linux, and Android support from the Linux build side, anyway.

## Apache Flex SDK

http://flex.apache.org/dev-faq.html

An open sourced fork of Adobe's Flex SDK.  I have not used it (yet), but it is very similar, and it's been around for a while.

###Pros
* Free, Open Source
* Supports: Linux, Windows, OS X, Android, iOS, BlackBerry QNX. 'Coming Soon': Javascript/HTML5

###Cons
* I was not able to successfully configure it.  Too many flaming hoops, too little motivation, at this time.

* Even if it eventually supports 'HTML5', so does typing Javascript code into a text editor.

## Common Pros and Cons

### Web and HTML5 vs. Flash, and Other Concerns

* Where there is a Flash plugin or AIR, the support and behavior of your game is extremely consistent, and very debuggable.  Internet Explorer was the only exception, when downloading raw text/data, and monitoring progress.  Yes, Microsoft even managed to screw up Flash apps, within their browser.

* Naturally, 'where there is a flash plugin' doesn't include the phones and tablets and set top boxes and other gizmos that a paying customer wants...  but in many cases for 'set top', neither is there HTML5 support sufficient to run a game.

* Naturally, what works on a multicore desktop machine with a discrete GPU as big as your car, doesn't work so well on a low power CPU/GPU, on batteries.  Hence, Flash was dropped on Android.  But HTML5 usually isn't any better.

* So far, it looks like the web build for Cocos2d-js is pretty solid, if it runs at all.  I was able to run the 'web' output on most of the browsers and gadgets at my disposal, for testing.  At least OS X, Windows, Android and iOS browsers.

* The greatest weakness that 'web games' share is that they are necessarily pretty small/simple.  On a mobile platform, over the wireless network, it could be expensive to download that game, every time you want to play it.  The delay when that download occurs can turn your players away.

* If you can package that up as an 'app', and put it on a mobile device, it can be more detailed, and start up right away, and not devour a user's data.

* If you wait until the end, to test mobile platforms, even if it is 'web only', right now, you will suffer, later, *when* they ask for an 'app'.  Lots of convenient little constructs in Javascript don't work (or CRASH) the native runtimes in Cocos2d-js.  Like making a 'class' inside a function, with callbacks, for something like a 'bullet', or to manage an 'explosion', or moving a Node from one owner to another.  You can either do that while you develop, and everything is fresh in your mind, or all at once, later on, when it all looks so... *unfamiliar*.

* Naturally, the 'Cocos2D IDE' debuggers don't really give a lot of detail about your Javascript code, and what you did 'wrong' (that worked perfectly in every browser).  Sometimes it just doesn't start.  Black screen.  You'll have to do a lot of shotgun debugging and trace log watching.  It's much easier to do that while you're actively developing it, and remember what you did *today*, instead of a year from now.

