This page will be used to document the different aspects of how the Chromecast Device works and what is needed to create an implementation
### Discovery
Two protocols are implemented on Chromecast to support discovery, the first is an implementation of the [http://www.dial-multiscreen.org/](DIAL Protocol over SSDP). This is the primary system used for the old v1 of Google Cast SDK. The second protocol implemented is an [http://www.multicastdns.org/](mDNS) server. This is the primary way of discovering a Chromecast that supports the v2 API.

### Obtaining Receiver App List
In older versions of the Chromecast firmware, the applist was obtained from: 

https://clients3.google.com/cast/chromecast/device/config

However, the applist in current Chromecasts is obtained from here instead:

https://clients3.google.com/cast/chromecast/device/baseconfig

These two URLs will output JSON in the format of the [App List](#wiki-app-list-format)

Individual app configurations are obtained from this url:

https://clients3.google.com/cast/chromecast/device/app?a={appid}

Where `{appid}` is the id of the app, and the output of this is JSON in the format of a [receiver app defintion](#wiki-receiver-app-definition).

Each of these requests return JSON with `")]}'\n"` prepended to it.

### App List Format
An app list is given in the following JSON format:

    { 
    "applications":<array of reciever apps>, 
    "enabled_app_ids": <array of receiver app ids>, 
    "configuration": <object detailing additional configuration details> 
    }

`applications` is an array of [receiver app defintions](#wiki-receiver-app-definition). `enabled_app_ids` is an array of strings, each one is an app id that should be visible and can have its [receiver app defintion](#wiki-receiver-app-definition) loaded on demand. The `configuration` field so far has always been this:

    {
    "idle_screen_app":<app id>
    }

Where `idle_screen_app` is the app ID of the default app to show when no other app is loaded. So far this has always been: `00000000-0000-0000-0000-000000000000`

### Receiver App Definition
The receiver app definition has many optional fields and the meaning of all of them is not yet known, and some may no longer used:

    {
    "use_channel":<boolean>
    "allow_empty_post_data":<boolean>
    "app_id":<string>
    "url":<url-string>
    "dial_enabled":<boolean>
    "allow_restart":<boolean>
    "dial_info":<string>
    "command_line":<string>
    "uses_ipc":<boolean>
    "display_name":<string>
    }

The `app_id` field is required for all chromecast apps. Each app must also either have `url` or `command_line` and `dial_info`. `url` is the URL to load in the browser to run the app, and `command_line` is a command that is executed to run the app if it is a separate executable. The only known receiver app to used `command_line` is the Netflix app. All receiver apps made after the initial release of the Google Cast SDK.

A special url is used for the homescreen and it starts with `chrome://home` this is used to load the homescreen app, it used to load a specified URL but it is now hardcoded to be:

https://clients3.google.com/cast/chromecast/home/v/c9541b08