# FreakyPinCodeControl

The `FreakyPinCodeControl` is a customizable and highly flexible pin code entry control for .NET MAUI applications. It allows users to input PIN codes with various customization options and provides event handling for code completion.

## Properties

### `CodeValue`

- **Type:** `string`
- **Default Value:** `string.Empty`
- **Description:** Gets or sets the PIN code value entered by the user. This property supports two-way data binding.

### `CodeLength`

- **Type:** `int`
- **Default Value:** `CodeView.DefaultCodeLength`
- **Description:** Gets or sets the length of the PIN code. This property determines the number of input fields or items displayed.

### `CodeInputType`

- **Type:** `KeyboardType`
- **Default Value:** `KeyboardType.Numeric`
- **Description:** Gets or sets the keyboard input type for the PIN code. It controls the type of keyboard displayed when entering the code.

### `CodeEntryCompletedCommand`

- **Type:** `ICommand`
- **Description:** Gets or sets the command that is executed when the PIN code entry is completed.

### `IsPassword`

- **Type:** `bool`
- **Default Value:** `true`
- **Description:** Gets or sets whether the PIN code is treated as a password input (hidden characters).

### `Color`

- **Type:** `Color`
- **Default Value:** `Colors.Black`
- **Description:** Gets or sets the color used for the PIN code entry items.

### `ItemSpacing`

- **Type:** `double`
- **Default Value:** `CodeView.DefaultItemSpacing`
- **Description:** Gets or sets the spacing between the PIN code entry items.

### `ItemSize`

- **Type:** `double`
- **Default Value:** `CodeView.DefaultItemSize`
- **Description:** Gets or sets the size of each PIN code entry item.

### `ItemShape`

- **Type:** `ItemShape`
- **Default Value:** `ItemShape.Circle`
- **Description:** Gets or sets the shape of the PIN code entry items, such as circular or square.

### `ItemFocusColor`

- **Type:** `Color`
- **Default Value:** `Colors.Black`
- **Description:** Gets or sets the color of the PIN code entry items when they are in focus.

### `ItemFocusAnimation`

- **Type:** `FocusAnimation`
- **Default Value:** `default(FocusAnimation)`
- **Description:** Gets or sets the animation style for the PIN code entry items when they receive focus.

### `ItemBorderColor`

- **Type:** `Color`
- **Default Value:** `Colors.Black`
- **Description:** Gets or sets the border color of the PIN code entry items.

### `ItemBackgroundColor`

- **Type:** `Color`
- **Default Value:** `default(Color)`
- **Description:** Gets or sets the background color of the PIN code entry items.

### `ItemBorderWidth`

- **Type:** `double`
- **Default Value:** `5.0`
- **Description:** Gets or sets the border width of the PIN code entry items.

### `FontSize`

- **Type:** `double`
- **Default Value:** `FreakyCodeView.FontSizeProperty.DefaultValue`
- **Description:** Gets or sets the font size for the PIN code entry items.

### `FontFamily`

- **Type:** `string`
- **Description:** Gets or sets the font family for the PIN code entry items.

### `BackspaceButtonSource`

- **Type:** `ImageSource`
- **Default Value:** `default(ImageSource)`
- **Description:** Gets or sets the image source for the backspace button used to delete a character in the PIN code.

### `KeyboardBackgroundColor`

- **Type:** `Color`
- **Default Value:** `Colors.White`
- **Description:** Gets or sets the background color of the virtual keyboard used for input.

### `CancelBackgroundColor`

- **Type:** `Color`
- **Default Value:** `Colors.White`
- **Description:** Gets or sets the background color of the cancel button (if applicable).

### `BackspaceBackgroundColor`

- **Type:** `Color`
- **Default Value:** `Colors.White`
- **Description:** Gets or sets the background color of the backspace button.

### `KeyboardTextColor`

- **Type:** `Color`
- **Default Value:** `Colors.Black`
- **Description:** Gets or sets the text color of the virtual keyboard buttons.

### `KeyboardButtonSizeRequest`

- **Type:** `double`
- **Default Value:** `100.0`
- **Description:** Gets or sets the size of the virtual keyboard buttons.

### `KeyboardButtonCornerRadius`

- **Type:** `int`
- **Default Value:** `10`
- **Description:** Gets or sets the corner radius of the virtual keyboard buttons.

### `CancelButtonPadding`

- **Type:** `Thickness`
- **Default Value:** `new Thickness(20)`
- **Description:** Gets or sets the padding for the cancel button (if applicable).

## Events

### `CodeEntryCompleted`

- **Description:** Occurs when the PIN code entry is completed. The event handler can be used to perform actions when the user has finished entering the PIN code.

## Remarks

- The `FreakyPinCodeControl` provides a highly customizable PIN code entry experience, allowing you to configure various aspects such as appearance, behavior, and event handling.

- You can specify the number of code digits, and input type, and customize the appearance of the code entry items.

- The control also supports events, such as `CodeEntryCompleted`, which is triggered when the user completes the code entry.

- Customize the appearance of the virtual keyboard and buttons with properties like `KeyboardBackgroundColor`, `KeyboardButtonSizeRequest`, and more.

- Use event handlers like `Keyboard_Clicked` to update the code value when virtual keyboard buttons are pressed.

- The `CancelButtonPadding` property defines the padding for the cancel button (if used), providing additional customization.

## Example

```csharp
// Create a FreakyPinCodeControl instance
var pinCodeControl = new FreakyPinCodeControl
{
    CodeLength = 4,
    CodeInputType = KeyboardType.Numeric,
    CodeEntryCompletedCommand = new Command(() => HandleCodeEntryCompleted()),
    BackspaceButtonSource = ImageSource.FromFile("backspace.png"),
    // Customize other properties as needed
};

// Handle the CodeEntryCompleted event
pinCodeControl.CodeEntryCompleted += (sender, e) =>
{
    var enteredCode = e.Code;
    // Handle the completed PIN code entry
};

// Add pinCodeControl to your MAUI layout
