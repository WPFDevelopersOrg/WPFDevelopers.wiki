### Xaml
~~~xml
        <UniformGrid
            HorizontalAlignment="Center"
            VerticalAlignment="Center"
            Rows="1">
            <wd:NumericBox
                Width="100"
                Maximum="100"
                Minimum="0" />
            <wd:NumericBox
                Width="100"
                Margin="10,0"
                Maximum="1000"
                Minimum="100"
                UpDownButtonsWidth="0" />
            <wd:NumericBox Width="100" Precision="3" />
        </UniformGrid>
~~~