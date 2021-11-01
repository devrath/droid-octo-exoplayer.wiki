<p align="center">
  <img src="https://github.com/devrath/droid-octo-exoplayer/blob/main/assets/track_selection.png">
</p>

* Consider a piece of media `->` It contains multiple tracks of a given type. 
* In a video `->` we can say many tracks for different video quality.
* In the case of audio `->` we can say many languages as audio tracks.
* Exo-Player has to select which subset of each track it has to play.
* Stitch the trach during the playback using a certain policy.
* Say even if there is just one track, exo-player has to determine whether it supports it for the playback.
