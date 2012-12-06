## Requirements
For building according to the instructions here, you need to run linux.  Cygwin/mingw might be able to be made to work, but in the end will cause more headaches than it's worth. The build can be done either on an install of linux running on hardware or a virtualized install running under something like VMware player. This build was done using the following:
Ubuntu 11.10 (under vmware player)

### Things to install: (sudo apt-get install ... )
You're going to need to install the following packages, some of them are strictly necessary, but we want to be able to do a native build of Frogatto in addition to the android build.
ccache  
libsdl-image1.2-dev  
libsdl-mixer1.2-dev   
libsdl-sound1.2-dev  
libsdl-ttf2.0-dev  
libsdl1.2-dev  
git  
openjdk-7-jdk  
openjdk-7-jre  
ant  
libboost-all-dev (you don't actually need all of them, this makes typing easier)  
g++  

### Installing from github
Grab a copy of frogatto from github and the android port of SDL that we're going to be using.  
cd ~  
git clone git://github.com/frogatto/frogatto.git  
git clone git://github.com/pelya/commandergenius.git  

### Installing the SDK/NDK
Grab the android SDK from this page http://developer.android.com/sdk/index.html
At the time of writing the current version is r17.  
cd ~/Downloads  
wget http://dl.google.com/android/android-sdk_r17-linux.tgz  
Grab the android NDK, currently we use the third party CrystaX version from http://www.crystax.net/en/android/ndk, plus it comes with GCC 4.6.3.  
cd ~/Downloads  
wget http://www.crystax.net/en/download/android-ndk-r7-crystax-5.beta2-linux-x86.tar.bz2  

Extract both of these into your home folder.  
cd ~  
tar xvfz Downloads/android-sdk_r17-linux.tgz  
tar xvfj Downloads/android-ndk-r7-crystax-5.beta2-linux-x86.tar.bz2  

Configure your paths for development, assuming you used the packages above.  
export PATH=$HOME/android-sdk-linux/tools:$HOME/android-sdk-linux/platform-tools:$HOME/android-ndk-crystax-5.beta2:$PATH  

You most likely want to add that to your ~/.profile file as well.  

In order not to get frustrated and assuming you eschew gui editors and use vi, add the following to ~/.exrc  
:set ts=4  
:set autoindent  
:set showmode  
:set wrapmargin=0  

Next you'll need to install some SDK components into your android sdk. type 'android' to bring up the gui, at a minimum I would install.  
Tools/Android SDK Platform-tools  
Android 1.6/* (API 4)  
Android 2.3.3/* (API 10)  
Android 3.1/* (API 12)  
Ideally you probably want to install them all. If it comes in with a logon prompt to a developer site you can logon with the appropriate credentials if you have them, otherwise just hit cancel, that component will be skipped.

### Setting up the project
Time to set up the project (finally).  
cd commandergenius/  
mkdir project/jni/application/frogatto                         (this directory actually already exists, doing it just in case)  
ln -s ~/frogatto project/jni/application/frogatto/             (symbolic link to sources in build tree)  
rm project/jni/application/src  
ln -s frogatto project/jni/application/src  
cd src/  
ln -s frogatto/android/AndroidAppSettings.cfg AndroidAppSettings.cfg  
ln -s frogatto/images/os/android/icon.png icon.png  
mkdir AndroidData  
ln -s ../frogatto/images/os/android/logo.png logo.png  
cd ~/commandergenius/src/frogatto/  
zip -r ~/commandergenius/src/frogatto-data.zip data/ images/ sounds/ music/  
cd ../AndroidData  
split -d -a 3 -b 1000000 ../frogatto-data.zip data.zip  
cd ~/commandergenius/project/res  

./ChangeAppSettings.sh  
android update project -p project -t android-12  

Of course nothing is ever quite as easy as it should be and before your can build everything, you need to rebuild
the boost libraries, as the supplied ones don't work. Note that compiling boost and getting it right is extraordinarily
painful. It's great fun ending up with an IA32 file when you want an arm file. Or a single mistake with a path and nothing
builds.  Basically the following project requires you use the android-ndk-r7-crystax-5.beta2 NDK.  God have mercy on your
soul if you need to update it to a different version.  
cd ~/commandergenius/project/jni/boost/src  
git clone https://github.com/MysticTreeGames/Boost-for-Android  
cd Boost-for-Android  
./build-android.sh  

You should now have a build/ folder with include/ and lib/ sub-folders.  If everything was successful
the build/lib folder should look roughly like this:  
libboost_date_time-gcc-mt-1_45.a   libboost_program_options-gcc-mt-1_45.a  libboost_system-gcc-mt-1_45.a  
libboost_date_time-gcc-mt.a        libboost_program_options-gcc-mt.a       libboost_system-gcc-mt.a  
libboost_filesystem-gcc-mt-1_45.a  libboost_regex-gcc-mt-1_45.a            libboost_thread-gcc-mt-1_45.a  
libboost_filesystem-gcc-mt.a       libboost_regex-gcc-mt.a                 libboost_thread-gcc-mt.a  
libboost_iostreams-gcc-mt-1_45.a   libboost_signals-gcc-mt-1_45.a  
libboost_iostreams-gcc-mt.a        libboost_signals-gcc-mt.a  

Now we just need to copy the include files and library files to the correct locations in the build tree.  
cd ~/commandergenius/project/jni/boost/include  
rm -rf *  
ln -s ../src/Boost-for-Android/build/include/boost-1_45/boost boost  
cd ~/commandergenius/project/jni/boost/lib  
mkdir arm-linux-androideabi-4.6.3  
cd arm-linux-androideabi-4.6.3  
ln -s ../../src/Boost-for-Android/build/lib/libboost_date_time-gcc-mt-1_45.a libboost_date_time.a  
ln -s ../../src/Boost-for-Android/build/lib/libboost_filesystem-gcc-mt-1_45.a libboost_filesystem.a  
ln -s ../../src/Boost-for-Android/build/lib/libboost_iostreams-gcc-mt-1_45.a libboost_iostreams.a  
ln -s ../../src/Boost-for-Android/build/lib/libboost_program_options-gcc-mt-1_45.a libboost_program_options.a  
ln -s ../../src/Boost-for-Android/build/lib/libboost_regex-gcc-mt-1_45.a libboost_regex.a  
ln -s ../../src/Boost-for-Android/build/lib/libboost_signals-gcc-mt-1_45.a libboost_signals.a  
ln -s ../../src/Boost-for-Android/build/lib/libboost_system-gcc-mt-1_45.a libboost_system.a  
ln -s ../../src/Boost-for-Android/build/lib/libboost_thread-gcc-mt-1_45.a libboost_thread.a  
cd ~/commandergenius/project/jni/boost  
Edit Android.mk and change the three instances of arm-linux-4.4.0 to arm-linux-androideabi-4.6.3  

cd ~/commandergenius  
./build.sh                                                  (Finally start building stuff)  

If everything is successful and you had an android device with usb connected, it should have installed the application on your phone.  If not you'll need to manually copy the application across and use some sort of App Installer application from Google play to install it.  The application can be found as ~/commandergenius/project/bin/MainActivity-Debug.apk
