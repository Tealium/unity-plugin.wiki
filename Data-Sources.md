**********************
###Brief###
The Data Sources here are all the currently available data keys automatically made available by the Tealium Plugin. Custom Data added by some of the API methods can expand on these options.

![](images/warning_30.png) *Custom data can overwrite these data source values if the custom key is a direct match.  Check the included table to avoid any unwanted overwrites.*

Data Source Key | Available In | Description
------ | --------- | --------
accessibility_label| (iOS2.0+)| (formerly accessibiltyLabel) [any string]
airplay_active| (iOS2.0+)| (VIDEO ONLY) If device was using airplay during playback [yes/no]
app_id| (iOS2.2+, And1.1+, BB1.0+)| Composite of app_name + app_version [ie Digital Velocity 1.0]
app_name| (iOS1.0+, And1.1+, BB1.0+)| Application name [any string]
app_version| (iOS1.0+, And1.1+, BB1.0+)| Application version [any string]
autotracked| (iOS2.2+, And2.0+)| Was this dispatch call generated automatically [true/false]
call_type| (iOS2.2+, And2.0+)| Call type [view/link]
call_eventtype| (iOS2.1+)| (EVENT CALLS ONLY) Call subtype [events:action, lifecycle, video, etc.]
call_viewtype| (iOS2.1+)| (VIEW CALLS ONLY) Call subtype [view, webview]
carrier| (iOS2.0+, And1.1+)| Carrier device is currently on [ATT, Verizon, etc.]
carrier_iso| (iOS2.2+, And1.1+)| Carrier iso country code - ISO 3166-1
carrier_mcc| (iOS2.2+, And1.1+)| Mobile country code -  ITU-T Recommendation E.212
carrier_mnc| (iOS2.2+, And1.1+)| Mobile network code
connection_type| (iOS1.0+, And1.1+)| [wifi, cellular, etc.]
device| (iOS1.0+, And1.1+)| [iphone, ipad, etc.]
device_resolution| (iOS2.2+, And1.1+)| Width by height resolution of device [320x480, 720x960, etc.]
exception_name| (iOS2.2+, And2.0+)|  (CRASH ONLY) Custom name, if any, of exception
exception_reason| (iOS2.2+, And2.0+)|  (CRASH ONLY) Description of exception
exception_totalcrashcount| (iOS2.2+, And2.0+)|  (CRASH ONLY) Total number of crashes counted since launch of app
exception_trace| (iOS2.2+, And2.0+)|  (CRASH ONLY) Stringified stack track leading to crash
exception_type| (iOS2.2+, And2.0+)|  (CRASH ONLY) [caught/uncaught]
ivar_| (iOS3.0+, And2.0+)| (IVAR ONLY) Any data source key with the ivar_ prefix designated an ivar or property that was autodetected from tracked object
library_version| (iOS2.0+, And1.2+)| The version of the Tealium library your app has installed
lifecycle_dayofweek_local| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) Local day of week that call was made (1:Sunday, 2:Monday, etc.)| [1,2,3, etc]
lifecycle_dayssincelastwake| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) In integer increments
lifecycle_dayssincelaunch| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) In integer increments, from first launch
lifecycle_dayssinceupdate| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) In integer increments, from most recent update
lifecycle_firstlaunchdate| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) GMT timestamp of very first detected launch/wake (ie 2013-07-11T17:55:04Z) [ISO8601 at Zulu]
lifecycle_firstlaunchdate_MMDDYYYY| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) GMT Timestamp formatted as MM/DD/YYYY (ie 01/18/2012)
lifecycle_hourofday_local| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) Local hour of day that call was made (24 hour format)
lifecycle_isfirstlaunch| (iOS2.2+, And1.2+)|  (LIFECYCLE ONLY) Only present if call is very first launch/wake call [true]
lifecycle_isfirstlaunchupdate| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) Only present if call is first launch/wake after a detected updated [true]
lifecycle_isfirstwakemonth| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) Only present if call is first launch/wake of the month [true]
lifecycle_isfirstwaketoday| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) Only present if call is first launch/wake of the day [true]
lifecycle_lastsimilarcalldate| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) NSDate timestamp of last call with same lifecycle_type
lifecycle_launchcount| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) Total number of launches this version of your app (resets if updated)
lifecycle_launchcount_update| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) Total number of launches this version if updated (not sent if app has not been updated)|
lifecycle_secondsawake| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) Whole seconds app was awake since last wake/launch. Sent only with lifecycle_type:sleep or lifecycle_type:terminate calls
lifecycle_priorsecondsawake| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) Whole seconds app was awake since last launch only. Aggregates total from all wakes prior. Sent only with lifecycle_type: launch calls.
lifecycle_sleepcount| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) Total number of times your app has gone to sleep (resets if updated)
lifecycle_terminatecount| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) Total number of times your app has shut down (resets if updated)
lifecycle_totallaunchcount| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) Total number of launches
lifecycle_totalsecondsawake| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) Total number of seconds your app has been in an woken/active state
lifecycle_totalsleepcount| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) Total number of times your app has gone into the background
lifecycle_totalterminatecount| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) Total number of times your app has shut down
lifecycle_totalwakecount| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) Total number of launches + wakes (only reset if app deleted)
lifecycle_type| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) Type of lifecycle call [initial/launch/wake/sleep/terminate]
lifecycle_updatelaunchdate| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) GMT timestamp of first wake/launch after a version update has been detected
lifecycle_wakecount| (iOS2.2+, And1.2+)| (LIFECYCLE ONLY) Total number of launches + wakes in this version of your app (resets if updated)
link_id| (iOS1.0+, And1.0+, Win1.0+, BB1.0+)| (EVENT CALLS ONLY) General event or link title - this could be a button title or an object's Tealium ID [any string]
media_type| (iOS2.0+)| (VIDEO ONLY) [video/audio/video+audio]
memory_warning| (iOS2.0+)| If app received a memory warning alert from the device OS
object_class| (iOS2.0+, And2.0+)| The OS class type of an element [UIButton,UIViewController, etc]
orientation| (iOS2.0+, And2.0+)| Orientation of device at time of call [Portrait, Landscape Left, Landscape Right, Portriat UpsideDown, Face Up, Face Down, Unknown]
os_version| (iOS1.0+, And1.1+, BB1.0+)| Operating System version on device [7.0]
pkg_author| (BB1.0+)| Author of package
pkg_name| (BB1.0+)| Name of Package [any string]
pkg_version| (BB1.0+)| Package version
platform| (iOS1.0+, And1.0+, BB1.0+)| [iOS, Android, BB10, etc.]
platform.version| (iOS3.0+)| Composite of platform + os_version (ie iOS 6.0)
playable_duration| (iOS2.0+)| (VIDEO ONLY) Total length of video in seconds
playback_percent| (iOS2.0+)| (VIDEO ONLY) Percentage of video played at time of call
playback_rate| (iOS2.0+)| (VIDEO ONLY) Rate of video playback
playback_time| (iOS2.0+)| (VIDEO ONLY) Playhead time at time of call
presentation_height| (iOS2.0+)| (VIDEO ONLY) Height of video at play time
presentation_width| (iOS2.0+)| (VIDEO ONLY) Width of video at play time
screen_title| (iOS1.0+, And1.0+, Win1.0+, BB1.0+)| (VIEW CALLS ONLY) General view title [any string]
selected_row| (iOS2.2+)| (TABLEVIEW ONLY) Selected row from tableview selection event
selected_section| (iOS2.2+)| (TABLEVIEW ONLY) Selected section from tableview selection event (ie 2)
selected_title| (iOS2.0+, And1.0+)| (OBJECT DEPENDENT) Title of a sub-element (ie UISegment or UITableViewCell title)
selected_value| (iOS2.0+, And2.0+)| Numeric value of a sub-element (ie value of UISlider)
source_type| (iOS2.0+)| (VIDEO ONLY) [file, live, unknown]
status| (iOS2.0+)| (OBJECT DEPENDENT) General status of a view or element [tapped, paused, etc]
tealium_id| (iOS2.0+, And2.0+)| Element (ie button) unique Tealium Reference Id
timed_metadata| (iOS2.0+)| (VIDEO ONLY) Additional metadata
timestamp| (iOS2.0+, And1.1+)| Timestamp to seconds of event occurrence (ie 2013-07-11T19:57:47Z) [ISO8601 at Zulu]
timestamp_local| (iOS2.2+, And2.0+)| Local Timestamp to seconds of event occurrence (ie 2013-07-11T19:57:47) [ISO8601 without offset]
timestamp_offset| (iOS2.2+, And2.0+)| Local timezone offset of device's location in hours (ie -3)
timestamp_unix| (iOS2.2+, And1.1+)| GMT/UTC Unix timestamp (ie 1373498679)
url_filename| (iOS2.0+)| (VIDEO ONLY) Filename of video
uuid| (iOS2.0+, And1.2+)| Universally Unique Identifier of app on a unique device [any string]
view_height| (iOS2.2+)| (VIEW CALLS ONLY) Page height in pixels
view_size| (iOS2.2+)|  (VIEW CALLS ONLY) Page dimensions [320x480, etc]
view_type| (iOS2.2+)|  (VIEW CALLS ONLY) Type of view sending the dispatch [view/webview]
view_width| (iOS2.2+)|  (VIEW CALLS ONLY) Page width in pixels
webview_servicetype| (iOS2.3+)|  (WEBVIEW CALLS ONLY) Service type request when page was loaded [default, voip, video, background, voice]
webview_url| (iOS2.3+)|  (WEBVIEW CALLS ONLY) The url of the webpage (ie http://www.tagmanagementuniversity.com)