# Widgets
## Important
All movie, TV show and episode listings have special properties available:
* ListItem.Property(Genre.%i)
* ListItem.Property(Studio.%i)
* ListItem.Property(Country.%i)
* ListItem.Property(Director.%i)
* ListItem.Property(Writer.%i)

%i = 0, 1, 2 , 3, etc.

## Get item details by DBID
Example
`plugin://script.embuary.helper/?info=bydbid&dbid=$INFO[ListItem.DBID]&type=$INFO[ListItem.DBType]`

Returns a list with only 1 item (the current focused one). Used for skin hacks to easily get the properties from above via a hidden list container.

## Parse own JSON calls to the script
Example
`plugin://script.embuary.helper/?info=byargs&filter_args={}&sort_args={}&limit=10&tag=HDR`

**Explanation**
* {} = as to be encoded (https://www.urlencoder.org/)
* filter_args = required
* sort_args = optional
* limit = optional
* tag = optional, additional filter option to filter by library tag 

Parse own JSON calls to return a listing.

## Get seasons
Example 1
`plugin://script.embuary.helper/?info=getseasons&dbid=$INFO[ListItem.DBID]&allseasons=false`

Example 2
`plugin://script.embuary.helper/?info=getseasons&title=$INFO[ListItem.TVShowTitle]&allseasons=false`

**Explanation**
* dbid or title = one of them is required
* allseasons = false/true, to show or hide the "all seasons" item

Returns a list with only 1 item (the current focused one). Used for skin hacks to easily get the properties from above via a hidden list container.