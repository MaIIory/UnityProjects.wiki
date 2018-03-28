How to play a sound:
* Add AudioSource component to an object and can play using embedded 'audio' variable: audio.Play() - The problem is that it stops playing when parent object is destroyed. So it isn't useful for object that could be destroyed.
* use AudioSource.PlayClipAtPoint


How to adjust sound level:
* Master volume: Edit -> Project Settings -> Audio
* Component volume: Object prefab -> Audio Source
* Using code: Add volume parameter in code:
```c#
AudioSource.PlayClipAtPoint(sound, transform.position,0.8f);
```