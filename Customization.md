Always, always, always review scripts, before you run them.  Even these.

The 'build.properties' files contain a ton of customization options.  The kinds of options that you will NEED to change, for your own app.  Pay heed to the build file comments about ~/ant/build.properties.  Especially in regards to passwords and certificates, or custom debug settings on different peoples' devices, if you're in a 'team' environment.

    <property file="${user.home}/ant/build.properties"/>

Once you are familiar with this, you don't have to use the patterns I created.  Probably the first thing you'll want to do is divorce the project from either AIR or Cocos2D-js.

Most will delete the surplus dependencies from the setup.xml script, and optionally flatten the project so AIR or Cocos is in the root.  

Remove the other platforms (or don't keep them up to date) if you will only be building on only one kind of OS, if you like.  After spending any time developing on one platform, like OS X, never trust that it will build perfectly under Windows, without testing.  Testing it 'n' ways is a lot of work that most people don't want to do, and don't need to do.  I personally can not guarantee that another programmer won't need to at lest *build it* under Windows.  Certainly if a Windows native target is required, you'll need to do that.

Or add more dependencies and things to download.  Invoking 'brew' or 'apt-get' commands is no more complex than invoking any of the other things in the setup script.  Especially as you add more tools.  You shouldn't use 'sudo ant' on any of these scripts.  Let's just say *you'll be sorry*.  Separate invocations that need sudo should have sudo added to them.  Or whatever the 'runas' invocation was for that, under Windows.

Git will have littered the folder tree with my '.gitignore' files.  If you don't use git, get rid of them, and exclude the messy bits, as appropriate for your version control client.  Even with git, in production, you'll probably want to have your build targets in version control, so everyone can just 'update', to receive the latest builds.  As a public project for build scripts, that's just a lot of pointless overhead, to keep around.  Nobody needs to see bouncing smiley faces enough to download a dozen different binaries of them, when the whole point is to be able to build them.

The preprocessing stage on the Cocos2d-js project adds milliseconds to a ten-plus minute build.  If you don't like it anyway, just build it, grab the preprocessed content from the Cocos2D project, overwrite, and remove those nasty filter chains, confident that not only will you shave 28ms off your five minute build, but you'll always have to do those changes by hand, from now on, and the 'constants' will be searched for in dictionary objects, instead of compiled into the code.  But hey, some people are intimidated by the computer doing mindless, repetitive tasks for them.

Actually, the one thing the copy/preprocess stage does that some won't like, is require you to 'build', to test web debugging changes.  However, that convenience, compared to Cocos2D-js 'disappearing' your source files, is pretty minor.

Since we have ant targets for each kind of build, you can add specific commands to each kind of build.  For a 'web' build, you might want to quantize/optimize png files and recompress .mp3 files.  Or perhaps use more than one 'res' folder, for web vs. HD, vs. SD versions.  Or a 'demo' versus 'paid' versus 'adware' versions.

It's easy enough to add targets to the build, and it's even easier to remove the 'excess' ones, especially the sorts that would confuse a middle manager into believing they could get into another app store, without any labor to make/test/submit it.

I didn't test any Windows Cocos2D builds but Win32, and don't have any Windows phones.  It's all I could do, short of fork out a bucket of cash for a 'paid' multi-platform version of Developer Studio, and another stack of testing tablets/phones.

Do always test on the real thing.  That's another thing to modify the build.xml scripts for.  Android/iOS/etc. emulators behave... poorly.  You'll chase ghosts of problems that are in the emulator, or they may show the app works 'perfectly', but it makes the actual hardware HCF, then detonate.
