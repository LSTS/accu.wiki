Things needed:
* [JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (tested with [openjdk](http://openjdk.java.net/))
* [Eclipse](https://www.eclipse.org/) 
(tested with [Luna](https://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/lunasr1))
**OR** [Android Studio](http://developer.android.com/sdk/index.html#top): [Instructions to import using Android Studio](https://github.com/LSTS/asa/wiki/Import-using-Android-Studio)
* [Android SDK](http://developer.android.com/sdk/index.html#download)
* [Eclipse Android Plugin](http://developer.android.com/sdk/installing/installing-adt.html)
* Android SDK Packages for the target Android SDK Version.
[Instructions to import using Android Studio](https://github.com/LSTS/accu/wiki/Android-Studio-Import-Github-Project)

#### Installing required Android SDK Packages
[Open the Android SDK Manager](http://developer.android.com/tools/help/sdk-manager.html):
<br>
Install the Android API, at the time of writing: Android 5.0(API 21).
<br>
Check Android API Level in 
[AndroidManifest.xml](https://github.com/LSTS/accu/blob/master/AndroidManifest.xml), 
loook for:
<br>
`<uses-sdk android:minSdkVersion="X" android:targetSdkVersion="Y" />`
<br>
The targetSdkVersion will be used in the build process. That's the one you need to have.
<br>
Make sure to select the **whole folder** of the API Level Required.

##### If problems presist do a clean of all projects:
Project->Clean...->Clean All Projects->OK