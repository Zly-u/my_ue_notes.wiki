# Documentation and info
[UPL](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-the-unreal-plugin-language-for-mobile-projects-in-unreal-engine)

[JNI](https://www3.ntu.edu.sg/home/ehchua/programming/java/JavaNativeInterface.html)

[Signature of Java functions](https://www.rgagnon.com/javadetails/java-0286.html)

[CDATA](https://stackoverflow.com/questions/2784183/what-does-cdata-in-xml-mean) - [a section of element content that is marked for the parser to interpret as only character data, not markup.](http://en.wikipedia.org/wiki/CDATA)

You can modify internal Java code with help of UPL by injecting the code in the places where `$${TemplateName}$$` exists, for example `gameActivityClassAdditions` in `GameActivity.java.template` file.

# Calling C++ function from Java

For example:
In `<GameModuleName>_UPL.xml`, for `GameActivity.java.template` you can add:
```xml
<gameActivityClassAdditions>
    <insert>
        <![CDATA[
        private static native void onLocalNotificationsPermissionResult(boolean isGranted);
        ]]>
    </insert>
</gameActivityClassAdditions>
```
And in C++:
```cpp
#if PLATFORM_ANDROID
    #include <jni.h>

    #include "Android/AndroidJNI.h"
    #include "Android/AndroidApplication.h"
#endif

...

#if PLATFORM_ANDROID
extern "C" {
    JNI_METHOD void Java_com_epicgames_unreal_GameActivity_onLocalNotificationsPermissionResult(JNIEnv* jenv, jobject self, jboolean bIsGranted)
    {
        if (bIsGranted == JNI_TRUE)
        {
            UE_LOG(LogTemp, Log, TEXT("Granted."));
        }
        else
        {
            UE_LOG(LogTemp, Log, TEXT("Denied."));
        }
    }
}
#endif
```

The `Java_com_epicgames_unreal_GameActivity_` of the C++ function above reflects the path where `GameActivity.java` is located, it's important.

# Calling Java function from C++

TODO