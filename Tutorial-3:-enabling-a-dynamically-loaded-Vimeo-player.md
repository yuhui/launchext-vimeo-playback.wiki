You can enable playback tracking for a Vimeo video that is dynamically loaded, for example, when a user clicks a button to show the video. This provides you with the ability to track the playback of videos that are shown _after_ the web page has been loaded.

# Example

In this example, the web developers already have a script to show the Vimeo video when a user clicks a button.

```javascript
var vimeoButton = document.getElementById('vimeo-button');
vimeoButton.addEventListener('click', function (event) {
  // the user has clicked the button, so show the video
  var vimeoVideo = document.createElement('iframe');
  vimeoVideo.src = "https://player.vimeo.com/video/..."; // the Vimeo embed URL
  var vimeoContainer = document.querySelector('div#vimeo-container');
  vimeoContainer.appendChild(vimeoVideo);
});
```

# Implementation

Append a Direct Call `_satellite.track()` _after_ the code for adding the video, like so:

```javascript
var vimeoButton = document.getElementById('vimeo-button');
vimeoButton.addEventListener('click', function (event) {
  // the user has clicked the button, so show the video
  var vimeoVideo = document.createElement('iframe');
  vimeoVideo.src = "https://player.vimeo.com/video/..."; // the Vimeo embed URL
  var vimeoContainer = document.querySelector('div#vimeo-container');
  vimeoContainer.appendChild(vimeoVideo);

  /**
   * Add a Direct Call _satellite.track().
   * This will enable the Vimeo Playback extension to enable video tracking on the added video.
   */
  _satellite.track('enable Vimeo video tracking'); // take note of the Direct Call identifier being used here
});
```

> **Important!**
>
> The Direct Call `_satellite.track()` must be added _after_ the code that shows the Vimeo video. If `_satellite.track()` is added before this code, then the Vimeo video will _not_ be tracked, because at the moment when the Direct Call is triggered, there is still no video to enable tracking on.

# Setup

Follow the steps described in [Tutorial 1: basic implementation](./Tutorial-1:-basic-implementation) to setup the Rules and Data Elements.

However, you will need to change the "Enable video tracking" Rule to be triggered with the "Direct Call" Event instead of "DOM Ready".

## Rules

### Enable video tracking

![[Rule: Enable video tracking]](./Tutorial-3/rule-enable-video-tracking.png?raw=true)

In this Rule, use this Event:

![[Rule: Enable video tracking | Event: Core > Direct Call]](./Tutorial-3/rule-enable-video-tracking-event-core-direct-call.png?raw=true)
- Extension: Core
- Event Type: Direct Call
- Event Configuration settings:
    - Identifier: `enable Vimeo video tracking`

Take note that the Direct Call's identifier, `enable Vimeo video tracking`, is the same one that has been used in our above implementation's `_satellite.track()` call.

Continue with the rest of Tutorial 1 to finish setting up the video playback tracking.

# How it works

When the user clicks the button to show your Vimeo video, then the "Enable Vimeo video tracking" Rule runs because the `_satellite.track()` in the implementation (with the `enable Vimeo video tracking` identifier) caused this Rule's "Direct Call" Event to be triggered. So the Rule runs and goes through all of the videos in that page and enable tracking for each of them. Since the Vimeo video would be shown by now, so that newly added video gets enabled for tracking.