## The background service
This script is running different tasks to communicate to functions on events or give features to the Embuary skin.
Some of this things are might be useful to be used on other skins as well.

## Restarting the service
Some features, like the background blurring daemon, require a service restart after they were enabled.
This can easily be done by calling:

`RunScript(script.embuary.helper,action=restartservice)`

## Global random background images
The script is calling the database to get a random set of 20 movie and 20 TV show fanarts in a interval of 10 minutes.
The background image is going to be stored in a window property.

`$INFO[Window(home).Property(EmbuaryBackground)]`

Note: This property will be refreshed with another random image of the collected set after 30s.

## Auto playlist clearing
Kodi has a stupid bug with dynmaic containers. All widgets, or PlayMedia commands, are using the music playlist no matter if the item that is going to be played is a music or video item. It's a corner case issue, but if skinners are having troubles to open the correct playlist window because this can lead into a filled music and video playlist. That means we have no option to check what is the correct and currently used one.

The background service offers the option to get rid of this issue by clearing the old existing playlist by listening to the playlist.onadd event. This "helper" is disabled by default and has to be enabled.

`<onload condition="!Skin.HasSetting(ClearPlaylist)">Skin.ToggleSetting(ClearPlaylist)</onload>`

