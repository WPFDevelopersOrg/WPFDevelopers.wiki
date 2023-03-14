### ContextMenu

~~~xml
<ContextMenu>
  <MenuItem Header="Menu1"/>
  <MenuItem Header="Menu2"/>
  <MenuItem Header="Menu3"/>
</ContextMenu>
~~~

### Menu

~~~xml
<Menu>
    <MenuItem Header="MenuItem 1">
        <MenuItem Header="MenuItem 1.1">
            <MenuItem.Icon>
                <Path Data="{DynamicResource PathWarning}" 
                              Fill="{DynamicResource PrimaryNormalSolidColorBrush}"
                              Stretch="Uniform" Height="20" Width="20"/>
            </MenuItem.Icon>
            <MenuItem Header="MenuItem 1.1.1">
                <MenuItem Header="MenuItem 1.1.1.1"/>
                <MenuItem Header="MenuItem 1.1.1.2"/>
            </MenuItem>
            <MenuItem Header="MenuItem 1.1.2"/>
        </MenuItem>
        <Separator/>
        <MenuItem Header="MenuItem 1.2"/>
        <MenuItem Header="MenuItem 1.3"/>
        <MenuItem Header="MenuItem 1.4"/>
        <MenuItem Header="MenuItem 1.5"/>
    </MenuItem>
    <MenuItem Header="MenuItem 2"/>
    <MenuItem Header="MenuItem 3"/>
    <MenuItem Header="MenuItem 4"/>
</Menu>
~~~

### Button

~~~xml
    <WrapPanel Margin="0,10">
        <Button Content="Default"/>
        <Button Content="Default" Margin="10,0" Style="{DynamicResource PrimaryButton}"/>
        <Button Content="Success" Style="{DynamicResource SuccessDefaultButton}"/>
        <Button Content="Success" Margin="10,0" Style="{DynamicResource SuccessPrimaryButton}"/>
        <Button Content="Warning" Style="{DynamicResource WarningDefaultButton}"/>
        <Button Content="Warning" Margin="10,0" Style="{DynamicResource WarningPrimaryButton}"/>
        <Button Content="Danger" Style="{DynamicResource DangerDefaultButton}"/>
        <Button Content="Danger" Margin="10,0" Style="{DynamicResource DangerPrimaryButton}"/>
    </WrapPanel>
~~~
