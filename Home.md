# Mobile Application Development with Android

[![CodePath](https://i.imgur.com/XgxWfyF.png)](http://codepath.com)

## Motivation


## Overview

**Disclaimer:** The current tutorial is adapted content from many sources including the [Google Official Docs](http://developer.android.com/guide/components/index.html), [Vogella Tutorials](http://www.vogella.com/android.html),  [Code path](http://codepath.com) and countless other sources (although I did develop quite a bit myself). I do not claim the content is original. 


## Getting Started



## Structure

* [[Using Context]] (What is context and how is it used?)
* [[Android Directory Structure]] (Files and Folders for Android apps)
* [[Organizing your Source Files]] (Cleaning up source of your apps)
* [[Architecture of Android Apps]] (Understanding how apps should be structured)
* [[Understanding App Resources]] (Understanding Strings and Resources)
* [[Understanding the Activity Lifecycle|Activity Lifecycle]] (How does an activity work?)
* [[Handling Configuration Changes]] (Screen Rotation)
* [[Migrating to the AppCompat Library]] (Using the Support Libraries)
* [[App Permissions|Understanding App Permissions]] (How to request the permissions you need) 
* [[Understanding the Android Application Class]] (Custom application object)

## Views and Layouts

Exploring the gritty details of views, layout, styling and common UI patterns:

* [[Constructing View Layouts]] (How to layout views)
* [[Defining Views and their Attributes]] (Gravity, Margin, Padding, etc)
* [[Working with the TextView]] (Properties, Drawables, Custom Fonts)
* [[Working with the EditText]] (Properties)
* [[Working with Input Views]] (Spinner, RatingBar, etc)
* [[Working with the ScrollView]]

### AdapterViews

* [[Using an ArrayAdapter with ListView]] (with custom list items)
* [[Paging Library Guide]] (Infinite pagination)
* [[Using the RecyclerView]] (Android 5.0)
* [[Heterogenous Layouts inside RecyclerView]] (Android 5.0)
* [[Using the CardView]] (Android 5.0)
* [[Using a BaseAdapter with ListView]] (alternate to ArrayAdapter)

## Interaction

Exploring how to allow user interaction and navigation within an app:

* [[View Event Listeners|Basic Event Listeners]] (Clicks, Key Presses, Updates)
* [[Creating Custom Listeners]] (Defining, setting and triggering events)
* [[Displaying Toasts]] (Quick notices and includes custom views)
* [[Displaying the Snackbar]] (Quick notices with actions)
* [[Exploring the ActionBar|Defining the ActionBar]] (Includes adding ActionItems)
* [[Extended ActionBar Guide]] (Split-bar, Custom ActionBar, etc)
* [[Gestures and Touch Events]] (Swipe, Shake, or Dragging Events)
* [[Menus and Popups]] (Context Menu, PopupMenu, PopupWindow)
* [[Repeating Periodic Tasks]] (Handler, ScheduledThreadPoolExecutor)
* [[Using the App Toolbar]] (ActionBar Replacement)
* [[Floating Action Buttons]] (Android 5.0, Promoted Action)

## Navigation

* [[Navigating Activities with Intents|Using Intents to Create Flows]] (Communicating between Activities)
* [[Common Navigation Paradigms]] (Tabs, Swipe-able Views, Pull-out Drawer)
* [[Common Implicit Intents]] (Making a Call, Sending a Text, Opening a URL)
* [[Navigation and Task Stacks]] (Controlling the behavior of the task stack)
* [[Sharing Content with Intents]] (and ShareActionProvider)
* [[Using Parcelable]] (Pass data fast between activities)

## Networking and Models

* [[Converting JSON to Models]] (JSON to Objects Deserialization)
* [[Leveraging the Gson Library]] (JSON deserialization library)
* [[Creating and Executing Async Tasks]] (Long-running Background Tasks)
* [[Building Data-driven Apps with Parse]]
* [[Sending and Receiving Data with Sockets]] 


## Persistence

Exploring the strategies for data persistence:

* [[Persisting Data to the Device]] (Preferences, Files, SQLite, ORMs)
* [[Populating a ListView with a CursorAdapter]]
* [[Creating Content Providers]] 
* [[Clean Persistence with Sugar ORM]] (Installation, Queries, Migrations)
* [[DBFlow ORM Guide|DBFlow-Guide]] (Installation, Queries)
* [[Powerful Persistence with JDXA ORM]]

## Images

* [[Working with the ImageView]] (Drawables, Size and Scale, Density, Raw Bitmaps)

## Fragments


* [[Creating and Using Fragments]]
* [[Displaying a DialogFragment|Using DialogFragment]]

## Sensors and Device SDKs

* [[Accessing the Camera and Stored Media]] (Camera, Photo Roll)
* [[Retrieving Location with LocationServices API]] (Location)
* [[Listening to Sensors using SensorManager]] (Light, Accelerometer)
* [[Audio Playback and Recording]] (MediaPlayer)
* [[Video Playback and Recording]] (VideoView)
* [[Google Maps Setup Guide|Google Maps Fragment Guide]] (and [[Setup Genymotion|Google-Maps-Fragment-Guide#installing-genymotion]])
* [[Google Maps API v2 Usage]] (Markers, InfoWindow)
* [[Connectivity using the Bluetooth API]] (**Needs Attention**)
* [[Streaming Youtube Videos with YouTubePlayerView]]
* [[Playing Media with ExoPlayer or TubiPlayer]]

## Services

* [[Starting Background Services]] (with JobScheduler, JobIntentService and Receivers)
* [[Notifications]] (Persistent Notices on the Dashboard)
* [[Push Messaging]] (Parse Push and Broadcast Receiver Overview)
* [[Google Cloud Messaging]] (Detailed GCM Implementation)
* [[Real-time Messaging]] (**Needs Attention**)
* [[Managing Threads and Custom Services]] (Looper, Handler, ThreadPoolExecutor)

## Testing

* [[Android Testing Options]]
* [[Lambda Expressions]] (Retrolambda and Java 8)
