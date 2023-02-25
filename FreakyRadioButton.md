FreakyRadioButton is a Skia-based custom control in MAUI. It inherits from the RadioButton control and adds some additional properties and events.

Properties:
BorderColor (Color): Gets or sets the border color of the radio button.
BorderWidth (double): Gets or sets the width of the border of the radio button.
CheckedImageSource (ImageSource): Gets or sets the image source for the checked state of the radio button.
UnCheckedImageSource (ImageSource): Gets or sets the image source for the unchecked state of the radio button.
Events:
CheckedChanged: Event that is raised when the checked state of the radio button changes.
Methods:
None.

The FreakyRadioGroup class is a custom radio button group that extends the standard StackLayout class in MAUI. It allows for the creation of a group of radio buttons that are mutually exclusive, meaning that only one radio button in the group can be selected at a time. The FreakyRadioGroup class also exposes a SelectedIndex property that can be used to set the default selected radio button in the group.

Properties
SelectedIndex (int) - Gets or sets the index of the currently selected radio button in the group. The index is zero-based and corresponds to the order in which the radio buttons were added to the group. Setting this property will automatically select the corresponding radio button and deselect any previously selected radio button in the group.