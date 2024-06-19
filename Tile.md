### In file `LDtkLoader/Tile.hpp`

# Class : `ldtk::Tile`

Represents a tile on a Layer

* [Fields](#Fields)
* [Methods](#Methods)

## Fields

- [`layer`](#layer)
- [`coordId`](#coordId)
- [`tileId`](#tileId)
- [`flipX`](#flipX)
- [`flipY`](#flipY)
- [`alpha`](#alpha)

### layer

```c++
const ldtk::Layer* const ldtk::Tile::layer
```
Pointer to the [[Layer|Layer#class--ldtkLayer]] object that contains the Tile.

<p align=right><a href=#class--ldtkTile>&#x1F51D;</a></p>

### coordId

```c++
const int ldtk::Tile::coordId
```
Coordinate ID of the Tile. Used to retrieve grid position of the Tile.

<p align=right><a href=#class--ldtkTile>&#x1F51D;</a></p>

### tileId

```c++
const int ldtk::Tile::tileId
```
Unique ID that identifies the Tile on its [[Tileset|Tileset#class--ldtkTileset]].

<p align=right><a href=#class--ldtkTile>&#x1F51D;</a></p>

### flipX

```c++
const bool ldtk::Tile::flipX
```
Equals `true` if the Tile is flipped alongside the X axis. Equals `false` otherwise.

<p align=right><a href=#class--ldtkTile>&#x1F51D;</a></p>

### flipY

```c++
const bool ldtk::Tile::flipY
```
Equals `true` if the Tile is flipped alongside the Y axis. Equals `false` otherwise.

<p align=right><a href=#class--ldtkTile>&#x1F51D;</a></p>

### alpha

```c++
const float ldtk::Tile::alpha
```
A value between 0.0 and 1.0 that represnets the opacity of the Tile.

<p align=right><a href=#class--ldtkTile>&#x1F51D;</a></p>

## Methods

- [`getPosition`](#getPosition)
- [`getGridPosition`](#getGridPosition)
- [`getWorldPosition`](#getWorldPosition)
- [`getTextureRect`](#getTextureRect)
- [`getVertices`](#getVertices)

### getPosition

```c++
ldtk::Tile::getPosition() const -> ldtk::IntPoint
```
Returns the position of the Tile in pixels, relatively to the [[Level|Level#class--ldtkLevel]] (i.e. after applying [[Layer|Layer#class--ldtkLayer]] offset).

<p align=right><a href=#class--ldtkTile>&#x1F51D;</a></p>

### getGridPosition

```c++
ldtk::Tile::getGridPosition() const -> ldtk::IntPoint
```
Returns the grid position of the Tile.

<p align=right><a href=#class--ldtkTile>&#x1F51D;</a></p>

### getWorldPosition

```c++
ldtk::Tile::getWorldPosition() const -> ldtk::IntPoint
```
Returns the position of the Tile in pixels, relatively to the World
(i.e. after applying [[Layer|Layer#class--ldtkLayer]] and [[Level|Level#class--ldtkLevel]] offsets).

<p align=right><a href=#class--ldtkTile>&#x1F51D;</a></p>

### getTextureRect

```c++
ldtk::Tile::getTextureRect() const -> ldtk::IntRect
```
Returns the Int[[Rect|DataTypes#struct--ldtkRectT]] corresponding to the Tile area on the [[Tileset|Tileset#class--ldtkTileset]] texture.

<p align=right><a href=#class--ldtkTile>&#x1F51D;</a></p>

### getVertices

```c++
ldtk::Tile::getVertices() const -> std::array<ldtk::Vertex, 4>
```
Returns an array containing 4 vertices, corresponding the graphical representation of a Tile quad.

See [[Vertex|DataTypes#struct--ldtkVertex]].

<p align=right><a href=#class--ldtkTile>&#x1F51D;</a></p>
