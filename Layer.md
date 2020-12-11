### Class : `ldtk::Layer`

###### In file `LDtkLoader/Layer.hpp`

A Layer is a part of a Level and can contain Tiles or Entities.

#

#### Properties

- `ldtk::Layer::`
    - [`level`](#level)

---

#### level
```c++
const ldtk::Level* ldtk::Layer::level;
```
Pointer to the Level object that contains the Layer.

#

#### Methods

- `ldtk::Level::`
    - [`getType`](#getType)
    - [`getName`](#getName)
    - [`getCellSize`](#getCellSize)
    - [`getGridSize`](#getGridSize)
    - [`getOffset`](#getOffset)
    - [`setOffset`](#setOffset)
    - [`getOpacity`](#getOpacity)
    - [`setOpacity`](#setOpacity)
    - [`hasTileset`](#hasTileset)
    - [`getTileset`](#getTileset)
    - [`allTiles`](#allTiles)
    - [`getTile`](#getTile)
    - [`hasEntity`](#hasEntity)
    - [`getEntities`](#getEntities)

---

##### getType
```c++
ldtk::Layer::getType() const -> const ldtk::LayerType&;
```
Returns the type of the Layer (IntGrid, Entities, Tiles or AutoLayer).

---

##### getName
```c++
ldtk::Layer::getName() const -> const std::string&;
```
Returns the name of the Layer.

---

##### getCellSize
```c++
ldtk::Layer::getCellSize() const -> unsigned int;
```
Returns the size of grid cells (cell_size x cell_size) 

---

##### getGridSize
```c++
ldtk::Layer::getGridSize() const -> const ldtk::UIntPoint&;
```
Returns the size of the grid in cells (not in pixels).

---

##### getOffset
```c++
ldtk::Layer::getOffset() const -> const lstk::IntPoint&;
```
Returns Layer position offset in pixels.

---

##### setOffset
```c++
ldtk::Layer::setOffset(const lstk::IntPoint& offset) const;
```
Set the offset position of the Layer.

---

##### getOpacity
```c++
ldtk::Layer::getOpacity() const -> float;
```
Returns Layer opacity.

---

##### setOpacity
```c++
ldtk::Layer::setOpacity(float opacity) const;
```
Set the opacity of the Layer.

---

##### hasTileset
```c++
ldtk::Layer::hasTileset() const -> bool;
```
Returns `true` if the Layer has a Tileset, `false` otherwise.

---

##### getTileset
```c++
ldtk::Layer::getTileset() const -> const ldtk::Tileset&;
```
Returns the Tileset used by the Layer. Throws an `invalid_argument` exception if Layer does not have a Tileset.

---

##### allTiles
```c++
ldtk::Layer::allTiles() const -> const std::vector<ldtk::Tile>&;
```
Returns a vector containing all the Tiles in the Layer, ordered by their coordId.

---

##### getTile
```c++
ldtk::Layer::getTile(unsigned int x, unsigned int y) const -> const Tile&;
```
Returns the Tile located at (x, y) grid position. Throws an `invalid_argument` exception if Tile does not exist.

---

##### hasEntity
```c++
ldtk::Layer::hasEntity(const std::string& name) const -> bool;
```
Returns `true` if Layer has an Entity named `<name>`; returns `false` otherwise. 

---

##### getEntities
```c++
ldtk::Layer::getEntities(const std::string& name) const -> const std::vector<Entity>&;
```
Returns a vector containing all the Entities named `<name>`.

---