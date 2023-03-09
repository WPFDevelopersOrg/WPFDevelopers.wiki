Welcome to the WPFDevelopers wiki!

Step 1: Add nuget;
~~~xml
Install-Package WPFDevelopers
~~~
Step 2: Add nodes to App.xaml;
~~~xml
<Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                    <ResourceDictionary Source="pack://application:,,,/WPFDevelopers;component/Themes/Light.Blue.xaml"/>
                    <!--需要注意ws:Resources 必须再配色主题后，Theme="Dark" 为黑色皮肤-->
                    <ws:Resources Theme="Light"/>
                    <ResourceDictionary Source="pack://application:,,,/WPFDevelopers;component/Themes/Theme.xaml"/>
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
~~~
Step 3: Add the namespace;
~~~xml
xmlns:wpfdev="https://github.com/WPFDevelopersOrg/WPFDevelopers"
~~~
