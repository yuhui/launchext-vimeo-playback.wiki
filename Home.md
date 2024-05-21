![[Vimeo Playback extension icon]](https://github.com/yuhui/launchext-vimeo-playback/blob/master/app-icon%20192x192.jpg?raw=true)

# Introduction

This is an extension for Adobe Experience Platform Tags to track Vimeo video playback.

It performs the following functions:

- Prepares Vimeo IFrame elements for playback tracking.
- Detects all Vimeo player and playback events, including playback state change, playback rate changes, and player errors.

It also allows a selector to be used to select specific Vimeo IFrame elements to track their playback.

[Adobe Exchange Program app listing](https://exchange.adobe.com/apps/ec/108937)

***

# Quick Start

1. Create a new Rule or open an existing Rule, for example, one with a "Window Loaded" Event.
2. _(optional)_ Add the "Load Vimeo Player SDK Script" [Action Type](./Action-Types).
3. Add the "Enable video playback tracking" [Action Type](./Action-Types). If the "Load Vimeo Player SDK Script" Action Type was not used, then this Action Type will ensure that the Vimeo Player SDK script is loaded.

Then add the appropriate [Event Types](./Event-Types) in your Rules to track Vimeo video playback interactions. Refer to each Event Type's table of Data Element Types that you can use in your Rules' Conditions and Actions.

Use the appropriate [Data Element Types](./Data-Element-Types) in your Rules to retrieve data about the Vimeo video playback interactions, like the player's state, current time, video URL, etc. More information is available when setting up the Data Element Type.

# Tutorials

Refer to the tutorials, starting with [Tutorial 1: basic implementation](./Tutorial-1:-basic-implementation) to get more details on using the Vimeo Playback extension.