[Thank you @CAHbKA-IV for this fix](https://github.com/MatterHackers/MatterControl/issues/4682#issuecomment-782700889) 

This should fix the "X11 Error: BadMatch" error with some Linux users get with MatterContorl 

* Find MatterContorl's appsettings.json file, typically /usr/lib/mattercontrol/appsettings.json
* Open in appsettings.json in your favorite text editor. 
* Change Color and Depth parameters to "24"

should look like this to fix the X11 bad match:

      "Color": 24,

      "Depth": 24,
   