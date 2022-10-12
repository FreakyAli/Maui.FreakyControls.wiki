A signature view inspired by https://github.com/xamarin/SignaturePad

SignatureView makes capturing, saving, exporting, and displaying signatures extremely simple on .net Maui.

## FreakySignatureCanvasView:

**Properties:**

- _**IsBlank:**_ Of type bool, gets if the Signature View is blank.

- _**StrokeWidth:**_ Of type float, gets and sets the Width of the Signature Strokes.

- _**StrokeColor:**_ Of type Color, gets and sets the Color of the Signature Strokes.

- _**Points:**_ Of type IEnumerable<Maui.Graphics.Point>, gets and sets the Points of your Signature Strokes.

- _**Strokes:**_ Of type IEnumerable<IEnumerable<Maui.Graphics.Point>>, gets and sets the Strokes drawn on your SignatureView.

- _**ClearedCommand:**_ Of type ICommand, defines the command that will be invoked when you Invoke the Clear method to clear the SignatureView.

- _**StrokeCompletedCommand:**_ Of type ICommand, defines the command that will be invoked when a Stroke is completed on your SignatureView. 

**Methods:**

- _**GetImageStreamAsync:**_ Gets the Image of your Current SignatureView as a Stream, There are multiple overrides of this method that can be found, The only mandatory field that you need to provide is `SignatureImageFormat` the options are Png or Jpeg. Other options are as follows:
    1. shouldCrop: If the extra parts of the SignatureView get cropped out of the image, default if true.
    2. keepAspectRatio: Maintain the AspectRatio as shown on the Screen, default is true.
    3. size: Specifies the Size of the Image that will be sized accordingly.
    4. scale: Specifies the Scale of the Image that will be scaled accordingly.
    5. strokeColor: If you want to specify a different Stroke Color for your captured Image. (This will override the Color you have set in your SignatureView control).
    6. fillColor: If you want to specify a different Background Color for your captured Image. (This will override the Color you have set in your SignatureView control).
    7. settings: If you want to specify all the above-mentioned arguments then this is the class for you, Create a new object of the following class and you can use all the above-mentioned arguments.

- _**Clear:**_ Clear all the drawn strokes on the current SignatureView.


**Events:**

- Cleared: An event which is triggered when your call to Clear() has now cleared your SignatureView.

- ClearRequested: An event which is triggered when you call Clear() on your SignatureView.

- StrokeCompleted: An event which is triggered when a stroke is completed on your SignatureView.

- ImageStreamRequested: An event which is triggered when you request an Image through GetImageStreamAsync.

- IsBlankRequested: An event which is triggered when you request to check the IsBlank property.

- PointsRequested: An event which is triggered when you request the Points of your SignatureView.

- PointsSpecified: An event which is triggered when you specify the Points of your SignatureView.

- StrokesRequested: An event which is triggered when you request the Strokes of your SignatureView. 

- StrokesSpecified: An event which is triggered when you specify the Strokes of your SignatureView.

