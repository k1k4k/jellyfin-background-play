# Changelog

What's new in each version, as shown in Jellyfin's plugin catalog.

## 0.2.0

- SyncPlay: the Stop button and the close cross now stop the video for everyone in the group (Jellyfin only stopped your own screen). The Stop buttons of the "Now playing" screen and of the music bar do the same.
- SyncPlay: going back still keeps the video playing in the background, without pausing or stopping it for the others; the next episode, pause and seeking keep following the group.

## 0.1.2

- On a phone (including as a remote control): the Stop button is back, for videos and music (Jellyfin hides it on mobile). In the bottom bar it sits next to pause; on the "Now playing" screen the big pause button becomes a centered pause | stop button.

## 0.1.1

- Fixed: after visiting the dashboard (or the metadata manager and other admin pages), going back from the player stopped the video again, and the Stop button and close cross were missing from the player.

## 0.1.0

- Leaving the video player (back arrow, browser back) no longer stops the video: it keeps playing in the background.
- The same mini player bar as for music shows up at the bottom: play/pause, stop, previous/next episode, seek, volume. Click it to get back to the player.
- The next episode starts in the background without bringing the player back.
- New Stop button next to pause in the player, and a close cross at its top right, to stop the video and leave.
