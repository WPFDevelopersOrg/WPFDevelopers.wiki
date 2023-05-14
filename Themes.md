Replace the topic in the App. xaml file node '<ResourceDictionary. MergedDictionaries>'
~~~xml
<Application x:Class="WPFDevelopers.Samples.App"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
+            xmlns:wd="https://github.com/WPFDevelopersOrg/WPFDevelopers"
             StartupUri="ExampleViews\MainWindow.xaml" ShutdownMode="OnMainWindowClose">
    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
-               <ResourceDictionary Source="pack://application:,,,/WPFDevelopers;component/Themes/Light.Blue.xaml"/>
+               <ResourceDictionary Source="pack://application:,,,/WPFDevelopers;component/Themes/Light.***.xaml"/>
                <!--需要注意ws:Resources 必须再配色主题后，Theme="Dark" 为黑色皮肤-->
                <wd:Resources Theme="Light"/>
                <ResourceDictionary Source="pack://application:,,,/WPFDevelopers;component/Themes/Theme.xaml"/>
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
</Application>
~~~
### Blue
~~~xml
 <ResourceDictionary Source="pack://application:,,,/WPFDevelopers;component/Themes/Light.Blue.xaml"/>
~~~
![image](https://user-images.githubusercontent.com/23089734/223944547-63330e35-713e-40ac-901b-5b26b45d4fa3.png)

### Red
~~~xml
 <ResourceDictionary Source="pack://application:,,,/WPFDevelopers;component/Themes/Light.Red.xaml"/>
~~~
![image](https://user-images.githubusercontent.com/23089734/223944690-42f15629-9d99-49a1-adda-82283569ba47.png)


### Green
~~~xml
 <ResourceDictionary Source="pack://application:,,,/WPFDevelopers;component/Themes/Light.Green.xaml"/>
~~~
![image](https://user-images.githubusercontent.com/23089734/223944798-5254fe34-4803-408c-961e-a8c52ccd922a.png)


### Orange
~~~xml
 <ResourceDictionary Source="pack://application:,,,/WPFDevelopers;component/Themes/Light.Orange.xaml"/>
~~~
![image](https://user-images.githubusercontent.com/23089734/223944987-55b719b4-46ec-40b4-a4db-3c3e1403f872.png)


### Pink
~~~xml
 <ResourceDictionary Source="pack://application:,,,/WPFDevelopers;component/Themes/Light.Pink.xaml"/>
~~~
![image](https://user-images.githubusercontent.com/23089734/223945051-504630a2-c416-452a-9889-2ac23fd826af.png)


### Purple
~~~xml
 <ResourceDictionary Source="pack://application:,,,/WPFDevelopers;component/Themes/Light.Purple.xaml"/>
~~~
![image](https://user-images.githubusercontent.com/23089734/223945087-569a78e2-2cf0-4d5c-a35c-f491d7984cd9.png)


### Please refer to the following for customized theme colors
- Create a new theme resource `Light.Carmine.xaml` file.
~~~xml
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                    xmlns:po="http://schemas.microsoft.com/winfx/2006/xaml/presentation/options" po:Freeze="True">
   
     <!--Default颜色-->
    <Color x:Key="WD.DefaultBorderBrushColor" po:Freeze="True">#CD7474</Color>
    <SolidColorBrush x:Key="WD.DefaultBorderBrushSolidColorBrush" Color="{StaticResource WD.DefaultBorderBrushColor}" po:Freeze="True"></SolidColorBrush>
    <Color x:Key="WD.DefaultBackgroundColor" po:Freeze="True">#CFA0A0</Color>
    <SolidColorBrush x:Key="WD.DefaultBackgroundSolidColorBrush" Color="{StaticResource WD.DefaultBackgroundColor}" po:Freeze="True"></SolidColorBrush>
    <Color x:Key="WD.DefaultBackgroundPressedColor" po:Freeze="True">#B70404</Color>
    <SolidColorBrush x:Key="WD.DefaultBackgroundPressedSolidColorBrush" Color="{StaticResource WD.DefaultBackgroundPressedColor}" po:Freeze="True"></SolidColorBrush>
    <!--Primary颜色-->
    <Color x:Key="WD.PrimaryNormalColor" po:Freeze="True">#B31B1B</Color>
    <SolidColorBrush x:Key="WD.PrimaryNormalSolidColorBrush" Color="{StaticResource WD.PrimaryNormalColor}" po:Freeze="True"></SolidColorBrush>
    <SolidColorBrush x:Key="WD.WindowBorderBrushSolidColorBrush" Color="{StaticResource WD.PrimaryNormalColor}" po:Freeze="True"></SolidColorBrush>

    <Color x:Key="WD.PrimaryMouseOverColor" po:Freeze="True">#BB5F5F</Color>
    <SolidColorBrush x:Key="WD.PrimaryMouseOverSolidColorBrush" Color="{StaticResource WD.PrimaryMouseOverColor}" po:Freeze="True"></SolidColorBrush>

    <Color x:Key="WD.PrimaryPressedColor" po:Freeze="True">#B70404</Color>
    <SolidColorBrush x:Key="WD.PrimaryPressedSolidColorBrush" Color="{StaticResource WD.PrimaryPressedColor}" po:Freeze="True"></SolidColorBrush>

</ResourceDictionary>
~~~
- Import the resource file `Light.Carmine.xaml` to `App.xaml`.
- Please fill in the path of the resource file `pack://application:,,,/My project;component/Light.Carmine.xaml`
~~~xml
 <ResourceDictionary Source="pack://application:,,,/WPFApp1;component/Light.Carmine.xaml"/>
~~~
![image](https://user-images.githubusercontent.com/23089734/223945200-97ea8889-a8cc-4e6c-aca7-95cba24b39a2.png)
