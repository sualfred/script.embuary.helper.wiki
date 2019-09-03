## Get in progress media
Example

`plugin://script.embuary.helper/?info=getinprogress&tag=HDR`

**Explanation**
* tag = optional, additional filter option to filter by library tag 

Returns a mix of in progress movies and shows.

## Get media by random genre
Example

`plugin://script.embuary.helper/?info=getbygenre&unwatched=True&tag=HDR`

**Explanation**
* unwatched = optional (true or false)
* tag = optional, additional filter option to filter by library tag 

Returns movie and show suggestions based on a random genre of your library

## Get more items of actor
Movies based on a random actor of DBID item

`plugin://script.embuary.helper/?info=getitemsbyactor&type=tvshow&dbid=$INFO[ListItem.DBID]&content=movie`

Movies and TV shows based on a random actor of DBID item

`plugin://script.embuary.helper/?info=getitemsbyactor&type=tvshow&dbid=$INFO[ListItem.DBID]`

**Explanation**
* dbid = required
* type = required
* content = optional (tvshow or movie)

Movies and TV shows based on a random actor of DBID item

`plugin://script.embuary.helper/?info=getitemsbyactor&label=tvshow&dbid=$INFO[ListItem.DBID]&content=movie`

**Explanation**
* dbid = required
* type = required

**Available item properties**
* ListItem.Property(searchstring) = Actor

Picks a random person from the first 4 actor values of the library item (mostly the main cast) and returns other movies with this actor.
