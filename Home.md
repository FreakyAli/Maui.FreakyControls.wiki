## Introduction

Welcome to the Wiki of Freaky Controls for Maui.

These are some Powerful controls usually based on existing Maui controls that have some extra functionalities.

Since Maui is still not very stable and quite new most of our controls might be very useful to your development.

Ok, Let's Go!!

## Installation

Add the [NuGet](https://www.nuget.org/packages/FreakyControls) package or 

Run the following command to add NuGet to your .Net MAUI app:

      Install-Package FreakyControls -Version xx.xx.xx

Adding FreakyControlsHandlers to your MAUI app:

Add the following using statement and then Init the handlers in your MauiProgram: 

      using MAUI.FreakyControls.Extensions;
      
And then in your MauiProgram which would be something like below :       
      
      namespace Something;
      
      public static class MauiProgram
      {     
      var builder = MauiApp.CreateBuilder();
		  builder
			.UseMauiApp<App>()
      .ConfigureMauiHandlers(handlers =>
      {
          handlers.AddFreakyHandlers(); // To Init your freaky handlers for Entry and Editor
      });
                  // This line is needed for the following issue: https://github.com/mono/SkiaSharp/issues/1979
		  builder.InitSkiaSharp(); // Use this if you want to use FreakySvgImageView 
		  return builder.Build();
      }   
      
Now you can use the controls in your app.


### NOTE: For now all the pickers only have the Image Viewport API and hence the Entry documentation covers that and for now they don't have their separate documentation.
