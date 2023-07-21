###  Window
1）Xaml 

~~~xml
ws:Window x:Class="WpfApp.MainWindow"
~~~

2）CSharp remove. Inheritance in CS file 

~~~CSharp
public partial class MainWindow 
~~~

###  NoChromeWindow
1）Xaml 

~~~xml
+ <wd:Window
+    xmlns:wd="https://github.com/WPFDevelopersOrg/WPFDevelopers"
    BorderBrush="{StaticResource WD.DangerSolidColorBrush}"
    BorderThickness="1"
+    NoChrome="True"
+    TitleHeight="30">
+    <wd:Window.TitleBar>
+        <Grid Height="40" VerticalAlignment="Center">
+            <Grid.ColumnDefinitions>
+                <ColumnDefinition Width="Auto" />
+                <ColumnDefinition Width="*" />
+                <ColumnDefinition Width="Auto" MinWidth="30" />
+            </Grid.ColumnDefinitions>
+            <Rectangle
+                Grid.ColumnSpan="3"
+                Fill="{StaticResource WD.DangerSolidColorBrush}"
+                IsHitTestVisible="False" />
+            <TextBlock
+                Margin="10,0"
+                VerticalAlignment="Center"
+                Foreground="{StaticResource WD.WindowForegroundColorBrush}"
+                IsHitTestVisible="False"
+                Text="Danger" />
+            <Button
+                x:Name="CloseButton"
+                Grid.Column="2"
+                Width="30"
+                Height="30"
+                HorizontalAlignment="Right"
+                Click="CloseButton_Click"
+                Style="{StaticResource WD.WindowButtonStyle}"
+                ToolTip="关闭">
+                <Path
+                    Width="10"
+                    Height="10"
+                    Data="{StaticResource WD.WindowCloseGeometry}"
+                    Fill="{StaticResource WD.WindowForegroundColorBrush}"
+                    Stretch="UniformToFill" />
+            </Button>
+        </Grid>
+    </wd:Window.TitleBar>
        <Grid>
            <TextBlock
                HorizontalAlignment="Center"
                VerticalAlignment="Center"
                Text="Content" />
        </Grid>
+ </wd:Window>
~~~

2）CSharp CloseClick

~~~CSharp
private void CloseButton_Click(object sender, RoutedEventArgs e)
{
   Close();
}
~~~

###  ToolWindow and `NoChrome="True"`
1）Xaml 

~~~xml
+ <wd:Window
+     xmlns:wd="https://github.com/WPFDevelopersOrg/WPFDevelopers"
+     BorderBrush="Transparent"
+     BorderThickness="0"
+     NoChrome="True"
    ResizeMode="NoResize"
+     TitleHeight="30"
+     WindowStyle="ToolWindow">
+     <wd:Window.TitleBar>
+         <Grid Height="40" VerticalAlignment="Center">
+             <Grid.ColumnDefinitions>
+                 <ColumnDefinition Width="Auto" />
+                 <ColumnDefinition Width="*" />
+                 <ColumnDefinition Width="Auto" MinWidth="30" />
+             </Grid.ColumnDefinitions>
+             <TextBlock
+                 Margin="10,0"
+                 VerticalAlignment="Center"
+                 FontSize="14"
+                 Foreground="{StaticResource WD.SecondaryTextSolidColorBrush}"
+                 IsHitTestVisible="False"
+                 Text="ToolWindow" />
+             <Button
+                 x:Name="CloseButton"
+                 Grid.Column="2"
+                 Width="30"
+                 Height="30"
+                 HorizontalAlignment="Right"
+                 Click="CloseButton_Click"
+                 Style="{StaticResource WD.WindowButtonStyle}"
+                 ToolTip="关闭">
+                 <Path
+                     Width="10"
+                     Height="10"
+                     Data="{StaticResource WD.WindowCloseGeometry}"
+                     Fill="DarkGray"
+                     Stretch="UniformToFill" />
+             </Button>
+         </Grid>
+     </wd:Window.TitleBar>
     <Grid>
            <TextBlock
                HorizontalAlignment="Center"
                VerticalAlignment="Center"
                Text="Content" />
     </Grid>
+ </wd:Window>
~~~

2）CSharp CloseClick

~~~CSharp
private void CloseButton_Click(object sender, RoutedEventArgs e)
{
   Close();
}
~~~



