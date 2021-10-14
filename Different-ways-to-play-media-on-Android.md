<p align="center">
  <img width=600 height=300 src="https://github.com/devrath/droid-octo-exoplayer/blob/main/assets/media_content.png">
</p>

## `Different ways for playing media in android`
* _**`Implicit events.`**_
* _**`YouTube Player API.`**_
* _**`Media Player.`**_
* _**`Exo Player.`**_
* _**`Custom Player.`**_ 

### `Implicit events.`
* Using the implicit intents, We specify the app's ability to do something.
* Here for playing the media, We specify an `ACTION_VIEW` and the `URI` of the media to be played in it.
* Say if there is an app in the device that can handle it, It will launch and play the media using the external application.
* Downside of this is we will not be able to play the app within the application and need to use another application to handle the intent.

### `YouTube Player API.`
* Using the youtube player API you can click on the youtube player and make it launch on youtube.
* Also youtube provides its own embedded player so we can launch the player within the application. This is useful if you want to play videos within the application and more importantly from the youtube service.

### `Media Player.`

