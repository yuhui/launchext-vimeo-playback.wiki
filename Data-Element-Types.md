<table>
  <tr>
    <th>Data Element</th>
    <th>Description</th>
    <th>Data type</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td>Player Autopaused</td>
    <td>Whether the video is autopaused (<code>true</code>) or not (<code>false</code>).</td>
    <td>Boolean</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Player Colour</td>
    <td>Colour of the Vimeo player.</td>
    <td>String</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Player State</td>
    <td>Current state of the Vimeo player.</td>
    <td>String</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Error Message</td>
    <td>Message about the error that occurred.</td>
    <td>String</td>
    <td>Only available with the "Player Error" Event Type.</td>
  </tr>
  <tr>
    <td>Error Method</td>
    <td>Method that generated the error that occurred.</td>
    <td>String</td>
    <td>Only available with the "Player Error" Event Type.</td>
  </tr>
  <tr>
    <td>Error Name</td>
    <td>Name of the error that had occurred.</td>
    <td>String</td>
    <td>Only available with the "Player Error" Event Type.</td>
  </tr>
  <tr>
    <td>Video Current Time</td>
    <td>Elapsed time in seconds since the video started playing.</td>
    <td>Floating point number</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Duration</td>
    <td>Duration in seconds of the currently playing video.</td>
    <td>Integer</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video ID</td>
    <td>Vimeo ID of the currently loaded/playing video.</td>
    <td>String</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Loaded Fraction</td>
    <td>Fraction of the video between <code>0</code> and <code>1</code> that the player shows as buffered.</td>
    <td>Floating point number</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Looped</td>
    <td>Whether the video is looped (<code>true</code>) or not (<code>false</code>).</td>
    <td>Boolean</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Milestone</td>
    <td>Milestone that has been played for the currently playing video.</td>
    <td>String</td>
    <td>Only available with the "Video Milestone" Event Type.</td>
  </tr>
  <tr>
    <td>Video Muted</td>
    <td>Whether the video is muted (<code>true</code>) or unmuted (<code>false</code>).</td>
    <td>Boolean</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Playback Rate</td>
    <td>Playback rate of the currently playing video.</td>
    <td>Floating point number</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Played Segment Time</td>
    <td>Duration of seconds since the video was last played.</td>
    <td>Floating point number</td>
    <td>Only available with the "Video Paused", "Video Ended" and "Player Removed" Event Types.</td>
  </tr>
  <tr>
    <td>Video Played Total Time</td>
    <td>Total duration of seconds between all the video plays and pauses.</td>
    <td>Floating point number</td>
    <td>Only available with the "Video Paused", "Video Ended" and "Player Removed" Event Types.</td>
  </tr>
  <tr>
    <td>Video Title</td>
    <td>Vimeo title of the currently loaded/playing video.</td>
    <td>String</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Type</td>
    <td>Type of the currently loaded/playing video: <code>live</code><code>video-on-demand</code>.</td>
    <td>String</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video URL</td>
    <td>Vimeo URL of the currently loaded/playing video.</td>
    <td>String</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>Video Volume</td>
    <td>The player's current volume between <code>0</code> and <code>1</code>.</td>
    <td>Floating point number</td>
    <td>&nbsp;</td>
  </tr>
</table>