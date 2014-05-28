# public class Tealium

The principle event tracking class.

The class utilizes a modified singleton pattern with static methods in order to minimize it's code footprint. The class needs to be initialized once, and then can be used throughout the app. 

* Classes
 * [Config](tealium-api.config)
* Static Methods
 * [void Initialize(string, string, string)](#void-initializestring-accountname-string-profilename-string-environmentname)
 * [void Initialize(string, string, string, Config)](#void-initializestring-accountname-string-profilename-string-environmentname-config-config)
 * [void OnApplicationPause(bool paused)](#void-onapplicationpausebool-paused)
 * [void Start()](#void-start)
 * [void TrackEvent(string)](#void-trackeventstring-name)
 * [void TrackEvent(string, Dictionary&lt;string, string&gt;)](#void-trackeventstring-name-dictionarystring-string-data)
 * [void TrackView(string)](#void-trackviewstring-name)
 * [void TrackView(string, Dictionary&lt;string, string&gt;)](#void-trackviewstring-name-dictionarystring-string-data)
* Static Properties
 * [bool IsInitialized](#bool-isinitialized)

## Static Methods

### void Initialize(string accountName, string profileName, string environmentName)

Initialize the Tealium Plugin with default configuration settings.

**Arguments**

* string *accountName*
 * TealiumIQ Account Name
* string *profileName*
 * TealiumIQ profile for the current app
* string *environmentName*
 * "dev", "qa", or "prod" 
  * Based on what development stage the app is in
  * "prod" environment limits the Tealium Library's configuration fetch to no more than once an hour

**C# Usage**

```c#
Tealium.Initialize("tealiummobile", "demo", "dev");
```

**JavaScript Usage**

```javascript
Tealium.Initialize("tealiummobile", "demo", "dev");
```

---

### void Initialize(string accountName, string profileName, string environmentName, Config config)

Initialize the Tealium Plugin with custom configuration settings.

**Arguments**

* string *accountName*
 * TealiumIQ Account Name
* string *profileName*
 * TealiumIQ profile for the current app
* string *environmentName*
 * "dev", "qa", or "prod" 
  * Based on what development stage the app is in
  * "prod" environment limits the Tealium Library's configuration fetch to no more than once an hour
* [Config](tealium-api.config) *config*
 * Config instance or *null*

**C# Usage**

```c#
Tealium.Initialize("tealiummobile", "demo", "dev", new Tealium.Config());
```

**JavaScript Usage**

```javascript
Tealium.Initialize("tealiummobile", "demo", "dev", new Tealium.Config());
```

---

### void OnApplicationPause(bool paused)

*Required only for Android support.*

Required for android LifeCycle Event Tracking. To be called inside a MonoBehavior's OnApplicationPause() implementation.

**Arguments**

**C# Usage**

```c#
public class MyBehavior : MonoBehaviour {
	void OnApplicationPause(bool pause) {
		Tealium.OnApplicationPause(pause);
	}
}
```

**JavaScript Usage**

```javascript
#pragma strict

function OnApplicationPause(pause: boolean) {
	Tealium.OnApplicationPause(pause);
}
```

---

### void Start()

*Required only for Android support.*

Required for android LifeCycle Event Tracking. To be called inside a MonoBehavior's Start() implementation.

**C# Usage**

```c#
public class MyBehavior : MonoBehaviour {
	void Start() {
		Tealium.Start();
	}
}
```

**JavaScript Usage**

```javascript
#pragma strict
function Start() {
	Tealium.Start();
}
```

---

### void TrackEvent(string name)

Track an event with a name (such as a collision or goal reached). This event is considered to be a "link" event in the plugin.

**Arguments**

* string *name*
 * Name used to identify the event
 * This value is mapped to "link_id"

**C# Usage**

```c#
Tealium.TrackEvent("CSSample:click");
```

---

**JavaScript Usage**

```javascript
Tealium.TrackEvent("JSSample:click");
```

---

### void TrackEvent(string name, Dictionary&lt;string, string&gt; data)

Track an event with a name and additional data. This event is considered to be a "link" event in the plugin.

**Arguments**

* string *name*
 * Name used to identify the event
 * This value is mapped to "link_id"
* Dictionary&lt;string, string&gt; *data*
 * Dictionary&lt;string, string&gt; instance or *null*
 * This Dictionary should contain additional data to track with the event name.

**C# Usage**

```c#
Tealium.TrackEvent("CSSample:click", new Dictionary<string, string>(1) {
	{ "lang", "C#" }
});
```

**JavaScript Usage**

```javascript
var data = new Dictionary.<String, String>(1);
data['lang'] = 'JavaScript';

Tealium.TrackEvent("JSSample:click", data);
```

---

### void TrackView(string name)

Track a scene view with a name. This event is considered to be a "view" event in the plugin.

**Arguments**

* string *name*
 * Name used to identify the scene
 * This value is mapped to "screen_title"

**C# Usage**

```c#
Tealium.TrackView("First Level");
```

**JavaScript Usage**

```javascript
Tealium.TrackView("First Level");
```

---

### void TrackView(string name, Dictionary&lt;string, string&gt; data)

Track a scene view with a name and additional data. This event is considered to be a "view" event in the plugin.

**Arguments**

* string *name*
 * Name used to identify the scene
 * This value is mapped to "screen_title"
* Dictionary&lt;string, string&gt; *data*
 * Dictionary&lt;string, string&gt; instance or *null*
 * This Dictionary should contain additional data to track with the view name.

**C# Usage**

```c#
Tealium.TrackView("First Level", new Dictionary<string, string>() {
	{"lang", "C#"}
});
```

**JavaScript Usage**

```javascript
var data = new Dictionary.<String, String>(1);
data["lang"] = "JavaScript";
	
Tealium.TrackView("First Level", data);
```

---

## Static Properties

### bool IsInitialized

Returns whether or not [Tealium.Initialized(...)](#void-initializestring-accountname-string-profilename-string-environmentname-config-config) has been called.

**C# Usage**

```c#
if(!Tealium.IsInitialized) {
	// ...
}
```

**JavaScript Usage**

```javascript
if(!Tealium.IsInitialized) {
	// ...
}
```

---