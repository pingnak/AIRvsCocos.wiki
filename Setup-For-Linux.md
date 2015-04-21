# Setup For Linux

You'll want to put Ubuntu 14.04 LTS onto a virtual machine.  If you're already in Linux, add 'VirtualBox' to the 

Cocos2d-js calls for very specific versions of Ubuntu.  I recommend you set up a virtual machine just for building Cocos2d-js.  It only supports that Linux, and Android.

    sudo apt-get update

    sudo apt-get install -y openjdk-7-jdk ant git gitg cmake libx11-dev libxmu-dev \
        libglu1-mesa-dev libgl2ps-dev libxi-dev g++ libzip-dev libpng12-dev \
        libcurl4-gnutls-dev libfontconfig1-dev libsqlite3-dev libglew-dev \
        libssl-dev p7zip-full

(Note: The 'sudo apt-get update;' is only needed once.)

Recommended additional parts: 

    sudo apt-get install -y imagemagick pngquant optipng sox lame audacity

Now you can get the project...

    git clone https://github.com/pingnak/AIRvsCocos.git

Then jump through the SDK download hoops...

    ant -f setup.xml

(This will take a good, long while, downloading things without much status.)

Then look at this doc...

http://www.cocos2d-x.org/wiki/Linux_Installation_and_Setup
