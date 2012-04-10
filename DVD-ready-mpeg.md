To convert a video to a dvd ready mpeg video file you can use code similar to the code shown below.

This example requires mencoder.exe to be in the same working directory as your program.

```C#
 public void Convert()
 {
     LibMPlayerCommon.Mencoder a = new LibMPlayerCommon.Mencoder(); 
     a.Convert2DvdMpeg(LibMPlayerCommon.Mencoder.RegionType.NTSC, 
         @"\\The\Path\To\The\Video\To\Convert", @"\\The\New\Video\Path.mpg");
  
     a.ConversionComplete+=new LibMPlayerCommon.MplayerEventHandler(a_ConversionComplete);
 }
 
 private void a_ConversionComplete(object sender, LibMPlayerCommon.MplayerEvent e)
 { 
    System.Console.WriteLine("Video Converted");
 }
```


