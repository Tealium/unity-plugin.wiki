###Brief###
This page presumes you have already read through the [README.md](../blob/master/README.md) file. The content below provides advanced instructions on how to optionally configure the Tealium Plugin.

![](images/warning_30.png) We have provided the ***tealiummobile-demo-dev*** account-profile-target for you to test against, as the library will self shut down in the event an invalid account-profile-target is used in its initialization. You will need to replace this with your own account-profile-target info before building your production app.

###Table of Contents###
- [Init Options](#init-options)
- [View Track Call](#view-track-call)
- [Event Track Call](#event-track-call)
- [Non-UI Autotracking](#non-ui-autotracking)
- [Deploying to an iOS project](#deploying-to-an-ios-project)
- [Deploying to an Android project](#deploying-to-an-android-project)


###Init Options###

Initialization of the plugin is done with the [Tealium.Config](Tealium-API.Config) object using the [Tealium.Initialize(string accountName, string profileName, string environmentName, Config configuration))[Tealium-API#void-initializestring-accountname-string-profilename-string-environmentname-config-config] overload. This object has four options in the form of Fields and Methods:

* Suppressing Debug Logs
 * Field: [bool IsDebugLogSilent](tealium-api.config#bool-isdebuglogsilent) 
 * Method: [Config SilenceLogs(bool silence)](tealium-api.config#config-silencelogsbool-silence)
 * Default: true
* Suppressing Error Logs 
 * Field: [bool IsErrorLogSilent](tealium-api.config#bool-iserrorlogsilent) 
 * Method: [Config SilenceErrors(bool silence)](tealium-api.config#config-silenceerrorsbool-silence)
 * Default: false
* Suppressing LifeCycle events 
 * Field: [bool IsLifeCycleTrackingDisabled](tealium-api.config#bool-islifecycletrackingdisabled) 
 * Method: [Config DisableLifeCycleTracking(bool disable)](tealium-api.config#config-disablelifecycletrackingbool-disable)
 * Default: false
* Disabling HTTPS
 * Field: [bool IsHTTPSDisabled](tealium-api.config#bool-ishttpsdisabled) 
 * Method: [Config DisableHTTPS(bool disable)](tealium-api.config#config-disablehttpsbool-disable)
 * Default: false

Each method returns a reference to it's object instance, so calls can be conveniently chained, for example:

```c#
Tealium.Initialize("tealiummobile", "demo", "dev", 
    new Tealium.Config()
        .SilenceLogs(false)   // Debugging logs like out-bound
                              //  calls will show up in the console. 
        .DisableHTTPS(true)); // Configuration will be fetched using 
                              //  an HTTP connection.
``` 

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

The iOS portion of the plugin requires additional frameworks to run. In order to deploy to iOS with Tealium, we'll need to create an iOS project and explicitly add the frameworks then. 

> File &gt; Build Settings... 

> Build &gt; (type in project name) &gt; Save

Add the *CoreTelephony.framework* and the *TealiumLibrary.framework*

> Click on the project file in the left pane

> Build Phases &gt; Link Binary With Libraries &gt; +

> CoreTelephony.framework can be found in this default menu

> The TealiumLibrary.framework is available [here (Compact version)](TealiumLibrary-iOS.zip) or from [it's repo](https://github.com/tealium/ios-library), be sure to use the *TealiumCompact* version. 

The app is now set to run with the Tealium plugin!

###Deploying to an Android Project###

Be default the app should run out of the box when deployed to Android. It should be noted that the Unity-generated AndroidManifest.xml file was copied into the ```Plugins/Android``` directory and the ```android.permission.ACCESS_NETWORK_STATE``` permission was added to it.  