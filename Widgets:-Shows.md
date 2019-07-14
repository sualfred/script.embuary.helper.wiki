## Get in progress episodes
Example

`plugin://script.embuary.helper/?info=getinprogress&type=tvshow&tag=HDR`

**Explanation**
* type = required
* tag = optional, additional filter option to filter by library tag 

Returns in progress items.

## Get media by random genre
Example

`plugin://script.embuary.helper/?info=getbygenre&unwatched=True&type=tvshow&tag=HDR`

**Explanation**
* type = required
* unwatched = optional (true or false)
* tag = optional, additional filter option to filter by library tag 

Returns suggestions based on a random genre of your library

## Get seasons
Example 1

`plugin://script.embuary.helper/?info=getseasons&dbid=$INFO[ListItem.DBID]&allseasons=false`

Example 2

`plugin://script.embuary.helper/?info=getseasons&title=$INFO[ListItem.TVShowTitle]&allseasons=false`

**Explanation**
* dbid or title = one of them is required
* allseasons = false/true, to show or hide the "all seasons" item

Returns all available season of a TV show