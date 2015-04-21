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

The Eclipse based 'IDE' debuggers were little better than their trace log window.  I could set breakpoints, but I couldn't inspect anything from the Javascript.  It would crash in the depths of the Cocos2D native code, with nothing to reference back to in the original source code, or any indication of what I did 'wrong'.  I could only effectively debug in Javascript, in any web browser's debugger, but the IDE's debugger for 'native' apps was worthless.  Both debuggers were.  Fortunately, I have decades of experience with shotgun debugging and logging, without debuggers, at all.  So no problem for me.  Just a bit inconvenient to be ready to commit a day's work, build the 'app', and see I had another couple of hours of work... almost every single time.

While 'Cocos Studio' looks promising, so far I have yet to figure out how to make a simple cel animation play from its output.  It shouldn't be that hard.  But it seemed to be that hard.  It's still extremely handy for layout and design and getting a convenient 'sprite sheet'.  Hopefully something will work 'out of the box', the next time that I try using it, with new versions of Cocos2d-js and Cocos Studio.  I'll definitely 'try harder', assuming I have the time to on the next project.

The single most awful thing, was watching the content of the 'src' folder disappear.  It still does it in 3.5.  Interrupt a build ('Oh, one more thing... Ctrl+C'), or run more than one build, in different shells, and things go very, very wrong.  Especially don't interrupt the initial build for your targets.

