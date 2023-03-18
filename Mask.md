### Control Add Mask
1) Set Mask.Child.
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

### Window Show Add Mask
```C#
new Window1().MaskShow();
```

### Window ShowDialog Add Mask
```C#
new Window1().MaskShowDialog();
```