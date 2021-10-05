[Thank you @CAHbKA-IV for this fix](https://github.com/MatterHackers/MatterControl/issues/4682#issuecomment-782700889) 

This should fix the "X11 Error: BadMatch" error with some Linux users get with MatterContorl 

* Find MatterContorl's appsettings.json file, typically /usr/lib/mattercontrol/appsettings.json
* Open in appsettings.json in your favorite text editor. 
* Change Color and Depth parameters to "24"

![Original appsettings.json file]((https://lh3.googleusercontent.com/ZGgSBySyngNrxq_nL1ooWEmX4us1t20qVO6TAFGkKQ8ATSURXf5V11-fY07cWvLz49UwxBqp9N96P8ga8JsPRwarGVbhkEVjJQh5m1w))


![Fixed appsettings.json file]((https://lh3.googleusercontent.com/pGKIaZWRERHB5D8SuYTdlNaUbXdE86Lyji8v-80bAgtFFT1eAxRiRPgYN6GH76jyEXrsagT6_-T4j10Xk4VDR2LNec_srg6mzoBVJQ))