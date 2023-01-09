You can use CSS selector(s) to specify the Vimeo IFrame elements that you want to enable video playback tracking on.

In this example, a `data-track-playback` attribute has been added to the first `<iframe>` element:

```html
<!-- this IFrame has the "data-track-playback" attribute -->
<iframe width="640" height="360" src="https://player.vimeo.com/video/184927785?h=61344bc509" data-track-playback="yes" frameborder="0" allow="autoplay; fullscreen; picture-in-picture" allowfullscreen></iframe>

<!-- this IFrame does NOT have the "data-track-playback" attribute -->
<iframe width="640" height="360" src="https://player.vimeo.com/video/188673754?h=bf30de6224" frameborder="0" allow="autoplay; fullscreen; picture-in-picture" allowfullscreen></iframe>
```

Then, in the "Enable video playback tracking" Action Type from this extension:
1. Choose the "specific players" radio button.
2. Enter this in the "Players matching the CSS selector" field: `iframe[data-track-playback="yes"]`

When the web page is loaded, only the first Vimeo IFrame element (the one for https://player.vimeo.com/video/184927785?h=61344bc509) will have its playback tracked.