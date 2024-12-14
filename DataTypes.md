### In file `LDtkLoader/DataTypes.hpp`

* Classes
    - [`ldtk::FilePath`](#class--ldtkFilePath)

* Structs
    - [`ldtk::Point<T>`](#struct--ldtkPointT)
    - [`ldtk::Rect<T>`](#struct--ldtkRectT)
    - [`ldtk::Color`](#struct--ldtkColor)
    - [`ldtk::EntityRef`](#struct--ldtkEntityRef)
    - [`ldtk::TileRect`](#struct--ldtkTileRect)
    - [`ldtk::NineSliceBorders`](#struct--ldtkNineSliceBorders)
    - [`ldtk::IntGridValue`](#struct--ldtkIntGridValue)
    - [`ldtk::Vertex`](#struct--ldtkVertex)

* Enums
    - [`ldtk::WorldLayout`](#enum--ldtkWorldLayout)
    - [`ldtk::LayerType`](#enum--ldtkLayerType)
    - [`ldtk::FieldType`](#enum--ldtkFieldType)
    - [`ldtk::Dir`](#enum--ldtkDir)

* Types
    - [`ldtk::FileLoader`](#type--ldtkFileLoader)

# Class : `ldtk::FilePath`

A string that contains file path information.

* [Constructor](#Constructor)
* [Methods](#Methods)

## Constructor

```c++
ldtk::FilePath::FilePath()
```
Default constructor. Constructs an empty FilePath.

```c++
ldtk::FilePath::FilePath(const std::string&)
```
Construct a FilePath from a valid provided string.

## Methods

### directory

```c++
ldtk::FilePath::directory() const -> std::string
```
Returns the path to the directory containing the file.

### filename

```c++
ldtk::FilePath::filename() const -> std::string
```
Returns the filename (including the extension) of the FilePath.

### extension

```c++
ldtk::FilePath::extension() const -> std::string
```
Returns only the extension of the file (e.g. png, json, txt ...).

<p align=right><a href=#>&#x1F51D;</a></p>

# Struct : `ldtk::Point<T>`

Represents a two dimentional coordinate.

`T` can be one of the following types: `float`, `int` or `unsigned int`.

Aliases:
* `ldtk::FloatPoint` = `ldtk::Point<float>`
* `ldtk::IntPoint` = `ldtk::Point<int>`
* `ldtk::UIntPoint` = `ldtk::Point<unsigned int>`

## Fields

### x

```c++
T ldtk::Point<T>::x
```
X coordinate of the Point.

### y

```c++
T ldtk::Point<T>::y
```
Y coordinate of the Point.

<p align=right><a href=#>&#x1F51D;</a></p>

# Struct : `ldtk::Rect<T>`

Represents an axis aligned rectangle.

`T` can be one of the following types: `float` or `int`.

Aliases:
* `ldtk::FloatRect` = `ldtk::Rect<float>`
* `ldtk::IntRect` = `ldtk::Rect<int>`

## Fields

- [`x`](#x)
- [`y`](#y)
- [`width`](#width)
- [`height`](#height)

### x

```c++
T ldtk::Rect<T>::x
```
X coordinate of the top left corner of the Rect.

### y

```c++
T ldtk::Rect<T>::y
```
Y coordinate of the top left corner of the Rect.

### width

```c++
T ldtk::Rect<T>::width
```
Width of the Rect.

### height

```c++
T ldtk::Rect<T>::height
```
Height of the Rect.

<p align=right><a href=#>&#x1F51D;</a></p>

# Struct : `ldtk::Color`

Represents a color value in the 32 bits RGBA format.

## Fields

- [`r`](#r)
- [`g`](#g)
- [`b`](#b)
- [`a`](#a)

### r

```c++
std::uint8_t ldtk::Color::r
```
Red component of the Color.

### g

```c++
std::uint8_t ldtk::Color::g
```
Green component of the Color.

### b

```c++
std::uint8_t ldtk::Color::n
```
Blue component of the Color.

### a

```c++
std::uint8_t ldtk::Color::a
```
Alpha component of the Color (opacity).

<p align=right><a href=#>&#x1F51D;</a></p>

# Struct : `ldtk::EntityRef`

Represents a reference to an [[Entity|Entity#class--ldtkEntity]].

## Methods

### operator-\>

```c++
ldtk::EntityRef::operator->() const -> const ldtk::Entity*
```
Returns a **pointer** to the [[Entity|Entity#class--ldtkEntity]] referenced by the EntityRef.

This operator allows to access the [[Entity|Entity#class--ldtkEntity]] reference like this:

```c++
entity_ref->getName(); // returns the name of the referenced Entity
```

<p align=right><a href=#>&#x1F51D;</a></p>

# Struct : `ldtk::TileRect`

Represents a rectangle of one or multiple tiles. Used in TileField.

* [Fields](#Fields)
* [Methods](#Methods)

## Fields

### bounds

```c++
const IntRect ldtk::TileRect::bounds
```
<p align=right><a href=#>&#x1F51D;</a></p>

## Methods

### getTileset

```c++
ldtk::TileRect::getTileset() const -> const Tileset&
```
Returns the [[Tile|Tile#class--ldtkTile]]set to which the tile belongs.

<p align=right><a href=#>&#x1F51D;</a></p>

# Struct : `ldtk::NineSliceBorders`

Represents the dimensions of the 9-slice tile render.

## Fields

- [`top`](#top)
- [`right`](#right)
- [`bottom`](#bottom)
- [`left`](#left)

### top

```c++
int ldtk::NineSliceBorders::top
```
### right

```c++
int ldtk::NineSliceBorders::right
```
### bottom

```c++
int ldtk::NineSliceBorders::bottom
```
### left

```c++
int ldtk::NineSliceBorders::left
```
<p align=right><a href=#>&#x1F51D;</a></p>

# Struct : `ldtk::IntGridValue`

Represents the grid values that can be painted on an IntGrid layer.

## Fields

### value

```c++
const int ldtk::IntGridValue::value
```
### name

```c++
const std::string ldtk::IntGridValue::name
```
### color

```c++
const ldtk::Color ldtk::IntGridValue::color
```
<p align=right><a href=#>&#x1F51D;</a></p>

# Struct : `ldtk::Vertex`

Represents a vertex composed of a position and a texture coordinate.

The graphic representation of a [[Tile|Tile#class--ldtkTile]] is composed of 4 vertices.

## Fields

### pos

```c++
const ldtk::FloatPoint ldtk::Vertex::pos
```
Coordinate of the vertex in pixels, relative to the [[Level|Level#class--ldtkLevel]].

### tex

```c++
const ldtk::IntPoint ldtk::Vertex::tex
```
Texture coordinate of the vertex, in pixels.

<p align=right><a href=#>&#x1F51D;</a></p>

# Enum : `ldtk::WorldLayout`

Contains enum values representing all the possible types of [[World|World#class--ldtkWorld]] layouts.

0. `WorldLayout::Free`
1. `WorldLayout::GridVania`
2. `WorldLayout::LinearHorizontal`
3. `WorldLayout::LinearVertical`

<p align=right><a href=#>&#x1F51D;</a></p>

# Enum : `ldtk::LayerType`

Contains enum values representing all the possible types of [[Layer|Layer#class--ldtkLayer]]s.

0. `LayerType::IntGrid`
1. `LayerType::Entities`
2. `LayerType::Tiles`
3. `LayerType::AutoLayer`

<p align=right><a href=#>&#x1F51D;</a></p>

# Enum : `ldtk::FieldType`

Contains enum values representing all the possible types of a [[Field|Fields#struct--ldtkFieldT]].

These enum values can be used to get a field from an [[Entity|Entity#class--ldtkEntity]]. For example:

```c++
const auto& field_value = entity.getField<ldtk::FieldType::ArrayEntityRef>();
// The type of field_value is ldtk::ArrayField<ldtk::EntityRef>
```

0. `FieldType::Int`
1. `FieldType::Float`
2. `FieldType::Bool`
3. `FieldType::String`
4. `FieldType::Color`
5. `FieldType::Point`
6. `FieldType::Enum`
7. `FieldType::FilePath`
8. `FieldType::Tile`
9. `FieldType::EntityRef`
10. `FieldType::ArrayInt`
11. `FieldType::ArrayFloat`
12. `FieldType::ArrayBool`
13. `FieldType::ArrayString`
14. `FieldType::ArrayColor`
15. `FieldType::ArrayPoint`
16. `FieldType::ArrayEnum`
17. `FieldType::ArrayFilePath`
18. `FieldType::ArrayTile`
19. `FieldType::ArrayEntityRef`

<p align=right><a href=#>&#x1F51D;</a></p>

# Enum : `ldtk::Dir`

Contains enum values representing all the possible Directions of [[Level|Level#class--ldtkLevel]] neighbours.

It is used by `ldtk::Level::getNeighbours(const ldtk::Dir&)` and returned by
`ldtk::getNeighbourDirection(const Level&)`.

0. `Dir::None`
1. `Dir::North`
2. `Dir::NorthEast`
3. `Dir::East`
4. `Dir::SouthEast`
5. `Dir::South`
6. `Dir::SouthWest`
7. `Dir::West`
8. `Dir::NorthWest`

<p align=right><a href=#>&#x1F51D;</a></p>

# Type : `ldtk::FileLoader`

```c++
using ldtk::FileLoader = std::function<std::unique_ptr<std::streambuf>(const std::string&)>
```
FileLoader is the type of a function that takes the path of a file as parameter and returns a
unique pointer to a standard stream buffer for that file.

This allows to load a [[Project|Project#class--ldtkProject]] from a custom source stream (e.g. from a virtual filesystem).

<p align=right><a href=#>&#x1F51D;</a></p>
