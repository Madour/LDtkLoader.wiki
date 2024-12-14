### In file `LDtkLoader/Tileset.hpp`

# Class : `ldtk::Tileset`

A [[Tile|Tile#class--ldtkTile]]set contains information about a texture used to draw tiles.

* [Fields](#Fields)
* [Methods](#Methods)

## Fields

- [`name`](#name)
- [`uid`](#uid)
- [`path`](#path)
- [`texture_size`](#texture_size)
- [`tile_size`](#tile_size)
- [`spacing`](#spacing)
- [`padding`](#padding)

### name

```c++
const std::string ldtk::Tileset::name
```
Name of the [[Tile|Tile#class--ldtkTile]]set.

<p align=right><a href=#class--ldtkTileset>&#x1F51D;</a></p>

### uid

```c++
const int ldtk::Tileset::uid
```
Unique identifier of the [[Tile|Tile#class--ldtkTile]]set.

<p align=right><a href=#class--ldtkTileset>&#x1F51D;</a></p>

### path

```c++
const std::string ldtk::Tileset::path
```
Relative path to the [[Tile|Tile#class--ldtkTile]]set's texture image file.

<p align=right><a href=#class--ldtkTileset>&#x1F51D;</a></p>

### texture_size

```c++
const ldtk::IntPoint ldtk::Tileset::texture_size
```
Size in pixels of the [[Tile|Tile#class--ldtkTile]]set's texture.

<p align=right><a href=#class--ldtkTileset>&#x1F51D;</a></p>

### tile_size

```c++
const int ldtk::Tileset::tile_size
```
Size in pixels of a tile in the [[Tile|Tile#class--ldtkTile]]set. [[Tile|Tile#class--ldtkTile]]s are always square shaped.

<p align=right><a href=#class--ldtkTileset>&#x1F51D;</a></p>

### spacing

```c++
const int ldtk::Tileset::spacing
```
Spacing in pixels between tiles in the [[Tile|Tile#class--ldtkTile]]set.

<p align=right><a href=#class--ldtkTileset>&#x1F51D;</a></p>

### padding

```c++
const int ldtk::Tileset::padding
```
Padding in pixels to the first row and column of tiles in the [[Tile|Tile#class--ldtkTile]]set.

<p align=right><a href=#class--ldtkTileset>&#x1F51D;</a></p>

## Methods

- [`getTileIdAt`](#getTileIdAt)
- [`getTileTexturePos`](#getTileTexturePos)
- [`getTileCustomData`](#getTileCustomData)
- [`getTileEnumTags`](#getTileEnumTags)
- [`hasEnumTags`](#hasEnumTags)
- [`getEnumTagsEnum`](#getEnumTagsEnum)
- [`getTilesByEnumTag`](#getTilesByEnumTag)
- [`hasTag`](#hasTag)
- [`allTags`](#allTags)

### getTileIdAt

```c++
ldtk::Tileset::getTileIdAt(int pos_x, int pos_y) const -> int
```
Returns the tile id at the given position in pixels.

<p align=right><a href=#class--ldtkTileset>&#x1F51D;</a></p>

### getTileTexturePos

```c++
ldtk::Tileset::getTileTexturePos(int tile_id) const -> ldtk::IntPoint
```
Returns the texture coordinates of the [[Tile|Tile#class--ldtkTile]] ID.

<p align=right><a href=#class--ldtkTileset>&#x1F51D;</a></p>

### getTileCustomData

```c++
ldtk::Tileset::getTileCustomData(int tile_id) const -> const std::string&
```
Returns the custom data associated with the [[Tile|Tile#class--ldtkTile]] ID.

<p align=right><a href=#class--ldtkTileset>&#x1F51D;</a></p>

### getTileEnumTags

```c++
ldtk::Tileset::getTileEnumTags(int tile_id) const -> const std::vector<std::reference_wrapper<const EnumValue>>&
```
Returns a vector containing the EnumTags associated with the [[Tile|Tile#class--ldtkTile]] ID.

<p align=right><a href=#class--ldtkTileset>&#x1F51D;</a></p>

### hasEnumTags

```c++
ldtk::Tileset::hasEnumTags() const -> bool
```
Returns `true` if the [[Tile|Tile#class--ldtkTile]]set has enum tags associated to tiles, `false` otherwise.

<p align=right><a href=#class--ldtkTileset>&#x1F51D;</a></p>

### getEnumTagsEnum

```c++
ldtk::Tileset::getEnumTagsEnum() const -> const Enum&
```
Returns the [[Enum|Enum#struct--ldtkEnum]] type used by this [[Tile|Tile#class--ldtkTile]]set's EnumTags.

<p align=right><a href=#class--ldtkTileset>&#x1F51D;</a></p>

### getTilesByEnumTag

```c++
ldtk::Tileset::getTilesByEnumTag(const ldtk::EnumValue& enumvalue) const -> const std::vector<int>&
```
Get a vector of all tiles ID tagged with a given [[EnumValue|Enum#struct--ldtkEnumValue]].

Throws an `invalid_argument` exception if the [[EnumValue|Enum#struct--ldtkEnumValue]] argument does not have the right [[Enum|Enum#struct--ldtkEnum]] type.

<p align=right><a href=#class--ldtkTileset>&#x1F51D;</a></p>

### hasTag

> Inherited from [[TagsContainer|TagsContainer#class--ldtkTagsContainer]]

```c++
ldtk::Tileset::hasTag(const std::string&) const -> bool
```
Returns `true` if the [[Tile|Tile#class--ldtkTile]]set contains the given tag, returns `false` otherwise.

<p align=right><a href=#class--ldtkTileset>&#x1F51D;</a></p>

### allTags

> Inherited from [[TagsContainer|TagsContainer#class--ldtkTagsContainer]]

```c++
ldtk::Tileset::allTags() const -> const std::vector<std::string>&
```
Returns a vector containing all the tags in the [[Tile|Tile#class--ldtkTile]]set.

<p align=right><a href=#class--ldtkTileset>&#x1F51D;</a></p>
