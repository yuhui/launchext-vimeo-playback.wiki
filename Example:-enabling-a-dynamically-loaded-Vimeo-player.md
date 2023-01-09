Here's an example of how you can enable playback tracking for a Vimeo video that is dynamically loaded, e.g. show a Vimeo video in an overlay when the user clicks a button.

In your web page's code that loads the Vimeo video dynamically, add a Custom Event at the end:

```javascript
var vimeoVideo = document.createElement('iframe');
vimeoVideo.src = "https://player.vimeo.com/video/..."; // the Vimeo embed URL

/** START important code to add */
vimeoVideo.addEventListener('load', function() {
  // dispatch a Custom Event for AEP Tags to detect
  var videoLoadedEvent = new CustomEvent('Vimeo video loaded');
  this.dispatchEvent(videoLoadedEvent);
});
/** END important code to add */

// insert the Vimeo video inside a particular <DIV> element
var placeholder = document.getElementById('vimeo_video_placeholder');
placeholder.appendChild(vimeoVideo);
```

Then in AEP Tags, create a Rule with a "Custom Event" Event Type that listens for the `Vimeo video loaded` event. In that Rule, add the "Enable video playback tracking" Action Type from this extension.

If you're not familiar with Custom Events, not to worry. You can also use a Direct Call Event Type to perform the above function too. For example:

```javascript
/** START important code to add */
vimeoVideo.addEventListener('load', function() {
  // dispatch a Direct Call for AEP Tags to detect
  _satellite.track('Vimeo video loaded');
});
/** END important code to add */
```