To convert a video to a x264  video file you can use code similar to the code shown below.

This example requires mencoder.exe to be in the same working directory as your program.

```C#
 LibMPlayerCommon.Mencoder a = new LibMPlayerCommon.Mencoder();
 a.Convert2X264(@"\\The\Path\To\The\Video\To\Convert", @"\\The\New\Video\Path.mpg");
 a.ConversionComplete+=new LibMPlayerCommon.MplayerEventHandler(a_ConversionComplete);
 
 private void a_ConversionComplete(object sender, LibMPlayerCommon.MplayerEvent e) 
 {
   MessageBox.Show("Video Converted");
 }
```