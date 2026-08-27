### In file `LDtkLoader/Layer.hpp`

# Class : `ldtk::Layer`

A Layer is a part of a [[Level|Level#class--ldtkLevel]] and can contain [[Tile|Tile#class--ldtkTile]]s or Entities.

* [Fields](#Fields)
* [Methods](#Methods)

## Fields

### level

```c++
const ldtk::Level* ldtk::Layer::level
```
Pointer to the [[Level|Level#class--ldtkLevel]] object that contains the Layer.

### iid

```c++
const std::string ldtk::Layer::iid
```
Unique instance ID of the Layer.

<p align=right><a href=#class--ldtkLayer>&#x1F51D;</a></p>

## Methods

- [`getType`](#getType)
- [`getName`](#getName)
- [`isVisible`](#isVisible)
- [`getCellSize`](#getCellSize)
- [`getGridSize`](#getGridSize)
- [`getOffset`](#getOffset)
- [`getParallaxFactor`](#getParallaxFactor)
- [`isParallaxScaling`](#isParallaxScaling)
- [`getOpacity`](#getOpacity)
- [`hasTileset`](#hasTileset)
- [`getTileset`](#getTileset)
- [`allTiles`](#allTiles)
- [`getTile`](#getTile)
- [`getTilesByEnumTag`](#getTilesByEnumTag)
- [`getIntGridVal`](#getIntGridVal)
- [`getIntGridValPositions`](#getIntGridValPositions)
- [`hasEntity`](#hasEntity)
- [`allEntities`](#allEntities)
- [`getEntitiesByName`](#getEntitiesByName)
- [`getEntitiesByTag`](#getEntitiesByTag)

### getType

```c++
ldtk::Layer::getType() const -> const ldtk::LayerType&
```
Returns the type of the Layer (IntGrid, Entities, [[Tile|Tile#class--ldtkTile]]s or AutoLayer).

<p align=right><a href=#class--ldtkLayer>&#x1F51D;</a></p>

### getName

```c++
ldtk::Layer::getName() const -> const std::string&
```
Returns the name of the Layer.

<p align=right><a href=#class--ldtkLayer>&#x1F51D;</a></p>

### isVisible

```c++
ldtk::Layer::isVisible() const -> bool
```
Returns `true` if the Layer is visible in the editor, returns `false` otherwise.

<p align=right><a href=#class--ldtkLayer>&#x1F51D;</a></p>

### getCellSize

```c++
ldtk::Layer::getCellSize() const -> int
```
Returns the size of grid cells (cell_size x cell_size).

<p align=right><a href=#class--ldtkLayer>&#x1F51D;</a></p>

### getGridSize

```c++
ldtk::Layer::getGridSize() const -> const ldtk::IntPoint&
```
Returns the size of the grid in cells (the width and height of the level in cells number, not in pixel).

<p align=right><a href=#class--ldtkLayer>&#x1F51D;</a></p>

### getOffset

```c++
ldtk::Layer::getOffset() const -> const ldtk::IntPoint&
```
Returns Layer total offset in pixels.

<p align=right><a href=#class--ldtkLayer>&#x1F51D;</a></p>

### getParallaxFactor

```c++
ldtk::Layer::getParallaxFactor() const -> const ldtk::FloatPoint&
```
Returns parallax factor of the Layer, between -1 and 1. Affects the scrolling speed of the Layer.

<p align=right><a href=#class--ldtkLayer>&#x1F51D;</a></p>

### isParallaxScaling

```c++
ldtk::Layer::isParallaxScaling() const -> bool
```
Returns `true` if the Layer should be scaled up/down accordingly with the parallax factor.

<p align=right><a href=#class--ldtkLayer>&#x1F51D;</a></p>

### getOpacity

```c++
ldtk::Layer::getOpacity() const -> float
```
Returns Layer opacity.

<p align=right><a href=#class--ldtkLayer>&#x1F51D;</a></p>

### hasTileset

```c++
ldtk::Layer::hasTileset() const -> bool
```
Returns `true` if the Layer has a [[Tile|Tile#class--ldtkTile]]set, returns `false` otherwise.

<p align=right><a href=#class--ldtkLayer>&#x1F51D;</a></p>

### getTileset

```c++
ldtk::Layer::getTileset() const -> const ldtk::Tileset&
```
Returns the [[Tile|Tile#class--ldtkTile]]set used by the Layer.

Throws an `invalid_argument` exception if Layer does not have a [[Tile|Tile#class--ldtkTile]]set.

<p align=right><a href=#class--ldtkLayer>&#x1F51D;</a></p>

### allTiles

```c++
ldtk::Layer::allTiles() const -> const std::vector<ldtk::Tile>&
```
Returns a vector containing all the [[Tile|Tile#class--ldtkTile]]s in the Layer, ordered correctly.

<p align=right><a href=#class--ldtkLayer>&#x1F51D;</a></p>

### getTile

```c++
ldtk::Layer::getTile(int x, int y) const -> const Tile&
```
Returns the [[Tile|Tile#class--ldtkTile]] located at (x, y) grid position.

Returns `ldtk::Tile::None` if there is no tile at the position.

<p align=right><a href=#class--ldtkLayer>&#x1F51D;</a></p>

### getTilesByEnumTag

```c++
ldtk::Layer::getTilesByEnumTag(const EnumValue&) const -> const std::vector<std::reference_wrapper<Tile>>&
```
Returns a vector containing reference wrappers of [[Tile|Tile#class--ldtkTile]]s tagged with the given [[EnumValue|Enum#struct--ldtkEnumValue]].

Because the returned vector contains reference wrappers, using `auto` won't work as expected,
you have to explicitly specify the type when iterating :

```c++
const auto& chest_enumval = world.getEnum("Items")["Chest"];
for (const ldtk::Tile& chest_tiles : layer.getTilesByEnumTag(chest_enumval)) {
    // ...
}
```

<p align=right><a href=#class--ldtkLayer>&#x1F51D;</a></p>

### getIntGridVal

```c++
ldtk::Layer::getIntGridVal(int x, int y) const -> const IntGridValue&
```
Returns the [[IntGridValue|DataTypes#struct--ldtkIntGridValue]] value located at (x, y) grid position.

Returns `ldtk::IntGridValue::None` if there is no [[IntGridValue|DataTypes#struct--ldtkIntGridValue]] at the position.

<p align=right><a href=#class--ldtkLayer>&#x1F51D;</a></p>

### getIntGridValPositions

```c++
ldtk::Layer::getIntGridValPositions(int value) const -> const std::vector<IntPoint>&
```
Returns a vector containing the grid positions of all tiles of the given [[IntGridValue|DataTypes#struct--ldtkIntGridValue]] value.

---

```c++
ldtk::Layer::getIntGridValPositions(const std::string& name) const -> const std::vector<IntPoint>&
```
Returns a vector containing the grid positions of all tiles of the given [[IntGridValue|DataTypes#struct--ldtkIntGridValue]] name.

<p align=right><a href=#class--ldtkLayer>&#x1F51D;</a></p>

### hasEntity

```c++
ldtk::Layer::hasEntity(const std::string& name) const -> bool
```
Returns `true` if Layer has an [[Entity|Entity#class--ldtkEntity]] with the provided name, returns `false` otherwise.

<p align=right><a href=#class--ldtkLayer>&#x1F51D;</a></p>

### allEntities

```c++
ldtk::Layer::allEntities() const -> const std::vector<Entity>&
```
Returns a vector containing all Entities of the Layer.

<p align=right><a href=#class--ldtkLayer>&#x1F51D;</a></p>

### getEntitiesByName

```c++
ldtk::Layer::getEntitiesByName(const std::string& name) const -> const std::vector<std::reference_wrapper<Entity>>&
```
Returns a vector containing reference wrappers of Entities named as the provided name.

Because the returned vector contains reference wrappers, using `auto` won't work as expected,
you have to explicitly specify the type when iterating :

```c++
for (const ldtk::Entity& slime : layer.getEntitiesByName("Slime")) {
    // ...
}
```

<p align=right><a href=#class--ldtkLayer>&#x1F51D;</a></p>

### getEntitiesByTag

```c++
ldtk::Layer::getEntitiesByTag(const std::string& tag) const -> const std::vector<std::reference_wrapper<Entity>>&
```
Returns a vector containing reference wrappers of Entities tagged with the provided tag name.

Because the returned vector contains reference wrappers, using `auto` won't work as expected,
you have to explicitly specify the type when iterating :

```c++
for (const ldtk::Entity& actionable : layer.getEntitiesByTag("actionable")) {
    // ...
}
```

<p align=right><a href=#class--ldtkLayer>&#x1F51D;</a></p>
