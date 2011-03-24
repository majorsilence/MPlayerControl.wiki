To convert a video to a dvd ready mpeg video file you can use code similar to the code shown below

`public void Convert()`
`{`
`&nbsp;&nbsp;&nbsp;&nbsp;LibMPlayerCommon.Mencoder a = new LibMPlayerCommon.Mencoder();`
`    a.Convert2DvdMpeg(LibMPlayerCommon.Mencoder.RegionType.NTSC, "\\The\Path\To\The\Video\To\Convert", "\\The\New\Video\Path.mpg");`

`    a.ConversionComplete+=new LibMPlayerCommon.MplayerEventHandler(a_ConversionComplete);`
`}`

`private void a_ConversionComplete(object sender, LibMPlayerCommon.MplayerEvent e)`
`{`
`    MessageBox.Show("Video Converted");`
`}`



