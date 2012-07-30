To get a full list of audio tracks use the Discover class.

```c#
Discover file = new Discover("filePathToDiscover.mpg", "mplayerPath.exe");
List<string> tracks = file.AudioList;
```