MPlayerControl is a library written in c# and usable from any .NET language (c#, IronPython, VB.NET, IronRuby, etc..) and example program for accessing mplayer, libmpv, mencoder, ffmpeg, and ffprobe.  With it you can watch videos, listen to audio, or convert videos.  You can also do anything that is possible with mencoder.

This is a personal project that as of 2022 is just for me to play around with things.  If you are a dotnet developer looking for a way to interact with video and audio I suggest one of these projects instead.

* https://github.com/mpv-player/mpv-examples/tree/master/libmpv/csharp
* https://github.com/videolan/libvlcsharp


LibMPlayerCommon (v1)/Majorsilence.Media.Videos (v2) is the code that wraps mplayer, libmpv, and mencoder.  
MPlayerExample is an example .NET winform user interface.
WpfMPlayer is a wpf user control and wpf example program (Windows only).

Both have been tested on Windows (XP/7/8) and Linux (Ubuntu 10.04/10.10/11.04/12.04/14.04/16.04 and OpenSuse 10.3).  Presumably both the library and user interface (winform) should work on OS X.

Some included functions that are included make it simple to convert x264, mpeg, avi, and even create a slideshow with music.

The two main classes are MPlayer and MEncoder.  There are also other supporting classes SlideShow and Discover.

The Discover class makes it very simple to retrieve information on video or audio file or even discover if it is a video or audio file.

# Version 1.8+ - net6.0 - Basics
TODO

Mainly namespace changes, removal of old code, and the addition of ffmpeg and ffprobe.  For example

* __using LibMPlayerCommon;__ changes to __using Majorsilence.Media.Videos;__.


# Version 1.6 or less - net48 - Basics
* [Play a Video](https://github.com/majorsilence/MPlayerControl/wiki/Play-a-Video)
* [WPF User Control](https://github.com/majorsilence/MPlayerControl/wiki/Play-a-Video--Simple-WPF-User-Control)
* [Winform User Control](https://github.com/majorsilence/MPlayerControl/wiki/Play-a-video-using-Winform-Control)
* [GTK Widget Control](https://github.com/majorsilence/MPlayerControl/wiki/Gtk-User-Control)
* [Discover File Details/Audio Tracks](https://github.com/majorsilence/MPlayerControl/wiki/Audio-Tracks)
* [Create X264 Videos](https://github.com/majorsilence/MPlayerControl/wiki/Create-X264-Video)
* [Create Slide Shows](https://github.com/majorsilence/MPlayerControl/wiki/Slide-Shows)
* [Create DVD ready mpeg](https://github.com/majorsilence/MPlayerControl/wiki/DVD-ready-mpeg)
* [MPlayer Events and Functions](https://github.com/majorsilence/MPlayerControl/wiki/Mplayer-Events-and-Functions)

