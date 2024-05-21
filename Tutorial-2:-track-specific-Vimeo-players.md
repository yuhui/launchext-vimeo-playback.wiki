You can use CSS selector(s) to select the Vimeo videos that you want to enable video playback tracking for. This provides you with the flexibility of choosing specific videos that you want to track, instead of choosing all videos by default.

# Example

In this example, a `data-track-playback` attribute has been added to the first Vimeo video, because we want to track the playback behaviour of that first video only.

```html
<!-- this IFrame has the "data-track-playback" attribute -->
<iframe width="640" height="360" src="https://player.vimeo.com/video/184927785?h=61344bc509" data-track-playback="yes" frameborder="0" allow="autoplay; fullscreen; picture-in-picture" allowfullscreen></iframe>

<!-- this IFrame does NOT have the "data-track-playback" attribute -->
<iframe width="640" height="360" src="https://player.vimeo.com/video/188673754?h=bf30de6224" frameborder="0" allow="autoplay; fullscreen; picture-in-picture" allowfullscreen></iframe>
```

# Setup

Follow the steps described in [Tutorial 1: basic implementation](./Tutorial-1:-basic-implementation) to setup the Rules and Data Elements.

However, you will need to change the "Enable video tracking" Rule to track specific players that match the provided CSS selector.

## Rules

### Enable video tracking

In this Rule, use this Action:

![[Rule: Enable video tracking | Action: Vimeo Playback > Enable video playback tracking]](./Tutorial-2/rule-enable-video-tracking-action-vimeo-playback-enable-video-playback-tracking.png?raw=true)
- Extension: Vimeo Playback
- Action Type: Enable video playback tracking
- Action Configuration settings:
    - Use this extension with: specific players
    - Players matching the CSS selector: `iframe[data-track-playback="yes"]`
    - Load Vimeo IFrame API script if it hasn't been loaded yet: selected

In our example, this CSS selector will select the first Vimeo video.

> **Important!**
>
> Ensure that the "Enable video tracking" Rule has _one_ Action only, which is the one shown above. Do not include the Action from Tutorial 1. If you include that Action too, then you will end up tracking _all_ Vimeo videos, instead of the specific ones.

Continue with the rest of Tutorial 1 to finish setting up the video playback tracking.

# How it works

When the user opens a web page that embeds your Vimeo videos, then the "Enable Vimeo video tracking" Rule runs and goes through all of the videos in that page. It finds those videos that match the CSS selector (in the video's `<iframe>` HTML code) and enables tracking _for only those videos_. Any other Vimeo video that does not match the CSS selector will not be enabled.

So, in our example, only the first Vimeo video (the one for https://player.vimeo.com/video/184927785?h=61344bc509) will have its playback tracked. Playback for the second Vimeo video (https://player.vimeo.com/video/188673754?h=bf30de6224) will _not_ be tracked at all.