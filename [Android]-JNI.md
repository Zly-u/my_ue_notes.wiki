# Documentation and info
[UPL](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-the-unreal-plugin-language-for-mobile-projects-in-unreal-engine)

[JNI](https://www3.ntu.edu.sg/home/ehchua/programming/java/JavaNativeInterface.html)

[Signature of Java functions](https://www.rgagnon.com/javadetails/java-0286.html)

[CDATA](https://stackoverflow.com/questions/2784183/what-does-cdata-in-xml-mean) - [a section of element content that is marked for the parser to interpret as only character data, not markup.](http://en.wikipedia.org/wiki/CDATA)

You can modify internal Java code with help of UPL by injecting the code in the places where `$${TemplateName}$$` exists, for example `gameActivityClassAdditions` in `GameActivity.java.template` file.

If needed you can always wrap Android features into the preprocessor to cut it out from other platform builds:
```cpp
#if PLATFORM_ANDROID
...
#endif
```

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
#include <jni.h>
#include "Android/AndroidJNI.h"
#include "Android/AndroidApplication.h"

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

# Calling custom Java function from C++

First, add a new function into, for example, GameActivity.java (GameActivity.java.template):
```xml
<gameActivityClassAdditions>
    <insert>
        <![CDATA[
        public boolean AndroidThunkJava_SomeTestJavaFunction(int number)
        {
            if(number == 69){
                return true;
            }
            return false;
        }
        ]]>
    </insert>
</gameActivityClassAdditions>
```

Then fetch the said function and wrap it into something to easily execute it:
.h
```cpp
#include <jni.h>
#include "Android/AndroidJNI.h"

class FAndroidCustomHelperFunctions
{
public:
    static void FindClassesAndMethods(JNIEnv* Env);

    static bool AndroidThunkCpp_SomeTestJavaFunction(const int number);

private:
    static jmethodID AndroidThunkJava_SomeTestJavaFunction;
}
```

.cpp
```cpp

#include "Android/AndroidJNI.h"
#include "Android/AndroidApplication.h"

// For Env can potentially use `AndroidJavaEnv::GetJavaEnv();` or `FAndroidApplication::GetJavaEnv();`

void FAndroidCustomHelperFunctions::FindClassesAndMethods(){
    JNIEnv* Env = AndroidJavaEnv::GetJavaEnv();

    AndroidThunkJava_SomeTestJavaFunction = FJavaWrapper::FindMethod(
        Env,
        FJavaWrapper::GameActivityClassID,                  // Class to find method from
        "AndroidThunkJava_SomeTestJavaFunction", "(I)Z",    // Method and its signature
        false /*unused arg*/
    );
}

bool FAndroidCustomHelperFunctions::AndroidThunkCpp_SomeTestJavaFunction(const int number)
{
    JNIEnv* Env = AndroidJavaEnv::GetJavaEnv();

    bool result = FJavaWrapper::CallBooleanMethod(
        Env,
        FJavaWrapper::GameActivityThis, // Class to use
        FAndroidCustomHelperFunctions::AndroidThunkJava_SomeTestJavaFunction, // Method to call
        number // Args... (any amount)
    );

    return result;
}
```

### ProGuard (Might be outdated, but will see)
UE4 used code obfuscation system called ProGuard on it’s java layer, because of that functions name are modified and C++ references fails due to that name change. You need to add exception to your function in ProGuard configuration, you can find engine directory `\Engine\Build\Android\Java\proguard-project.txt`. All other linking function that engine used are already there too which shows you a example