### In file `LDtkLoader/Tileset.hpp`

# Struct : `ldtk::Tileset`

A Tileset contains information about a texture used to draw tiles.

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
Name of the Tileset.

<p align=right><a href=#Fields>&#x1F51D;</a></p>

### uid
```c++
const int ldtk::Tileset::uid
```
Unique identifier of the Tileset.

<p align=right><a href=#Fields>&#x1F51D;</a></p>

### path
```c++
const std::string ldtk::Tileset::path
```
Relative path to the image file.

<p align=right><a href=#Fields>&#x1F51D;</a></p>

### texture_size
```c++
const ldtk::IntPoint ldtk::Tileset::texture_size
```
Size in pixels of the Texture.

<p align=right><a href=#Fields>&#x1F51D;</a></p>

### tile_size
```c++
const int ldtk::Tileset::tile_size
```
Size in pixels of a tile in the Tileset. Tiles are always square shaped.

<p align=right><a href=#Fields>&#x1F51D;</a></p>

### spacing
```c++
const int ldtk::Tileset::spacing
```
Spacing in pixels between tiles in the Tileset

<p align=right><a href=#Fields>&#x1F51D;</a></p>

### padding
```c++
const int ldtk::Tileset::padding
```
Padding in pixels to the first row and column of tiles in the Tileset.

<p align=right><a href=#Fields>&#x1F51D;</a></p>

### Methods

- [`getTileTexturePos`](#getTileTexturePos)
- [`getTileCustomData`](#getTileCustomData)
- [`getTileEnumTags`](#getTileEnumTags)
- [`hasTag`](#hasTag)
- [`getTags`](#getTags)
- [`hasEnumTags`](#hasEnumTags)
- [`getEnumTagsEnum`](#getEnumTagsEnum)
- [`getTilesByEnumTag`](#getTilesByEnumTag)

### getTileTexturePos
```c++
ldtk::Tileset::getTileTexturePos(int tile_id) const -> ldtk::IntPoint
```
Returns the texture coordinates of the tile ID.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getTileCustomData
```c++
ldtk::Tileset::getTileCustomData(int tile_id) const -> const std::string&
```
Returns the custom data of the tile ID.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getTileEnumTags
```c++
ldtk::Tileset::getTileEnumTags(int tile_id) const -> const std::vector<std::reference_wrapper<const EnumValue>>&

```
Returns a vector containing the EnumTags associated with the tile ID.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### hasTag

```c++
ldtk::Enum::hasTag(const std::string&) const -> bool
```
Returns true if the Enum has the given tag, returns false otherwise.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getTags
```c++
ldtk::Enum::getTags() const -> const std::vector<std::string>&
```
Returns a vector containing all tags of the Enum.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### hasEnumTags
```c++
ldtk::Tileset::hasEnumTags() const -> bool
```
Returns true if the Tileset has enum tags associated to tiles, false otherwise.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getEnumTagsEnum
```c++
ldtk::Tileset::getEnumTagsEnum() const -> const Enum&
```
Returns the Enum type used by this Tileset's tags.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getTilesByEnumTag
```c++
ldtk::Tileset::getTilesByEnumTag(const ldtk::EnumValue& enumvalue) const -> const std::vector<int>&
```
Get a vector of all tiles ID tagged with a given EnumValue.

Throws and exception if the enumvalue argument does not have the right Enum type.

<p align=right><a href=#Methods>&#x1F51D;</a></p>
