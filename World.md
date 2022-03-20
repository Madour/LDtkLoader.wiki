## Class : `ldtk::World`

###### In file `LDtkLoader/World.hpp`

A World represents one world in the LDtk project and can contain one or multiple levels.

#

### Properties

- `ldtk::World::`
  - [`iid`](#iid)

---

##### iid
```c++
const std::string ldtk::World::iid;
```
Unique instance ID of the World.

#

### Methods

- `ldtk::World::`
  - [`loadFromFile`](#loadFromFile)
  - [`getFilePath`](#getName)
  - [`getDefaultPivot`](#getDefaultPivot)
  - [`getDefaultCellSize`](#getDefaultCellSize)
  - [`getBgColor`](#getBgColor)
  - [`getLayout`](#getLayout)
  - [`allTilesets`](#allTilesets)
  - [`getTileset`](#getTileset)
  - [`allLevels`](#allLevels)
  - [`getLevel`](#getLevel)
  - [`getEnum`](#getEnum)
  - [`getLayerDef`](#getLayerDef)
  - [`getEntityDef`](#getEntityDef)

---

##### loadFromFile
```c++
ldtk::World::loadFromFile(const std::string& filepath);
```
Load a LDtk project from a given file path. After this method is executed, everything will be loaded in the World object.

---

##### getFilePath
```c++
ldtk::World::getFilePath() const -> const ldtk::FilePath&;
```
Returns the path of the file from which the World was loaded.

---

##### getDefaultPivot
```c++
ldtk::World::getDefaultPivot() const -> const ldtk::FloatPoint&;
```
Returns the default pivot, a point from (0.f, 0.f) to (1.f, 1.f).

---

##### getDefaultCellSize
```c++
ldtk::World::getDefaultCellSize() const -> int;
```
Returns the default size of a cell in the World grid. Cell dimension will be `size`x`size`.

---

##### getBgColor
```c++
ldtk::World::getBgColor() const -> const ldtk::Color&;
```
Returns the default background color of the World.

---

##### getLayout
```c++
ldtk::World::getLayout() const -> const ldtk::WorldLayout&;
```
Returns the layout of the world (Free, GridVania, LinearHorizontal or LinearVertical).

---

##### allTilesets
```c++
ldtk::World::allTilesets() const -> const std::vector<ldtk::Tileset>&;
```
Returns a vector containing all the Tilesets of the World.

---

##### getTileset
```c++
ldtk::World::getTileset(int id) const -> const ldtk::Tileset&;
ldtk::World::getTileset(const std::string& name) const -> const ldtk::Tileset&;
```
Returns the Tileset matching the given `id` or `name`. If no Tileset is found, an `invalid_argument` exception is thrown.

---

##### allLevels
```c++
ldtk::World::allLevels() const -> const std::vector<ldtk::Level>&;
```
Returns a vector containing all the Levels of the World.

---

##### getLevel
```c++
ldtk::World::getLevel(int id) const -> const ldtk::Level&;
ldtk::World::getLevel(const std::string& name) const -> const ldtk::Level&;
```
Return the Level matching the given `ìd` or `name`. If no Level is found, an `invalid_argument` exception is thrown.

---

##### getEnum
```c++
ldtk::World::getEnum(int id) const -> const ldtk::Enum&;
ldtk::World::getEnum(const std::string& name) const -> const ldtk::Enum&;
```
Returns the Enum matching the given `id` or `name`. If no Enum is found, an `invalid_argument` exception is thrown.

---

##### getLayerDef
```c++
ldtk::World::getLayerDef(int id) const -> const ldtk::LayerDef&;
ldtk::World::getLayerDef(const std::string& name) const -> const ldtk::LayerDef&;
```
Returns the LayerDef matching the given `id` or `name`. If no LayerDef is found, an `invalid_argument` exception is thrown.

---

##### getEntityDef
```c++
ldtk::World::getEntityDef(int id) const -> const ldtk::EntityDef&;
ldtk::World::getEntityDef(const std::string& name) const -> const ldtk::EntityDef&;
```
Returns the EntityDef matching the given `id` or `name`. If no EntityDef is found, an `invalid_argument` exception is thrown.
