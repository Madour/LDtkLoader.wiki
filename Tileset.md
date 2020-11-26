### Struct : `ldtk::Tileset`

###### In file `LDtkLoader/Tileset.hpp`

A Tileset contains information about a texture used to draw tiles.

#

#### Properties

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
const unsigned int ldtk::Tileset::uid;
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
const ldtk::UIntPoint ldtk::Tileset::texture_size;
```
Size in pixels of the Texture.

---

##### tile_size
```c++
const unsigned int ldtk::Tileset::tile_size;
```
Size in pixels of a tile in the Tileset. Tiles are always square shaped.

---

##### spacing
```c++
const unsigned int ldtk::Tileset::spacing;
```
Spacing in pixels between tiles in the Tileset

---

##### padding
```c++
const unsigned int ldtk::Tileset::padding;
```
Padding in pixels to the first row and column of tiles in the Tileset.
