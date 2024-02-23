### In file `LDtkLoader/Project.hpp`

# Class : `ldtk::Project`

A Project represents the whole LDtk project file and can contain one or multiple worlds.

* [Constructor](#Constructor)
* [Methods](#Methods)

## Constructor

```c++
ldtk::Project::Project()
```
Default constructor.

## Methods

- [`loadFromFile`](#loadFromFile)
- [`loadFromMemory`](#loadFromMemory)
- [`getFilePath`](#getName)
- [`getDefaultPivot`](#getDefaultPivot)
- [`getDefaultCellSize`](#getDefaultCellSize)
- [`getBgColor`](#getBgColor)
- [`allTilesets`](#allTilesets)
- [`getTileset`](#getTileset)
- [`allWorlds`](#allWorlds)
- [`getWorld`](#getWorld)
- [`getEnum`](#getEnum)
- [`getLayerDef`](#getLayerDef)
- [`getEntityDef`](#getEntityDef)
- [`allTocEntities`](#allTocEntities)
- [`getTocEntitiesByName`](#getTocEntitiesByName)

### loadFromFile
```c++
ldtk::World::loadFromFile(const std::string& filepath)
```
Load a LDtk project from a given file path. After this method is executed, everything will be loaded in the World object. Throws an exception in case of failure.

```c++
ldtk::World::loadFromFile(const std::string& filepath, const FileLoader& file_loader)
```
This overload allows loading a LDtk project using a custom stream.
This allows for example, to load a file from a virtual filesystem.

See [[FileLoader|DataTypes#type-ldtkFileLoader]].

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### loadFromMemory
```c++
ldtk::World::loadFromMemory(unsigned char* data, unsigned int size)
```
Load a LDtk project from a string in memory.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getFilePath
```c++
ldtk::World::getFilePath() const -> const ldtk::FilePath&
```
Returns the path of the file from which the Project was loaded.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getDefaultPivot
```c++
ldtk::World::getDefaultPivot() const -> const ldtk::FloatPoint&
```
Returns the default pivot, a point from (0.f, 0.f) to (1.f, 1.f).

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getDefaultCellSize
```c++
ldtk::World::getDefaultCellSize() const -> int
```
Returns the default size of a cell in the World grid. Cell dimension is `(size, size)`.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getBgColor
```c++
ldtk::World::getBgColor() const -> const ldtk::Color&
```
Returns the default background color of the World.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### allTilesets
```c++
ldtk::World::allTilesets() const -> const std::vector<ldtk::Tileset>&
```
Returns a vector containing all the Tilesets of the World.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getTileset
```c++
ldtk::World::getTileset(int id) const -> const ldtk::Tileset&
ldtk::World::getTileset(const std::string& name) const -> const ldtk::Tileset&
```
Returns the Tileset matching the given `id` or `name`. If no Tileset is found, an `invalid_argument` exception is thrown.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### allWorlds
```c++
ldtk::World::allWorlds() const -> const std::vector<ldtk::World>&
```
Returns a vector containing all the Worlds of the Project.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getWorld
```c++
ldtk::World::getWorld() const -> const ldtk::World&
```
For Projects with only one world, returns the World. If the project has multiple worlds, an `invalid_argument` exception is thrown.

```c++
ldtk::World::getWorld(const std::string& name) const -> const ldtk::World&
```
For projects with multi-worlds enabled, returns the World matching the given `name`. If no World is found, an `invalid_argument` exception is thrown.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getEnum
```c++
ldtk::World::getEnum(int id) const -> const ldtk::Enum&
ldtk::World::getEnum(const std::string& name) const -> const ldtk::Enum&
```
Returns the Enum matching the given `id` or `name`. If no Enum is found, an `invalid_argument` exception is thrown.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getLayerDef
```c++
ldtk::World::getLayerDef(int id) const -> const ldtk::LayerDef&
ldtk::World::getLayerDef(const std::string& name) const -> const ldtk::LayerDef&
```
Returns the LayerDef matching the given `id` or `name`. If no LayerDef is found, an `invalid_argument` exception is thrown.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getEntityDef
```c++
ldtk::World::getEntityDef(int id) const -> const ldtk::EntityDef&
ldtk::World::getEntityDef(const std::string& name) const -> const ldtk::EntityDef&
```
Returns the EntityDef matching the given `id` or `name`. If no EntityDef is found, an `invalid_argument` exception is thrown.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### allTocEntities
```c++
ldtk::World::allTocEntities() const -> const std::vector<EntityRef>&
```
Returns a vector containing the EntityRefs that are located in the ToC.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### allTocEntities
```c++
ldtk::World::getTocEntitiesByName(const std::string& name) const -> const std::vector<EntityRef>&
```
Returns a vector containing the EntityRefs with the given name, that are located in the ToC.

<p align=right><a href=#Methods>&#x1F51D;</a></p>
