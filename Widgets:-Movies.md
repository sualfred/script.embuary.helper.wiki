## Get in progress movies
Example

`plugin://script.embuary.helper/?info=getinprogress&type=movie&tag=HDR`

**Explanation**
* type = required
* tag = optional, additional filter option to filter by library tag 

Returns in progress items.

## Get movies by random genre
Example

`plugin://script.embuary.helper/?info=getbygenre&unwatched=True&type=movie&tag=HDR`

**Explanation**
* type = required
* unwatched = optional (true or false)
* tag = optional, additional filter option to filter by library tag 

Returns suggestions based on a random genre of your library

## Get movie genres
Example

`plugin://script.embuary.helper/?info=getgenre&type=movie`

**Explanation**
* type = required

Returns all available genres. Each ListItem has 4 posters of each single genre stored as property:
ListItem.Property(poster.0),ListItem.Property(poster.1),ListItem.Property(poster.2),ListItem.Property(poster.3)

## Get directed by
Example

`plugin://script.embuary.helper/?info=getdirectedby&dbid=$INFO[ListItem.DBID]`

**Explanation**
* dbid= required

**Available item properties**
* ListItem.Property(searchstring) = Director

Returns a list of available movies that are directed by the same directors.