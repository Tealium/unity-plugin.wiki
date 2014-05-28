###Brief###
This page contains possible build-time and run-time errors, with recommended solutions.

###Possible Errors###
* Unity Exception
* Android
 * [Dalvik LOGCAT Messages](#dalvik-logcat-messages)
 * [Tealium is Uninitialized](#tealium-is-uninitialized)
 * [No Console Dispatches](#no-console-dispatches) (in LogCat)

## Unity Exception

**PROBLEM:**

```
UnityException: Launching iOS project via Xcode4 failed. Check editor log for details.
```

**SOLUTION:**

The CoreTelephony.framework and TealiumLibrary.framework were never added to the end project. Build the project to an iOS project, then add those frameworks in using Xcode (See the [Advanced Guide](Advanced-Guide#deploying-to-an-ios-project) for a more detailed instructions. 

## Dalvik LOGCAT Messages

**PROBLEM:**
```java
E/dalvikvm(****): Could not find class 'android.app.Application$ActivityLifecycleCallbacks', referenced from method com.tealium.library.Tealium.shutdown.
W/dalvikvm(****): VFY: unable to resolve check-cast 10 (Landroid/app/Application$ActivityLifecycleCallbacks;) in Lcom/tealium/library/Tealium;
W/dalvikvm(****): Link of class 'Lcom/tealium/library/c$1;' failed
E/dalvikvm(****): Could not find class 'com.tealium.library.c$1', referenced from method com.tealium.library.c.
```
**SOLUTION:**
Disregard. There is versioning code preventing run time use of API 14+ interfaces in <14 environments.

---

## Tealium is Uninitialized ##

**PROBLEM:**
I'm getting 

> "&lt;method&gt; called when Tealium is uninitialized." 

errors in LogCat even though I've initialized Tealium, why am I getting these messages?

**SOLUTION:**

* Ensure ACCESS_NETWORK_STATE and INTERNET permissions are declared in the AndroidManifest.xml.

## No Console Dispatches

**PROBLEM:**
Dispatches are not visible in the console log.

**SOLUTION**
Ensure [Tealium.Config.SilenceLogs(bool)](tealium-API.Config#config-silencelogsbool-silence) was called with the false argument. 