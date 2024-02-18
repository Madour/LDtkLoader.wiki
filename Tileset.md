## Struct : `ldtk::Tileset`

###### In file `LDtkLoader/Tileset.hpp`

A Tileset contains information about a texture used to draw tiles.

#

* [Properties](#Properties)
* [Methods](#Methods)

#

### Properties

- `ldtk::Tileset::`
  - [`name`](#name)
  - [`uid`](#uid)
  - [`path`](#path)
  - [`texture_size`](#texture_size)
  - [`tile_size`](#tile_size)
  - [`spacing`](#spacing)
  - [`padding`](#padding)

---

##### name
```c++
const std::string ldtk::Tileset::name;
```
Name of the Tileset.

---

##### uid
```c++
const int ldtk::Tileset::uid;
```
Unique identifier of the Tileset.

---

##### path
```c++
const std::string ldtk::Tileset::path;
```
Relative path to the image file.

---

##### texture_size
```c++
const ldtk::IntPoint ldtk::Tileset::texture_size;
```
Size in pixels of the Texture.

---

##### tile_size
```c++
const int ldtk::Tileset::tile_size;
```
Size in pixels of a tile in the Tileset. Tiles are always square shaped.

---

##### spacing
```c++
const int ldtk::Tileset::spacing;
```
Spacing in pixels between tiles in the Tileset

---

##### padding
```c++
const int ldtk::Tileset::padding;
```
Padding in pixels to the first row and column of tiles in the Tileset.

#

### Methods

- `ldtk::Tileset::`
  - [`getTileTexturePos`](#getTileTexturePos)
  - [`getTileCustomData`](#getTileCustomData)
  - [`hasTagsEnum`](#hasTagsEnum)
  - [`getTagsEnum`](#getTagsEnum)
  - [`getTilesWithTagEnum`](#getTilesWithTagEnum)

---

##### getTileTexturePos
```c++
ldtk::Tileset::getTileTexturePos(int tile_id) const -> ldtk::IntPoint;
```
Returns the texture coordinates of the tile ID.

---

##### getTileCustomData
```c++
ldtk::Tileset::getTileCustomData(int tile_id) const -> const std::string&;
```
Returns the custom data of the tile ID.

---

##### hasTagsEnum
```c++
ldtk::Tileset::hasTagsEnum() const -> bool;
```
Returns true if the Tileset has enum tags associated to tiles, false otherwise.

---

##### getTagsEnum
```c++
ldtk::Tileset::getTagsEnum() const -> const Enum&;
```
Returns the Enum type used by this Tileset's tags.

---

##### getTilesWithTagEnum
```c++
ldtk::Tileset::getTilesWithTagEnum(const ldtk::EnumValue& enumvalue) const -> const std::vector<int>&;
```
Get a vector of all tiles ID tagged with a given EnumValue.

Throws and exception if the enumvalue argument does not have the right Enum type.

---