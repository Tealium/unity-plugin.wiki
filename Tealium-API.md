# public class Tealium

The principle event tracking class.

* Static Methods
 * [void TrackEvent(string)](#void-trackeventstring-name)
 * [void TrackEvent(string, Dictionary&lt;string, string&gt;)](#void-trackeventstring-name-dictionarystring-string-data)
 * [void TrackView(string)](#void-trackviewstring-name)
 * [void TrackView(string, Dictionary&lt;string, string&gt;)](#void-trackviewstring-name-dictionarystring-string-data)

## Static Methods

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
