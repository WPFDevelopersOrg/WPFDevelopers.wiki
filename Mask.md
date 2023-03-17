```xml
            <Border Background="LawnGreen" Height="200"
                    wd:Mask.IsShow="true"
                    Margin="10">
                <wd:Mask.Child>
                    <Border>
                        <TextBox wd:ElementHelper.IsWatermark="True"
                                 wd:ElementHelper.Watermark="我是蒙板输入框"/>
                    </Border>
                </wd:Mask.Child>
                <Button Content="Mask" 
                        VerticalAlignment="Center" 
                        HorizontalAlignment="Center"/>
            </Border>
```