<p align="center">
  <img src="https://github.com/devrath/droid-octo-exoplayer/blob/main/assets/exo_player_representation.png">
</p>

### `exo_player_view.xml`
* It is responsible for playing the video.
* It also plays the audio in case of audio.
* It also has the sub-titles.

### `exo_player_control_view.xml`
* Here it has the media control buttons to control the media content of the player.
* The `exo_player_control_view.xml` contains `exo_playback_control_view.xml` and we can define our own view and once the exo-player to use our view instead of the default one.

## `Exo-Player types`
<p align="center">
  <img src="https://github.com/devrath/droid-octo-exoplayer/blob/main/assets/player_types.png">
</p>

### `Player View`
* Here we have the default exo-player displayed. This is sufficient for most cases for just playing the video or audio
```xml
<com.google.android.exoplayer2.ui.PlayerView
    android:id="@+id/exoplayerView"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
```
* But sometimes we, want to add the custom icon instead of an existing one in case of say for example `play`,`forward`,`etc..`
* Simple way to achieve this is adding the param `app:controller_layout_id` and make sure you add `app:use_controller="true"` because if it set to false we need to handle all the actions ourself
* We need to define the layout and use the same Id's as the default ones and then define our custom icons
```xml
<com.google.android.exoplayer2.ui.PlayerView
    android:id="@+id/exoplayerView"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:controller_layout_id="@layout/layout_exoplayer_control_views"
    app:use_controller="true">
```