## Get in progress episodes
Example

`plugin://script.embuary.helper/?info=getinprogress&type=tvshow&tag=HDR`

**Explanation**
* type = required
* tag = optional, additional filter option to filter by library tag 

Returns in progress items.

## Get next up episode
Example

`plugin://script.embuary.helper/?info=getnextup&tag=HDR`

**Explanation**
* tag = optional, additional filter option to filter by library tag 

Returns a listing with the first unwatched or in progress episode of watched TV shows.

## Get media by random genre
Example

`plugin://script.embuary.helper/?info=getbygenre&unwatched=True&type=tvshow&tag=HDR`

**Explanation**
* type = required
* unwatched = optional (true or false)
* tag = optional, additional filter option to filter by library tag 

Returns suggestions based on a random genre of your library

## Get seasons of TV show
Example 1

`plugin://script.embuary.helper/?info=getseasons&dbid=$INFO[ListItem.DBID]&allseasons=false`

Example 2

`plugin://script.embuary.helper/?info=getseasons&title=$INFO[ListItem.TVShowTitle]&allseasons=false`

**Explanation**
* dbid or title = one of them is required
* allseasons = false/true, to show or hide the "all seasons" item

Returns all available season of a TV show

## Get episodes of season
Example 1

`plugin://script.embuary.helper/?info=getseasonepisodes&dbid=$INFO[ListItem.DBID]&season=$INFO[ListItem.Season]`

Example 2

`plugin://script.embuary.helper/?info=getseasonepisodes&title='$ESCINFO[ListItem.TvShowTitle]'&season=$INFO[ListItem.Season]`

**Explanation**
* dbid or title = one of them is required
* season= required

Returns all available episodes of a season.