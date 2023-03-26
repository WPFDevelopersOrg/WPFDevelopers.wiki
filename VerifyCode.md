1）Xaml
~~~xml
 <Grid Margin="10">
    <Grid.RowDefinitions>
        <RowDefinition Height="auto"/>
        <RowDefinition/>
    </Grid.RowDefinitions>
    <Button Style="{StaticResource SuccessPrimaryButton}" 
            VerticalAlignment="Center"
            HorizontalAlignment="Center"
            Click="Button_Click"
            Content="获取"/>
    <UniformGrid Rows="2" Columns="2" Grid.Row="1">
        <wpfdev:VerifyCode Foreground="LimeGreen" Name="VerifyCode1"/>
        <wpfdev:VerifyCode Foreground="Red" Name="VerifyCode2"/>
        <wpfdev:VerifyCode Foreground="DodgerBlue" Name="VerifyCode3"/>
        <wpfdev:VerifyCode Foreground="HotPink" Name="VerifyCode4"/>
    </UniformGrid>
  </Grid>
~~~
2）CSharp
~~~C#
private void Button_Click(object sender, System.Windows.RoutedEventArgs e)
    {
        var stringBuilder = new StringBuilder();
        stringBuilder.AppendLine($"获取到验证码如下：");
        stringBuilder.AppendLine(VerifyCode1.VerifyCodeText);
        stringBuilder.AppendLine(VerifyCode2.VerifyCodeText);
        stringBuilder.AppendLine(VerifyCode3.VerifyCodeText);
        stringBuilder.AppendLine(VerifyCode4.VerifyCodeText);
        WPFDevelopers.Controls.MessageBox.Show(stringBuilder.ToString(),
            "验证码",
            System.Windows.MessageBoxButton.OK,
            System.Windows.MessageBoxImage.Information);
    }
~~~