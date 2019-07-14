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

## Get suggestions based on watched content
Example

`plugin://script.embuary.helper/?info=getsimilar&tag=HDR`

**Explanation**
* tag = optional, additional filter option to filter by library tag 

**Available item properties**
* ListItem.Property(searchstring) = Item that was used for the query

Picks up to 2 random genres of the item and returns similar items of your library.