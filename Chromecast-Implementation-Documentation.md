This page will be used to document the different aspects of how the Chromecast Device works and what is needed to create an implementation
### App List
In older versions of the Chromecast firmware, the applist was obtained from: 

https://clients3.google.com/cast/chromecast/device/config

However, the applist in current Chromecasts is obtained from here instead:

https://clients3.google.com/cast/chromecast/device/baseconfig

Individual app configurations are obtained from this url:

https://clients3.google.com/cast/chromecast/device/app?a={appid}

Where `{appid}` is the id of the app

Each of these requests return JSON with `")]}'\n"` prepended to it.