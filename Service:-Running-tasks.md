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

**Note:** This property will be refreshed with another random image of the collected set after 30s.

## Simple focus monitor
Some skinners may want splitted ListItem values to use them for resource addons. The service has implemented a simple focus monitor to get this job done for you, but it's disabled by default (expensive and slow).

**Enable the focus monitor** (service restart required)

`<onload condition="!Skin.HasSetting(FocusMonitor)">Skin.ToggleSetting(FocusMonitor)</onload>`

**Following info labels are supported:**

* ListItem.Genre
* ListItem.Studio
* ListItem.Country
* ListItem.Director

**Example**

`$INFO[ListItem.Genre] = "Action / Crime / Drama"`

**Result**
* $INFO[Window(home).Property(Genre.0) = "Action"
* $INFO[Window(home).Property(Genre.1) = "Crime "
* $INFO[Window(home).Property(Genre.2) = "Drama"

## Auto playlist clearing
Kodi has a stupid bug with dynmaic containers. All widgets, or PlayMedia commands, are using the music playlist no matter if the item that is going to be played is a music or video item. It's a corner case issue, but skinners are having troubles to open the correct playlist window because this behaviour can lead into a filled music and video playlist. That means we have no option to check what is the correct and currently used one.

The background service offers the option to get rid of this issue by clearing the old existing playlist by listening to the playlist.onadd event. That means a existing video playlist is going to be cleared if a item is going to be added to the music playlist. 

This "helper" is disabled by default and has to be enabled.

**Enable the playlist monitor** (service restart required)

`<onload condition="!Skin.HasSetting(ClearPlaylist)">Skin.ToggleSetting(ClearPlaylist)</onload>`

## Kodi user profile and master lock issues
The Kodi profile system isn't in a good shape and never was. Since Kodi 18 it's even worse and it's possible that wrong content is displayed or the GUI is messed up completely (missing labels etc). 

As workaround the service monitors some login / master mode stuff to reload the skin to get rid of the most issues. This feature cannot be disabled.



