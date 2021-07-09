## Class : `ldtk::Layer`

###### In file `LDtkLoader/Layer.hpp`

A Layer is a part of a Level and can contain Tiles or Entities.

#

### Properties

- `ldtk::Layer::`
    - [`level`](#level)

---

#### level
```c++
const ldtk::Level* ldtk::Layer::level;
```
Pointer to the Level object that contains the Layer.

#

### Methods

- `ldtk::Layer::`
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
    - [`getIntGridValue`](#getIntGridValue)
    - [`hasEntity`](#hasEntity)
    - [`allEntities`](#allEntities)
    - [`getEntitiesByName`](#getEntitiesByName)
    - [`getEntitiesByTag`](#getEntitiesByTag)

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
ldtk::Layer::getCellSize() const -> int;
```
Returns the size of grid cells (cell_size x cell_size) 

---

##### getGridSize
```c++
ldtk::Layer::getGridSize() const -> const ldtk::IntPoint&;
```
Returns the size of the grid in cells (not in pixels).

---

##### getOffset
```c++
ldtk::Layer::getOffset() const -> const ldtk::IntPoint&;
```
Returns Layer position offset in pixels.

---

##### setOffset
```c++
ldtk::Layer::setOffset(const ldtk::IntPoint& offset) const;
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
ldtk::Layer::getTile(int x, int y) const -> const Tile&;
```
Returns the Tile located at (x, y) grid position. Returns `Tile::None` if there is none.

---

##### getIntGridValue
```c++
ldtk::Layer::getIntGridValue(int x, int y) const -> const IntGridValue&;
```
Returns the IntGrid value located at (x, y) grid position. Returns `IntGridValue::None` if there is none.

---

##### hasEntity
```c++
ldtk::Layer::hasEntity(const std::string& name) const -> bool;
```
Returns `true` if Layer has an Entity named `<name>`; returns `false` otherwise. 

---

##### allEntities
```c++
ldtk::Layer::allEntities() const -> const std::vector<Entity>&;
```
Returns a vector containing all Entities of the Layer.

---

##### getEntitiesByName
```c++
ldtk::Layer::getEntitiesByName(const std::string& name) const -> const std::vector<std::reference_wrapper<Entity>>&;
```
Returns a vector containing  reference wrappers of Entities named `<name>`.

Because the returned vector contains reference wrappers, using `auto` won't work like expected,
you have to explicitly specify the type when iterating :

```c++
for (const ldtk::Entity& door : layer.getEntitiesByName("Door")) {
    // ...
}
```

---

##### getEntitiesByTag
```c++
ldtk::Layer::getEntitiesByTag(const std::string& tag) const -> const std::vector<Entity>&;
```
Returns a vector containing  reference wrappers of Entities tagged with `<tag>`.

Like for `getEntitiesByName`, you also have to explicitly specify the type `ldtk::Entity` when iterating here.

---
