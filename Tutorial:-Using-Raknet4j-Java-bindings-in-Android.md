Thanks to Oliver Skawronek (https://github.com/oliverskawronek) for providing this excellent tutorial.

# Clone raknet4j
```
git clone https://github.com/hebenon/raknet4j.git
```

# Build raknet4j
1. `cd raknet4j`
2. `mvn clean install -Pdarwin`(ignore all warnings)
3. `cd raknet4j/native/android`
4. `mvn clean package -Pdarwin`(ignore all errors)

After that there should be a folder **raknet4j/native/android/target/custom-javah** which contains generated \*.h files.

# Clone RakNet
```
git clone https://github.com/OculusVR/RakNet.git
```

# Create an empty Android Project
* Application name: **RakNetTest**
* Company Domain: **example.com**
* Select form factor: leave **Phone and Tablet** and **Minimum SDK API 18**
 * Add an empty Activity to it
  * Activity Name: **MainActivity**
  * Layout Name: **activity_main**

# Create raknet4j module
* **File > New > New Module**
* Choose **Android Library**
 * Application/Library name: **RakNet4j**
 * Module name: **raknet4j**
 * Minimum SDK: **API 18**
* Create the **RakNetTest/raknet4j/src/main/jni directory**

We will copy the RakNet source and the raknet4j wrapper C++ sources into the jni directory.

# Add raknet4j module to dependencies
1. Right click on **app** module and choose **Open Module Settings > Dependencies**
2. Click **Add > Module dependency** and choose **:raknet4j**

Android Studio will add to RakNetTest/app/build.gradle

```
dependencies {
    // ...
    compile project(':raknet4j')
}
```

# Copy RakNet source
1. Goto **RakNet/Source** and
2. Copy all \*.cpp;\*.h files into **RakNetTest/raknet4j/src/main/jni** (leave CMakeList.txt and \*.vcproj)

# Copy raknet4j source
1. Goto **raknet4j/native/src/main/cpp** and copy all \*.cpp;\*.h files into **RakNetTest/raknet4j/src/main/jni**
2. Goto **raknet4j/native/android/target/custom-javah** and copy all \*.h into **RakNetTest/raknet4j/src/main/jni**
3. Goto **raknet4j/java/src/main/java** and copy the **com** folder into **RakNetTest/raknet4j/src/main/java**

# Modify include directives
1. Goto **RakNetTest/raknet4j/src/main/jni**
2. Search for all **com_spireofbabel_raknet4j_\*.cpp** and also for **type_builders.h** and **enum_conversions.h** and
3. Replace angel bracket includes by quotes, e. g. replace `#include <RakNetTypes.h>` by `#include "RakNetTypes.h"`
4. Goto **RakNetTest/raknet4j/src/main/jni/FileList.cpp** and comment out `//#include <asm/io.h>`

# Modify native library name
Search for all **RakNetTest/raknet4j/src/main/java/\*/\*.java** and replace
```
    static {
        LibraryUtility.loadNativeLibrary("RakNetNatives");
    }
```
by
```
    static {
        LibraryUtility.loadNativeLibrary("raknet4j");
    }
```

# Replace build.gradle of raknet4j module
Goto **RakNetTest/raknet4j/build.gradle** and replace it by
```
apply plugin: 'com.android.model.library'

model {
    android {
        compileSdkVersion = 23
        buildToolsVersion = '23.0.2'

        dependencies {
            compile group: 'org.scijava', name: 'native-lib-loader', version: '2.0.1'
        }

        defaultConfig {
            minSdkVersion.apiLevel = 7
            targetSdkVersion.apiLevel = 23
        }

        ndk {
            moduleName = 'raknet4j'
            toolchain = 'clang'
            CFlags.addAll(['-Wall'])
            stl = "gnustl_static"
        }
    }
}

dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    testCompile 'junit:junit:4.12'
    compile 'com.android.support:appcompat-v7:23.4.0'
}
```

# Replace AndroidManifest.xml of module raknet4j
Goto **RakNetTest/raknet4j/src/main/AndroidManifest.xml** and replace it by
```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
          package="com.spireofbabel.raknet4j"
          android:versionCode="1"
          android:versionName="1.0">
    <uses-permission android:name="android.permission.INTERNET" />
</manifest>
```
Please notice the `INTERNET` permission that is necessary to run RakNet on Android.

# Add Android.mk to raknet4j module
Add **RakNetTest/raknet4j/src/main/jni/Android.mk**
```
LOCAL_PATH := $(call my-dir)

include $(CLEAR_VARS)

LOCAL_MODULE    := raknet4j
LOCAL_SRC_FILES := $(wildcard *.cpp)

APP_PLATFORM := android-18 // Android 4.3.1 "Jelly Bean"

include $(BUILD_STATIC_LIBRARY)
#include $(BUILD_SHARED_LIBRARY)
```

# Edit Project build.gradle
1. Goto **RakNetTest/build.gradle** and
2. Change the dependencies to `classpath 'com.android.tools.build:gradle-experimental:0.7.0'`

# Replace build.gradle of app module
Goto **RakNetTest/app/build.gradle** and replace it by
```
apply plugin: 'com.android.model.application'

model {
    android {
        compileSdkVersion 23
        buildToolsVersion "23.0.2"

        defaultConfig {
            applicationId "example.com.raknettest"
            minSdkVersion.apiLevel=18
            targetSdkVersion.apiLevel 23
            versionCode 1
            versionName "1.0"
        }
        buildTypes {
            release {
                minifyEnabled false
                proguardFiles.add(file('proguard-rules.txt'))
            }
        }
    }
}

dependencies {
    compile fileTree(include: ['*.jar'], dir: 'libs')
    testCompile 'junit:junit:4.12'
    compile 'com.android.support:appcompat-v7:23.4.0'
    compile project(':raknet4j')
}
```

# Replace MainActivity.java
Goto **RakNetTest/app/src/main/java/com/example/raknettest/MainActivity.java** and replace it by
```
package com.example.raknettest;

import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.util.Log;

import com.spireofbabel.raknet4j.RakNetEnums.PacketPriority;
import com.spireofbabel.raknet4j.RakPeerInterface;
import com.spireofbabel.raknet4j.SocketDescriptor;

public class MainActivity extends AppCompatActivity {
    private static final String TAG = MainActivity.class.getSimpleName();

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        RakPeerInterface instance = RakPeerInterface.GetInstance();

        SocketDescriptor[] descriptors = new SocketDescriptor[1];
        descriptors[0] = new SocketDescriptor((short)8196, "");
        instance.Startup(1, descriptors, -99999);
        Log.d(TAG, "RakPeerInterface active: " + instance.IsActive());
        instance.Shutdown(0, 0, PacketPriority.LOW_PRIORITY);
        Log.d(TAG, "RakPeerInterface active: " + instance.IsActive());
        RakPeerInterface.DestroyInstance(instance);
        Log.d(TAG, "RakPeerInterface destroyed");
    }
}
```

# Run the application
You should see in the logcat something like
```
example.com.raknettest D/MainActivity: RakPeerInterface active: true
example.com.raknettest D/MainActivity: RakPeerInterface active: false
example.com.raknettest D/MainActivity: RakPeerInterface destroyed
```