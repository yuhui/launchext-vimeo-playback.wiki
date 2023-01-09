<table>
  <tr>
    <th>Event Type</th>
    <th>Description</th>
    <th>Available configuration options</th>
  </tr>
  <tr>
    <td>Player Error</td>
    <td>An error has occurred in the Vimeo player.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Player Ready</td>
    <td>The Vimeo player is loaded and ready to receive events from the Vimeo Player SDK.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Player Removed</td>
    <td>The Vimeo player is unloaded from the browser window, e.g. when the browser navigates to another page, when the browser tab/window is closed, etc.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Playback Rate Changed</td>
    <td>The video playback rate has changed.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Buffer Ended</td>
    <td>The Vimeo player's buffering has ended.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Buffer Started</td>
    <td>The Vimeo player's buffering has started.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Cued</td>
    <td>The Vimeo player has cued a video for playing.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Ended</td>
    <td>The Vimeo player has finished playing a video.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Loaded</td>
    <td>The Vimeo player has loaded a video.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Milestone</td>
    <td>
      The Vimeo player has reached a particular moment ("milestone") in the playing video.<br />
      &nbsp;<br />
      For "live" videos, milestones are based on when the video has started playing.
    </td>
    <td>
      Set fixed thresholds by percentages or seconds, e.g. "25, 50, 75 per cent".<br />
      &nbsp;<br />
      Only seconds-based thresholds can be used with "live" videos.
    </td>
  </tr>
  <tr>
    <td>Video Paused</td>
    <td>The Vimeo player has paused a video.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Playing</td>
    <td>The Vimeo player is playing a video.</td>
    <td>Set it differently based on the playback state:
      <ul>
        <li>When the video has started playing after it had been first loaded.</li>
        <li>When the video has resumed playing after it had been paused.</li>
        <li>When the video has restarted playing after it had ended.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Video Progress</td>
    <td>The Vimeo player is loading a video.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Seeked</td>
    <td>The Vimeo player has been seeked to a specific time in the video.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Time Updated</td>
    <td>The Vimeo player's playhead position has changed.</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Volume Changed </td>
    <td>The Vimeo player's volume has changed.</td>
    <td>&nbsp;</td>
  </tr>
</table>