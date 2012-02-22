This is the easiest way to use mplayer.  You load a video and play it.  This program is a console application. The example is using SDL as the backend engine.  In general on windows you will want to use a different engine depending on whether your program is running on Linux, Mac, or Windows.  The video will open in a separate window in this example.  

If you were running this in a winforms application you could pass in any controls Handle.ToInt32() when initializing the Player class and the video would play inside of your application.

This example requires mplayer.exe to be in the same working directory as your program.

```C#
using System;
using LibMPlayerCommon;

class MainClass
{	
	public static void Main (string[] args)
	{
		int handle = (int)System.Diagnostics.Process.GetCurrentProcess().MainWindowHandle;
		
		MPlayer _play;
		_play = new MPlayer(handle, MplayerBackends.SDL,
			"mplayer");
		
		_play.Play(@"/path/to/some/video.avi");
			
		Console.WriteLine ("Press enter to exit...");
		System.Console.ReadLine();
	}
}

```