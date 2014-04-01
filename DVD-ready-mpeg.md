To convert a video to a dvd ready mpeg video file you can use code similar to the code shown below.

This example requires mencoder.exe to be in the same working directory as your program.

## C Sharp
```c#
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

## VB
```vb
Public Sub Convert()
	Dim a As New LibMPlayerCommon.Mencoder()
	a.Convert2DvdMpeg(LibMPlayerCommon.Mencoder.RegionType.NTSC, "\\The\Path\To\The\Video\To\Convert", "\\The\New\Video\Path.mpg")

	a.ConversionComplete += New LibMPlayerCommon.MplayerEventHandler(AddressOf a_ConversionComplete)
End Sub

Private Sub a_ConversionComplete(sender As Object, e As LibMPlayerCommon.MplayerEvent)
	System.Console.WriteLine("Video Converted")
End Sub
```


