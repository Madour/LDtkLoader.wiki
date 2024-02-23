### In file `LDtkLoader/DataTypes.hpp`

* Structs and classes:
    - [`ldtk::Point<T>`](#struct--ldtkPointT)
    - [`ldtk::Rect<T>`](#struct--ldtkRectT)
    - [`ldtk::NineSliceBorders`](#struct--ldtkNineSliceBorders)
    - [`ldtk::Color`](#struct--ldtkColor)
    - [`ldtk::IntGridValue`](#struct--ldtkIntGridValue)
    - [`ldtk::Vertex`](#struct--ldtkVertex)
    - [`ldtk::EntityRef`](#struct--ldtkEntityRef)

* Enums
    - [`ldtk::WorldLayout`](#enum-class--ldtkWorldLayout)
    - [`ldtk::LayerType`](#enum-class--ldtkLayerType)
    - [`ldtk::Dir`](#enum-class--ldtkDir)

* Types
    - [`ldtk::FileLoader`](#type--ldtkFileLoader)

# Struct : `ldtk::Point<T>`

Represents a two dimentional coordinate. `T` can be one of the following types: float, int, unsigned int.

## Aliases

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

Represents an axis aligned rectangle. `T` can be one of the following types: float, int.

## Aliases

* `ldtk::FloatRect` = `ldtk::Rect<float>`
* `ldtk::IntRect` = `ldtk::Rect<int>`

## Fields

### x

```c++
T ldtk::Rect<T>::x
```
X coordinate of the top left corner of the Rectangle.

### y

```c++
T ldtk::Rect<T>::y
```
Y coordinate of the top left corner of the Rectangle.

### width

```c++
T ldtk::Rect<T>::width
```
Width of the Rectangle.

### height

```c++
T ldtk::Rect<T>::height
```
Height of the Rectangle.

<p align=right><a href=#>&#x1F51D;</a></p>

# Struct : `ldtk::NineSliceBorders`

Represents the dimensions of the 9-slice tile render.

## Fields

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

# Struct : `ldtk::Color`

Represents a color value in the 32 bits RGBA format.

## Fields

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
std::uint8_t ldtk::Color::b
```
Blue component of the Color.

### a

```c++
std::uint8_t ldtk::Color::a
```
Alpha component of the Color (opacity).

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

The graphic representation of a Tile is composed of 4 vertices.

## Fields

### pos

```c++
const ldtk::FloatPoint ldtk::Vertex::pos
```
Coordinate of the vertex in pixels, relative to the Level.

### tex

```c++
const ldtk::IntPoint ldtk::Vertex::tex
```
Texture coordinate of the vertex, in pixels.

<p align=right><a href=#>&#x1F51D;</a></p>

# Class : `ldtk::FilePath`

Represents a string that contains file path information.

## Constructors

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
Returns the path of the directory containing the file.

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

# Struct : `ldtk::EntityRef`

Represents a reference to an Entity.

## Methods

### operator->

```c++
ldtk::EntityRef::operator->() const -> const ldtk::Entity*
```
Returns a **pointer** to the Entity referenced by the EntityRef.

This operator allows to access the Entity reference like this:

```c++
entity_ref->getName(); // returns the name of the referenced Entity
```

<p align=right><a href=#>&#x1F51D;</a></p>

# Enum class : `ldtk::WorldLayout`

Contains enum values representing all the possible types of World layout.

0. `WorldLayout::Free`
1. `WorldLayout::GridVania`
2. `WorldLayout::LinearHorizontal`
3. `WorldLayout::LinearVertical`

<p align=right><a href=#>&#x1F51D;</a></p>

# Enum class : `ldtk::LayerType`

Contains enum values representing all the possible types of Layers.

0. `LayerType::IntGrid`
1. `LayerType::Entities`
2. `LayerType::Tiles`
3. `LayerType::AutoLayer`

<p align=right><a href=#>&#x1F51D;</a></p>

# Enum class : `ldtk::Dir`

Contains enum values representing all the possible Directions of Level neighbours.

It is used by `ldtk::Level::getNeighbours(const ldtk::Dir&)` and returned by `ldtk::getNeighbourDirection(const Level&)`.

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
using ldtk::FileLoader = std::function<std::unique_ptr<std::streambuf>(const std::string&)>;
```
FileLoader is the type of a function that takes the path of a file as parameter and returns a unique pointer to a standard stream buffer for that file.

This allows to load a Project from a custom source stream (e.g. from a virtual filesystem).

<p align=right><a href=#>&#x1F51D;</a></p>
