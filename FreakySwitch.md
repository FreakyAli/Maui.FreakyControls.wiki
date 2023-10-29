FreakySwitch is specifically an upgrade for Android to support the Material 3 switch design,

All you need to do for this to work is as follows: 

Make sure your Android theme inherits from a Material3 theme instead of the default Maui theme, you can do this by just using the Theme that you like or you can use our default theme that I have created so you don't have to do major rework for finding and fixing your theme, all you need to do is use our default theme


        [Activity(Theme = "@style/FreakyControls.MainTheme", MainLauncher = true, ConfigurationChanges = ConfigChanges.ScreenSize | 
        ConfigChanges.Orientation | ConfigChanges.UiMode | ConfigChanges.ScreenLayout | ConfigChanges.SmallestScreenSize | 
        ConfigChanges.Density)]
        public class MainActivity : FreakyMauiAppCompatActivity

Once done you can use this control whenever you like just like you do for the default Maui Switch.

All the supported API's remain the same, if you guys have any API suggestions feel free to raise a feature request.