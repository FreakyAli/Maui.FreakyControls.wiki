A Freaky Checkbox that uses SkiaSharp to display checkboxes and a ContentView as a View Holder. 

       <freakyControls:FreakyCheckbox
            OutlineColor="{StaticResource Primary}"
            FillColor="{StaticResource Primary}"
            CheckColor="White"
            HasCheckAnimation="True"
            CheckedChanged="FreakyCheckbox_CheckedChanged"
            Design="Unified"
            Shape="Circle" />

_**Design**_: An enum which let's you choose whether you would like to have a `native` checkbox design or a `unified` one. If you select `native` then it automatically decides the `Shape` of the Checkbox based on your platform.

_**Design**_: An enum which lets you decide if you want a rectangular or a circular checkbox.

_**OutlineColor**_: The outline color of your Checkbox. The default is `Black`.

_**FillColor**_: The color you want your Checkbox to fill with. The default is `Black`.

_**CheckColor**_: The color for your checkbox's check. The default is `White`.

_**HasCheckAnimation**_: Check animation annoys you? It's okay you can turn it off here! The default is set to `true`.

_**IsChecked**_: default is set to false, Changing this property changes the checked state of the checkbox.

_**CheckedChangedCommand**_: An `ICommand` you can use to subscribe to the Check changed event from your ViewModel. It also sends the current state of the CheckBox as a `CommandParameter`

_**CheckedChanged**_: An event that is raised when the check state for your checkbox changes.