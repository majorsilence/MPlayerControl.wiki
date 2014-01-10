The MPlayer object has several events and functions that.

```c#
int handle = (int)this.Handle; 
           
MPlayer play = new MPlayer(handle, MplayerBackends.Direct3D, @"\\path\to\mplayer.exe");
```
If we have the __play__ object above the following events and functions are avaialble.


# Events
* CurrentPosition - Event is raised when the files time position changes
* VideoExited - Event is raised when the end of file is reached.  Also works with audio files.

# Functions
* int CurrentPlayingFileLength() - Retrieves the number of seconds of the current playing video.
* int GetCurrentPosition()  - Get the current position in the file being played.
    * It is highly recommended to use the CurrentPosition event instead.

# Properties
* int CurrentStatus - The current status of the player. Paused, Playing, Stopped.
* bool FullScreen - Get if the video is full is screen or not.  Set video to play in fullscreen.