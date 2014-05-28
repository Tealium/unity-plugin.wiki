# public class Tealium.Config

An object used to configure the Tealium singleton. The methods in this class return a reference to itself to enable method chaining.

* Fields
 * [IsDebugLogSilent](#bool-isdebuglogsilent)
 * [IsErrorLogSilent](#bool-iserrorlogsilent)
 * [IsHTTPSDisabled](#bool-ishttpsdisabled)
 * [IsLifeCycleTrackingDisabled](#bool-islifecycletrackingdisabled)
* Methods
 * [Config DisableHTTPS(bool)](#config-disablehttpsbool-disable)
 * [Config DisableLifeCycleTracking(bool)](#config-disablelifecycletrackingbool-disable)
 * [Config SilenceErrors(bool)](#config-silenceerrorsbool-silence)
 * [Config SilenceLogs(bool)](#config-silencelogsbool-silence)

## Fields

### bool IsDebugLogSilent

Determines whether informational logs will be suppressed.

**default value:** *true*

*Android*

> *true* will cause the plugin to not generate any VERBOSE, DEBUG, or INFO LogCat messages. 

---

### bool IsErrorLogSilent

Determines whether warnings/errors will be suppressed.

**default value:** *false*

*Android*

> *true* will cause the plugin to not generate any WARN, ERROR, or WTF LogCat messages. 

---

### bool IsHTTPSDisabled

Determines whether tracking configuration will be fetched using HTTPS or standard HTTP. Setting this to true will make network debugging simpler. 

**default value:** *false*

### bool IsLifeCycleTrackingDisabled

Determines whether the app should automatically track app life-cycle events. 

**default value:** *false*

## Methods

### Config DisableHTTPS(bool disable) 

This method returns a reference to it's object to enable method chaining. This method offers a setter for the *IsHTTPSDisabled* property.

**Arguments**

* bool *disable*
 * true: the plugin will load configuration information with HTTP.
 * false: the plugin will load configuration information with HTTPS.
 
**C# Usage**

```c#
Tealium.Initialize("tealiummobile", "demo", "dev", 
	new Tealium.Config()
		.DisableHTTPS(true));
```

**JavaScript Usage**

```javascript
Tealium.Initialize("tealiummobile", "demo", "dev", 
	new Tealium.Config()
		.DisableHTTPS(true));
```
		
---

### Config DisableLifeCycleTracking(bool disable)

This method returns a reference to it's object to enable method chaining. This method offers a setter for the *IsLifeCycleTrackingDisabled* field.

**Arguments**

* bool *disable*
 * true: the plugin will not automatically track application life-cycle events.
 * false: the plugin will automatically track application life-cycle events.

**C# Usage**

```c#
Tealium.Initialize("tealiummobile", "demo", "dev", 
	new Tealium.Config()
		.DisableLifeCycleTracking(true));
```

**JavaScript Usage**

```javascript
Tealium.Initialize("tealiummobile", "demo", "dev", 
	new Tealium.Config()
		.DisableLifeCycleTracking(true));
```

---
	
### Config SilenceErrors(bool silence)

This method returns a reference to it's object to enable method chaining. This method offers a setter for the *IsErrorLogSilent* field.

**Arguments**

* bool *disable*
 * true: the plugin will not print any warnings/errors in the application console.
 * false: the plugin will print warnings or errors in the application console.

**C# Usage**

```c#
Tealium.Initialize("tealiummobile", "demo", "dev", 
	new Tealium.Config()
		.SilenceErrors(true));
```

**JavaScript Usage**

```javascript
Tealium.Initialize("tealiummobile", "demo", "dev", 
	new Tealium.Config()
		.SilenceErrors(true));
```

---
		
### Config SilenceLogs(bool silence)

This method returns a reference to it's object to enable method chaining. This method offers a setter for the *IsDebugLogSilent* field.

**Arguments**

* bool *disable*
 * true: the plugin will not print any informational/debug logs in the application console.
 * false: the plugin will print informational or debug logs in the application console.

**C# Usage**

```c#
Tealium.Initialize("tealiummobile", "demo", "dev", 
	new Tealium.Config()
		.SilenceLogs(true));
```

**JavaScript Usage**

```javascript
Tealium.Initialize("tealiummobile", "demo", "dev", 
	new Tealium.Config()
		.SilenceLogs(true));
```

---
	