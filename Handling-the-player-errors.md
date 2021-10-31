### `Handling the error for the player`
* Handling the player error is done by an `onPlayerError` overridden method 
* We can send the errors for an event system, If there is one integrated into the project for the analytics or set up other suitable mechanisms.

```kotlin
override fun onPlayerError(error: PlaybackException) {
        super.onPlayerError(error)
        val errorName =  error.errorCodeName
        Timber.tag(tag).i(errorName);
        // Handle errors 
    }
```
 