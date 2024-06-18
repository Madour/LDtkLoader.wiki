### In file `LDtkLoader/World.hpp`

# Class : `ldtk::World`

A World represents one world in the LDtk project and can contain one or multiple levels.

* [Fields](#Fields)
* [Methods](#Methods)

## Fields

### iid

```c++
const std::string ldtk::World::iid
```
Unique instance ID of the World.

<p align=right><a href=#class--ldtkWorld>&#x1F51D;</a></p>

## Methods

- [`getName`](#getName)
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

### getName

```c++
ldtk::World::getName() const -> const std::string&
```
Returns the name of the World.

<p align=right><a href=#class--ldtkWorld>&#x1F51D;</a></p>

### getDefaultPivot

```c++
ldtk::World::getDefaultPivot() const -> const ldtk::FloatPoint&
```
Returns the default pivot, a point from (0.f, 0.f) to (1.f, 1.f).

<p align=right><a href=#class--ldtkWorld>&#x1F51D;</a></p>

### getDefaultCellSize

```c++
ldtk::World::getDefaultCellSize() const -> int
```
Returns the default size of a cell in the World grid. Cell dimension is be `size`x`size`.

<p align=right><a href=#class--ldtkWorld>&#x1F51D;</a></p>

### getBgColor

```c++
ldtk::World::getBgColor() const -> const ldtk::Color&
```
Returns the default background color of the World.

<p align=right><a href=#class--ldtkWorld>&#x1F51D;</a></p>

### getLayout

```c++
ldtk::World::getLayout() const -> const ldtk::WorldLayout&
```
Returns the layout of the world (Free, GridVania, LinearHorizontal or LinearVertical).

See [[WorldLayout|DataTypes#enum--ldtkWorldLayout]] enum.

<p align=right><a href=#class--ldtkWorld>&#x1F51D;</a></p>

### allTilesets

```c++
ldtk::World::allTilesets() const -> const std::vector<ldtk::Tileset>&
```
Returns a vector containing all the [[Tileset|Tileset#class--ldtkTileset]]s of the World.

<p align=right><a href=#class--ldtkWorld>&#x1F51D;</a></p>

### getTileset

```c++
ldtk::World::getTileset(int id) const -> const ldtk::Tileset&
```
```c++
ldtk::World::getTileset(const std::string& name) const -> const ldtk::Tileset&
```
Returns the [[Tileset|Tileset#class--ldtkTileset]] matching the given `id` or `name`.

If no [[Tileset|Tileset#class--ldtkTileset]] is found, an `invalid_argument` exception is thrown.

<p align=right><a href=#class--ldtkWorld>&#x1F51D;</a></p>

### allLevels

```c++
ldtk::World::allLevels() const -> const std::vector<ldtk::Level>&
```
Returns a vector containing all the [[Level|Level#class--ldtkLevel]]s of the World.

<p align=right><a href=#class--ldtkWorld>&#x1F51D;</a></p>

### getLevel

```c++
ldtk::World::getLevel(int id) const -> const ldtk::Level&
```
```c++
ldtk::World::getLevel(const std::string& name) const -> const ldtk::Level&
```
Returns the [[Level|Level#class--ldtkLevel]] matching the given `ìd` or `name`.

If no [[Level|Level#class--ldtkLevel]] is found, an `invalid_argument` exception is thrown.

<p align=right><a href=#class--ldtkWorld>&#x1F51D;</a></p>

### getEnum

```c++
ldtk::World::getEnum(int id) const -> const ldtk::Enum&
```
```c++
ldtk::World::getEnum(const std::string& name) const -> const ldtk::Enum&
```
Returns the [[Enum|Enum#struct--ldtkEnum]] matching the given `id` or `name`.

If no [[Enum|Enum#struct--ldtkEnum]] is found, an `invalid_argument` exception is thrown.

<p align=right><a href=#class--ldtkWorld>&#x1F51D;</a></p>

### getLayerDef

```c++
ldtk::World::getLayerDef(int id) const -> const ldtk::LayerDef&
```
```c++
ldtk::World::getLayerDef(const std::string& name) const -> const ldtk::LayerDef&
```
Returns the LayerDef matching the given `id` or `name`.

If no LayerDef is found, an `invalid_argument` exception is thrown.

<p align=right><a href=#class--ldtkWorld>&#x1F51D;</a></p>

### getEntityDef

```c++
ldtk::World::getEntityDef(int id) const -> const ldtk::EntityDef&
```
```c++
ldtk::World::getEntityDef(const std::string& name) const -> const ldtk::EntityDef&
```
Returns the EntityDef matching the given `id` or `name`.

If no EntityDef is found, an `invalid_argument` exception is thrown.

<p align=right><a href=#class--ldtkWorld>&#x1F51D;</a></p>
