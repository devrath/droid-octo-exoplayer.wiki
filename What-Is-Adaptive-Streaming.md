| **`General Contents`** | **`Contents of ABS`** |
| ---------------------- | --------------------- |
| [Streaming for the content every day.](https://github.com/devrath/droid-octo-exoplayer/wiki/What-Is-Adaptive-Streaming#streaming-for-the-content-every-day) | [Adaptive Bitrate Streaming (ABS)](https://github.com/devrath/droid-octo-exoplayer/wiki/What-Is-Adaptive-Streaming#adaptive-bitrate-streaming-abs) |
| [Challenge faced in streaming](https://github.com/devrath/droid-octo-exoplayer/wiki/What-Is-Adaptive-Streaming#challenge-faced-in-streaming) | [How the adaptive bitrate streaming happen](https://github.com/devrath/droid-octo-exoplayer/wiki/What-Is-Adaptive-Streaming#how-the-adaptive-bitrate-streaming-happen) |
| [Summary from the challenge](https://github.com/devrath/droid-octo-exoplayer/wiki/What-Is-Adaptive-Streaming#summary-from-the-challenge) | [Popular resolutions](https://github.com/devrath/droid-octo-exoplayer/wiki/What-Is-Adaptive-Streaming#popular-resolutions) |
| [What is a Bit rate](https://github.com/devrath/droid-octo-exoplayer/wiki/What-Is-Adaptive-Streaming#what-is-a-bit-rate) | [Different technologies available for ABS](https://github.com/devrath/droid-octo-exoplayer/wiki/What-Is-Adaptive-Streaming#different-technologies-available-for-abs) |
| [Challenge in bit rate consumption](https://github.com/devrath/droid-octo-exoplayer/wiki/What-Is-Adaptive-Streaming#challenge-in-bit-rate-consumption) | [Switching between multiple tracks]() |
| [Different types of streaming](https://github.com/devrath/droid-octo-exoplayer/wiki/What-Is-Adaptive-Streaming#different-types-of-streaming) | [Flow of switching the streams in ABS](https://github.com/devrath/droid-octo-exoplayer/wiki/What-Is-Adaptive-Streaming#flow-of-switching-the-streams-in-abs) |


## `Streaming for the content every day.`
* Video streaming becomes a conventional everyday activity for a large portion of the global population.
* A poor streaming experience drives the user away in like 90 seconds, often users demand quality in streaming.
* User experience is most important. 

## `Challenge faced in streaming`
* End users use a variety of devices for streaming 
* Then the network connectivity of the devices also varies over different types of connections.

## `Summary from the challenge`
_**One size does not fit for all**_ -----> _`Thus`_ ----->  _**It has to be adaptive bitrate streaming**_

## `What is a Bit rate`
* Bit rate is the speed at which the bits are carried from one location to another, In other words from point-a to point-b.
* So we can also say it is the speed at which the video is transferred to the end-users device.
* Say the bit rate is higher, The video quality is also better.

## `Challenge in bit rate consumption`
_**If the bitrate is higher than the user's bandwidth -----> _`Thus`_ -----> It will create a bottleneck for the video and will result in buffering.**_

### Different types of streaming

| `Progressive Streaming` | `Adaptive Bitrate Streaming` | `Multi Bit Rate Streaming` |
| ----------------------- | ---------------------------- | -------------------------- |
| <p><img src="https://github.com/devrath/droid-octo-exoplayer/blob/main/assets/img_progressive_streaming.png"></p> | <p><img src="https://github.com/devrath/droid-octo-exoplayer/blob/main/assets/img_adaptive_bitrate_streaming.png"></p> | <p><img src="https://github.com/devrath/droid-octo-exoplayer/blob/main/assets/img_multi_bitrate_streaming.png"></p> |
| This is one of the first streaming methods, Here the single file to be buffered is generated without thinking of end-user specifics. Due to this it leads to poor user experience and buffering | Explained below in detail, `ExoPlayer` uses this | `MBS` lies some where in between `PBS` and `ABS`, Here multiple video files are generated and the player pics one or resolved to a suitable one, But since its not adaptable to fluctuating video network, it still leads to buffering in many of the times | 

## `Adaptive Bitrate Streaming (ABS)`
* ABS is the solution for the challenge faced in delivering the bits to the end-users during the streaming.
* It addresses the streaming issues faced by the end-users related to quality
* It provides the users with an `optimum video quality` ---> Adjusting the video quality in real-time ---> Based on `bandwidth` and `video quality.`
* In simple terms ABS is generated based on taking input on factors like `internet connectivity, `bandwidth`, `speed`, `device processing`, `users device size` and delivers the most optimum video file. 

## `How the adaptive bitrate streaming happen`
<p align="center">
  <img src="https://github.com/devrath/droid-octo-exoplayer/blob/main/assets/img_adaptive_bitrate_streaming.png">
</p>

* Streaming platform accepts the video signal.
* `ABR` instead of creating a single bit rate for end-user consumption, The transcoding engine generates multiple bitrates at different resolutions.
* With the `ABR` in action, the user's player can choose the most appropriate bit rate suitable for it based on `internet speed`, `bandwidth`, `screen size` to enable smooth streaming without buffering.
* `ABR` is not just a one-time process but a continuous process and the bit rate changes according to the end-users variables that alter the bit rate.
* This is possible because before the playback starts the user player downloads the manifest file that provides the possible available bit rates, then the device chooses the suitable bit rate and starts the playback. Because of this, the success rate is significantly increased.


## `Popular resolutions` 
<p align="center">
  <img src="https://github.com/devrath/droid-octo-exoplayer/blob/main/assets/popular_bit_rates.png">
</p>

## `Different technologies available for ABS`
_**All the below three are based on `ABS`**_
* **`MPEG-DASH`**: Dynamic adaptive streaming became an international standard in 2011.
* **`HLS`**: This is HTTP based streaming system made by apple
* **`SMOOTH`** This is Microsoft smooth streaming system made by Microsoft.

## `Flow of switching the streams in ABS`
<p align="left">
  <img width=400 height=400 src="https://github.com/devrath/droid-octo-exoplayer/blob/main/assets/streaming_switching.jpeg">
</p>

