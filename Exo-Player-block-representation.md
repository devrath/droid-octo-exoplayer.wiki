<p align="center">
  <img src="https://github.com/devrath/droid-octo-exoplayer/blob/main/assets/exo_player_block_diagram.png">
</p>


* **`Exo Player instance`**:
  * We have an instance of `Exo player`.
  * For the instance of the `Exo player` we need to inform what it needs to play. To tell what it needs to play we need a `media source`.
* **`Media Source`**: 
  * We provide the URI to the `media source` and it is the responsibility of the `media source` to load that file.
  * The URI can be in the `assets of the device` or it can be in the `device internal storage` or it can be `somewhere on the internet`.
  * It is the responsibility of the `media source` to load the file to the media player instance.
* **`Data Source`**: 
  * Now the `media source` uses the `data source` to load the media into the `media source` and exposes it into the `Exo player` instance.
* **`Track Selector`**: 
  * There can be multiple tracks associated with a media file. Say if we are using a `Dash stream`, there are multiple tracks associated depending on the different resolution.
  * It is the `track selector` that selects what `track` from the `multiple tracks associated` need to be played in the `Exo player` instance.
* **`UI`**: 
  * The UI is provided uses the Exo player instance to play the media, The UI can be your own custom UI or the default Exo player UI. 
* **`Load Control`**: 
  * The load control decides when the video is being played in the Exo player instance.
* **`Render`**: 
  * The is a video renderer for video and audio render for audio.