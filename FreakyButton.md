The `FreakyButton` class is a custom button control designed for .NET Maui applications. It extends the functionality of the standard button control by providing additional customization options and visual enhancements.

      <freakyControls:FreakyButton
                Animation="FadeAndScale"
                BackgroundColor="{StaticResource Primary}"
                BorderColor="Black"
                BusyColor="White"
                HorizontalTextAlignment="Center"
                IconSize="30"
                LineBreakMode="CharacterWrap"
                Text="Edged icon trailing with fade and scale"
                TextColor="White"
                VerticalTextAlignment="Center">
                <freakyControls:FreakyButton.TrailingIcon>
                    <Image Source="calendar.png" />
                </freakyControls:FreakyButton.TrailingIcon>
      </freakyControls:FreakyButton>


## Overview

The `FreakyButton` class represents a custom button control that inherits from the `ContentView` class. It introduces additional properties and methods to customize the button's appearance and behavior.

## Properties

The `FreakyButton` class exposes several bindable properties that allow you to customize its behavior and appearance. Here are some of the important properties:

_**ActivityIndicatorSize**_: Gets or sets the size of the activity indicator that appears when the button is in the busy state.

_**Animation**_: Gets or sets the animation type to apply when the button is pressed.

_**AreIconsDistant**_: Gets or sets a value indicating whether the leading and trailing icons should be displayed with extra spacing.

_**BackgroundColor**_: Gets or sets the background color of the button.

_**BorderColor**_: Gets or sets the color of the button's border.

_**BorderWidth**_: Gets or sets the width of the button's border.

_**BusyColor**_: Gets or sets the color of the activity indicator when the button is in the busy state.

_**CharacterSpacing**_: Gets or sets the spacing between characters in the button's text.

_**Command**_: Gets or sets the command to execute when the button is clicked.

_**CommandParameter**_: Gets or sets the parameter to pass to the command when the button is clicked.

_**CornerRadius**_: Gets or sets the radius of the button's corners.

_**FontAttributes**_: Gets or sets the font attributes of the button's text.

_**FontAutoScalingEnabled**_: Gets or sets a value indicating whether the button's text should automatically scale based on its size.

_**FontFamily**_: Gets or sets the font family for the button's text.

_**FontSize**_: Gets or sets the font size of the button's text.

_**HorizontalTextAlignment**_: Gets or sets the horizontal alignment of the button's text.

_**IconSize**_: Gets or sets the size of the leading and trailing icons.

_**IsBusy**_: Gets or sets a value indicating whether the button is in the busy state.

_**IsEnabled**_: Gets or sets a value indicating whether the button is enabled.

_**LeadingIcon**_: Gets or sets the view to display as the leading icon of the button.

_**LineBreakMode**_: Gets or sets the line break mode for the button's text.

_**Padding**_: Gets or sets the padding around the button's content.

_**Spacing**_: Gets or sets the spacing between the button's elements.

_**Text**_: Gets or sets the text to display on the button.

_**TextColor**_: Gets or sets the color of the button's text.

**TextDecorations**: Gets or sets the text decorations for the button's text.

_**TextTransform**_: Gets or sets the text transformation for the button's text.

_**TextType**_: Gets or sets the type of the button's text.

_**TrailingIcon**_: Gets or sets the view to display as the trailing icon of the button.

_**VerticalTextAlignment**_: Gets or sets the vertical alignment of the button's text.

## Events

The FreakyButton class defines the following event:

_**Clicked**_: Occurs when the button is clicked or tapped.
