### Class : `ldtk::World`

###### In file `LDtkLoader/World.hpp`

A World represent the whole LDtk project and can contain one or multiple levels.

#

#### Constructor

```c++
ldtk::World::World()
```
Default constructor.

#### Methods

- `ldtk::World::`
  - [`loadFromFile`](#loadFromFile)
  - [`getName`](#getName)
  - [`getDefaultPivot`](#getDefaultPivot)
  - [`getDefaultCellSize`](#getDefaultCellSize)
  - [`getBgColor`](#getBgColor)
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

##### getName
```c++
ldtk::World::getName() const -> const std::string&;
```
Returns the name of the World, which is the name of the LDtk file.

---

##### getDefaultPivot
```c++
ldtk::World::getDefaultPivot() const -> ldtk::FloatPoint;
```
Returns the default pivot, a point between (0.0, 0.0) and (1.0, 1.0).

---

##### getDefaultCellSize
```c++
ldtk::World::getDefaultCellSize() const -> unsigned int;
```
Returns the default size of a cell in the World grid. Cell dimension will be `size`x`size`.

---

##### getBgColor
```c++
ldtk::World::getBgColor() const -> const ldtk::Color&;
```
Returns the default background color of the World.

---

##### getTileset
```c++
ldtk::World::getTileset(unsigned int id) const -> const ldtk::Tileset&;
ldtk::World::getTileset(const std::string& name) const -> const ldtk::Tileset&;
```
Returns the Tileset matching the given `id` or `name`. If no Tileset is found, these methods will throw an `invalid_argument` exception.

---

##### allLevels
```c++
ldtk::World::allLevels() const -> const std::vector<ldtk::Level>&;
```
Returns a vector containing all the Levels of the World.

---

##### getLevel
```c++
ldtk::World::getLevel(const std::string& name) const -> const ldtk::Level&;
```
Return the Level matching the given `name`. If no Level is found, this method will throw an `invalid_argument` exception.

---

##### getEnum
```c++
ldtk::World::getEnum(unsigned int id) const -> const ldtk::Enum&;
ldtk::World::getEnum(const std::string& name) const -> const ldtk::Enum&;
```
Returns the Enum matching the given `id` or `name`. If no Enum is found, these methods will throw an `invalid_argument` exception.

---

##### getLayerDef
```c++
ldtk::World::getLayerDef(unsigned int id) const -> const ldtk::LayerDef&;
ldtk::World::getLayerDef(const std::string& name) const -> const ldtk::LayerDef&;
```
Returns the LayerDef matching the given `id` or `name`. If no LayerDef is found, these methods will throw an `invalid_argument` exception.

---

##### getEntityDef
```c++
ldtk::World::getEntityDef(unsigned int id) const -> const ldtk::EntityDef&;
ldtk::World::getEntityDef(const std::string& name) const -> const ldtk::EntityDef&;
```
Returns the EntityDef matching the given `id` or `name`. If no EntityDef is found, these methods will throw an `invalid_argument` exception.
