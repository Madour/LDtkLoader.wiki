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
- [`getFilePath`](#getFilePath)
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
ldtk::Project::LoadFromFile(const std::string& filepath)
```
Load a LDtk project from a given file path. 

After this method is executed, everything will be loaded in the Project object.

Throws an exception in case of failure.

---

```c++
ldtk::Project::loadFromFile(const std::string& filepath, const FileLoader& file_loader)
```
This overload allows loading a LDtk project using a custom stream.

This allows for example, to load a file from a virtual filesystem.

See [[FileLoader|DataTypes#type--ldtkFileLoader]].

<p align=right><a href=#class--ldtkProject>&#x1F51D;</a></p>

### loadFromMemory

```c++
ldtk::Project::loadFromMemory(const std::vector<std::uint8_t>& bytes)
```
```c++
ldtk::Project::loadFromMemory(const unsigned char* data, size_t size)
```
Load a LDtk project from a string in memory.

<p align=right><a href=#class--ldtkProject>&#x1F51D;</a></p>

### getFilePath

```c++
ldtk::Project::getFilePath() const -> const ldtk::FilePath&
```
Returns the path of the file from which the Project was loaded.

<p align=right><a href=#class--ldtkProject>&#x1F51D;</a></p>

### getDefaultPivot

```c++
ldtk::Project::getDefaultPivot() const -> const ldtk::FloatPoint&
```
Returns the default pivot, a point from (0.f, 0.f) to (1.f, 1.f).

<p align=right><a href=#class--ldtkProject>&#x1F51D;</a></p>

### getDefaultCellSize

```c++
ldtk::Project::getDefaultCellSize() const -> int
```
Returns the default size of a cell in the Project's world grid.

Cell dimension is `(size, size)`.

<p align=right><a href=#class--ldtkProject>&#x1F51D;</a></p>

### getBgColor

```c++
ldtk::Project::getBgColor() const -> const ldtk::Color&
```
Returns the default background color of the Project.

<p align=right><a href=#class--ldtkProject>&#x1F51D;</a></p>

### allTilesets

```c++
ldtk::Project::allTilesets() const -> const std::vector<ldtk::Tileset>&
```
Returns a vector containing all the [[Tileset|Tileset#class--ldtkTileset]]s of the Project.

<p align=right><a href=#class--ldtkProject>&#x1F51D;</a></p>

### getTileset

```c++
ldtk::Project::getTileset(int id) const -> const ldtk::Tileset&
```
```c++
ldtk::Project::getTileset(const std::string& name) const -> const ldtk::Tileset&
```
Returns the [[Tileset|Tileset#class--ldtkTileset]] matching the given `id` or `name`.

If no [[Tileset|Tileset#class--ldtkTileset]] is found, an `invalid_argument` exception is thrown.

<p align=right><a href=#class--ldtkProject>&#x1F51D;</a></p>

### allWorlds

```c++
ldtk::Project::allWorlds() const -> const std::vector<ldtk::Project>&
```
Returns a vector containing all the [[World|World#class--ldtkWorld]]s of the Project.

<p align=right><a href=#class--ldtkProject>&#x1F51D;</a></p>

### getWorld

```c++
ldtk::Project::getWorld() const -> const ldtk::Project&
```
For Projects with only one world, returns the [[World|World#class--ldtkWorld]].

If the project has multiple worlds, an `invalid_argument` exception is thrown.

---

```c++
ldtk::Project::getWorld(const std::string& name) const -> const ldtk::Project&
```
For projects with multi-worlds enabled, returns the [[World|World#class--ldtkWorld]] matching the given `name`.

If no [[World|World#class--ldtkWorld]] is found, an `invalid_argument` exception is thrown.

<p align=right><a href=#class--ldtkProject>&#x1F51D;</a></p>

### getEnum

```c++
ldtk::Project::getEnum(int id) const -> const ldtk::Enum&
```
```c++
ldtk::Project::getEnum(const std::string& name) const -> const ldtk::Enum&
```
Returns the [[Enum|Enum#struct--ldtkEnum]] matching the given `id` or `name`.

If no [[Enum|Enum#struct--ldtkEnum]] is found, an `invalid_argument` exception is thrown.

<p align=right><a href=#class--ldtkProject>&#x1F51D;</a></p>

### getLayerDef

```c++
ldtk::Project::getLayerDef(int id) const -> const ldtk::LayerDef&
```
```c++
ldtk::Project::getLayerDef(const std::string& name) const -> const ldtk::LayerDef&
```
Returns the LayerDef matching the given `id` or `name`.

If no LayerDef is found, an `invalid_argument` exception is thrown.

<p align=right><a href=#class--ldtkProject>&#x1F51D;</a></p>

### getEntityDef

```c++
ldtk::Project::getEntityDef(int id) const -> const ldtk::EntityDef&
```
```c++
ldtk::Project::getEntityDef(const std::string& name) const -> const ldtk::EntityDef&
```
Returns the EntityDef matching the given `id` or `name`.

If no EntityDef is found, an `invalid_argument` exception is thrown.

<p align=right><a href=#class--ldtkProject>&#x1F51D;</a></p>

### allTocEntities

```c++
ldtk::Project::allTocEntities() const -> const std::vector<EntityRef>&
```
Returns a vector containing the [[EntityRef|DataTypes#struct--ldtkEntityRef]]s that are located in the ToC.

<p align=right><a href=#class--ldtkProject>&#x1F51D;</a></p>

### getTocEntitiesByName

```c++
ldtk::Project::getTocEntitiesByName(const std::string& name) const -> const std::vector<EntityRef>&
```
Returns a vector containing the [[EntityRef|DataTypes#struct--ldtkEntityRef]]s with the given name, that are located in the ToC.

<p align=right><a href=#class--ldtkProject>&#x1F51D;</a></p>
