### [If you are concerned about memory usage, please use the following methodsissues 77](https://github.com/WPFDevelopersOrg/WPFDevelopers/issues/77)
~~~C#
       var screenCaptureExt = new ScreenCaptureExt();
       screenCaptureExt.SnapCanceled += ScreenCaptureExt_SnapCanceled;
       screenCaptureExt.SnapCompleted += ScreenCaptureExt_SnapCompleted;

        private void ScreenCaptureExt_SnapCompleted(System.Windows.Media.Imaging.BitmapSource bitmap)
        {
           //Completed
        }

        private void ScreenCaptureExt_SnapCanceled()
        {
           //Canceled
        }
~~~

### CSharp  

~~~C#
Application.Current.Dispatcher.Invoke(new Action(delegate
{
    var screenCapturer = new ScreenCapture();
    screenCapturer.SnapCompleted += ScreenCapturer_SnapCompleted;
    screenCapturer.SnapCanceled += ScreenCapturer_SnapCanceled;
    screenCapturer.Capture();
}));
 private void ScreenCapturer_SnapCanceled()
 {
    //Canceled
 }

private void ScreenCapturer_SnapCompleted(CroppedBitmap bitmap)
{
   //Completed
}
~~~
[When the loaded resource dictionary cannot be written in App.xaml, ScreenCapture and ScreenCut cannot be used normally when written in Window.Resources.](https://github.com/WPFDevelopersOrg/WPFDevelopers/issues/68)

## Introduce resources to the current page
~~~xml
<Window>
  <Window.Resources>
       <ResourceDictionary.MergedDictionaries>
           <ResourceDictionary Source="pack://application:,,,/WPFDevelopers;component/Themes/Light.Blue.xaml"/>
           <!--需要注意 wd:Resources 必须在配色主题后，Theme="Dark" 为黑色皮肤-->
           <wd:Resources Theme="Light"/>
           <ResourceDictionary Source="pack://application:,,,/WPFDevelopers;component/Themes/Theme.xaml"/>
       </ResourceDictionary.MergedDictionaries>
  </Window.Resources>
  <Button Content="ScreenCapture" VerticalAlignment="Top" HorizontalAlignment="Center" Click="Button_Click" Margin="0,10"/>
</Window>
~~~
## Send its own Resources when showing the ScreenCapture control.
~~~C#
private void Button_Click(object sender, RoutedEventArgs e)
{
  Dispatcher.Invoke(new Action(delegate
  {
     ScreenCapture screenCapturer = new ScreenCapture(resources: this.Resources);
     screenCapturer.Capture();
  }));
}
~~~