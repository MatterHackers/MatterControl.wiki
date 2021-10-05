[Thank you @CAHbKA-IV for this fix](https://github.com/MatterHackers/MatterControl/issues/4682#issuecomment-782700889) 

This should fix the "X11 Error: BadMatch" error with some Linux users get with MatterContorl 

* Find MatterContorl's appsettings.json file, typically /usr/lib/mattercontrol/appsettings.json
* Open in appsettings.json in your favorite text editor. 
* Change Color and Depth parameters to "24"

appsettings.json should look like this to fix the X11 bad match:
{
  "Agg": {
    "GraphicsMode": {
      "Color": 24,
      "Depth": 24,
      "FSAASamples": 8 
    },
    "ProviderTypes": {
      "DialogProvider": "MatterHackers.Agg.Platform.GtkFileDialogProvider, PlatformGtk"
    }
  },
  "MatterControl": {
    "Slicer": {
      "Debug": false
    }
  }
}