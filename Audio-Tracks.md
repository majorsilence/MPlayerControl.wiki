To get a full list of audio tracks use the Discover class.

```c#
Discover file = new Discover("filePathToDiscover.mpg", "mplayerPath.exe");
List<int> tracks = file.AudioList;
```

This will give you a list of audio track ids that can be used with the MPlayer class function SwitchAudioTrack.

