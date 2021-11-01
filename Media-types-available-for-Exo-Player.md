<p align="center">
  <img src="https://github.com/devrath/droid-octo-exoplayer/blob/main/assets/media_types.png">
</p>

### `HLS`
* HLS is called `Http-Live-Streaming`
* It is developed by Apple
* Rather than delivering a file at one go, This way we divide the video file into `chunks` and provide the `chunks` to the player one after the other.
* Each chunk is like `10-seconds` in duration.
* The chunks are contained in a `MPEG-2` transport stream.
* `H264` is used as a `video codec`
* A separate manifest file links those segments, This file contains the metadata about the segments and has the extension `.m3u8`.
* One manifest file can link to another manifest file. This gives the `hls` the ability of what we call `adaptive streaming`.
* By this ability, It gives the user to switch the streams without the user getting aware of the switching qualities.
* This is extremely useful in case of varying connectivity speeds and thus avoiding endless buffering.
* By this the stream switches to `lower quality` when the connectivity is low.

```kotlin
#EXTM3U #EXT-X-STREAM-INF:BANDWIDTH=500000,CODECS=“mp4a.40.2,avc1.4D401F”,RESOLUTION=854x480 500k/stream.m3u8 
#EXT-X-STREAM-INF:BANDWIDTH=1000000,CODECS=“mp4a.40.2,avc1.64001F”,RESOLUTION=1280x720 1000k/stream.m3u8 
#EXT-X-STREAM-INF:BANDWIDTH=2000000,CODECS=“mp4a.40.2,avc1.640028”,RESOLUTION=1920x1080 2000k/stream.m3u8
```
