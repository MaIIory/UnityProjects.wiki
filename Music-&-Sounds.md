How to play a sound:
* Add AudioSource component to an object and can play using embedded 'audio' variable: audio.Play()
* use AudioSource.PlayClipAtPoint


How to adjust sound level:
* Master volume: Edit -> Project Settings -> Audio
* Component volume: Object prefab -> Audio Source
* Using code: Add volume parameter in code:
```c#
AudioSource.PlayClipAtPoint(sound, transform.position,0.8f);
```