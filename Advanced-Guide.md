###Brief###
This page presumes you have already read through the [README.md](../blob/master/README.md) file. The content below provides advanced instructions on how to optionally configure the Tealium Plugin.

![](images/warning_30.png) We have provided the ***tealiummobile-demo-dev*** account-profile-target for you to test against, as the library will self shut down in the event an invalid account-profile-target is used in its initialization. You will need to replace this with your own account-profile-target info before building your production app.

###Table of Contents###
- [View Track Call](#view-track-call)
- [Event Track Call](#event-track-call)
- [Non-UI Autotracking](#non-ui-autotracking)
- [Deploying to an iOS project](#deploying-to-an-ios-project)
- [Deploying to an Android project](#deploying-to-an-android-project)

###View Track Call###

To track a user reaching a new scene or any kind of screen, use the [Tealium.TrackView(string viewName)](Tealium-API#void-trackviewstring-name) or [Tealium.TrackView(string viewName, Dictionary&lt;string, string&gt; additionalData)](Tealium-API#void-trackviewstring-name-dictionarystring-string-data) methods.

Additional data can be submitted with the view event (such as user progress data) using the latter method by constructing a new Dictionary&lt;string, string&gt; object and populating it.  

###Event Track Call###

To track an event occurring in the application (such as a goal being reached), use the [Tealium.TrackEvent(string eventName)](Tealium-API#void-trackeventstring-name) or [Tealium.TrackEvent(string eventName, Dictionary&lt;string, string&gt; additionalData)](Tealium-API#void-trackeventstring-name-dictionarystring-string-data) methods.

Additional data can be submitted with the event using the latter method by constructing a new Dictionary&lt;string, string&gt; object and populating it.  


###Non-UI AutoTracking###
Non-user-interface auto tracking is available in the plugin. This feature includes the ability to automatically track:

- **Application info** (app name, version, etc.)
- **Device info** (device name, screen resolution, etc.)
- **Carrier data** (carrier name, MNC, etc.)
- **Timestamp** (as unix, ISO8601, etc.)

Also includes automatic triggering of app launch, wake (from background), and sleep events.

###Deploying to an iOS Project###

The iOS portion of the plugin requires an additional linker flag to be set in the exported Xcode project.  To do this you have two options.

#####1. Using Unity 5.x or higher#####

Using Unity 5.x or higher, include the postprocesor helper class provided ( ```Editor/TealiumBuildProcessor.cs``` ) in your project's ```Assets/Editor``` directory.  If the directory doesn't exist yet, just copy the ```Editor``` directory to your project's ```Assets``` directory.
This script will run automatically after an iOS build and edit the exported project file setting the linker flag for you.

#####2. Using Unity 4.5.x - 4.6.x#####

Manually add the ```-ObjC``` linker flag to your exported Xcode project's ```Build Settings``` under the subsection ```Other Linker Flags```. 

The app is now set to run with the Tealium plugin!

###Deploying to an Android Project###

By default the app should run out of the box when deployed to Android. It should be noted that the Unity-generated AndroidManifest.xml file was copied into the ```Plugins/Android``` directory. The AndroidManifest was modified to add the ```android.permission.ACCESS_NETWORK_STATE``` permission, and a few meta-keys to configure the Tealium library.

If the final application will support devices < API 14, all activities will need to natively call ```Tealium.onResume(this)``` and ```Tealium.onPause(this)``` in their activity's onResume and onPause methods respectively. 

Unity requires ```.class``` files to be bundled in their Android plugins, so the ```tealium.unity-1.1.jar``` is provided; whose source is located in the same repo under ```Source/Android/```. This Eclipse project has a simple Dictionary class to ease communication between the platforms and a custom Application subclass to initialize the Tealium library, which is referenced by the copied AndroidManifest. 