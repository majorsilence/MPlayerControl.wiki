The MPlayer object has several events, functions, and properties.

```c#
int handle = (int)this.Handle; 
           
MPlayer play = new MPlayer(handle, MplayerBackends.Direct3D, @"\\path\to\mplayer.exe");
```
If we have the __play__ object above the following events and functions are available.


# Events
* __CurrentPosition__ - Event is raised when the files time position changes
* __VideoExited__ - Event is raised when the end of file is reached.  Also works with audio files.

# Functions
* __MPlayer(int wid, MplayerBackends backend)__ - Initialize MPlayer object
    * wid - handle of gui object that video will play on
* __MPlayer(int wid, MplayerBackends backend, string mplayerPath)__ - Initialize MPlayer object
    * wid - handle of gui object that video will play on
* __MPlayer(int wid, MplayerBackends backend, string mplayerPath, bool loadMplayer)__ - Initialize MPlayer object
    * loadMplayer - Load mplayer.exe immediately in the background.
* int __CurrentPlayingFileLength()__ - Retrieves the number of seconds of the current playing video.
* int __GetCurrentPosition()__  - Get the current position in the file being played.
    * It is highly recommended to use the CurrentPosition event instead.
* void __LoadFile(string filePath)__ - Starts a new video/audio file immediately.  Requires that Play has been called.
* void __MovePosition(int timePosition)__ - Move to a new position in the video in seconds.
* void __Mute()__ - Toggle Mute.  
* void __Pause()__ - Pause the current video.  If paused it will unpause.
* void __Play(string filePath)__ - Load and start playing a video.
* void __Quit()__ - Close MPlayer instance.
* void __Seek(int value, Seek type)__ - Seek a new position.  Seek to some place in the movie.
    * Seek.Relative is a relative seek of +/- value seconds (default).
    * Seek.Percentage is a seek to value % in the movie.
    * Seek.Percentage is a seek to value % in the movie.
* void __SetSize(int width, int height)__ - Change the width and height of the playing video.
* void __Stop()__ - Stop the current video.
* void __SwitchAudioTrack(int track)__ - Switch the audio track that is playing in the video.
    * Use the Discover class to find this information
* void __SwitchSubtitle(int sub)__ - Switch the subtitles that are displayed in the video.
    * Use the Discover class to find this information
* void __ToggleFullScreen()__ - Toggle Fullscreen.
* void __Volume(int volumn)__ - Changes volume. Accepts a volume value of 0 - 100.

# Properties
* int __CurrentStatus__ - The current status of the player. Paused, Playing, Stopped.
* bool __FullScreen__ - Get if the video is full is screen or not.  Set video to play in fullscreen.
* bool __MplayerRunning__ - Is mplayer already running?  True or False.