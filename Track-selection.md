<p align="center">
  <img src="https://github.com/devrath/droid-octo-exoplayer/blob/main/assets/track_selection.png">
</p>

* Consider a piece of media `->` It contains multiple tracks of a given type. 
* In a video `->` we can say many tracks for different video quality.
* In the case of audio `->` we can say many languages as audio tracks.
* Exo-Player has to select which subset of each track it has to play.
* Stitch the trach during the playback using a certain policy.
* Say even if there is just one track, exo-player has to determine whether it supports it for the playback.

#### `Points to consider when performing the track selection`
* `Tracks` that are currently present in the media and their `sample formats`
   * Sample format refers to the resolution
   * Sample format refers to frame rate
* `Track selection flags` specified in the media itself. Some formats support a track should be selected by default(FlagDefault) and a flag indicating a flag should always be selected(FlagForced). The `HLS` has some 
   * Flag `DEFAULT`
   * Flag `FORCED`
   * Flag `AUTOSELECT`
* `The Codec and performance limitation of Track Renderers` that will render the media. Limitation refers to the limit of the codec and the device itself.
   * MediaCodecVideoTrackRenderer
   * MediaCodecAudioTrackRenderer
* `Application-specific requirements`
   * Even if a good quality of the track is available, the application may restrict it.
* `Preference of user`
   * If 2 audio tracks are available, the user may use the track based on preferences
   * Also scenario like if the English may prefer to change track if its a foreign language

### `Some features introduced in the latest Exo player`
* A `sample source` will expose all the tracks that are present in a media - Regardless of the device or the track renderers are able to play them.
* Any flags represented in the media related to tracking selection will be represented in format objects describing the tracks.
* When the available tracks have been determined, They will be passed along with the track renderers to the new track selector interface.
* The track selector API helps in writing the user to select the track based on certain conditions like language based on user preference etc.
* `DefaultTrackSelector` already built-in suitable for all the scenarios.
* `CustomTrackSelector` is available for custom user-defined scenarios.
* Addressing the limitations of `track-renderers`. Each track renderer will provide the functionality to play the track and adapt between multiple tracks of a given type.



