### In file `LDtkLoader/Level.hpp`

# Class : `ldtk::Level`

A Level represents a single tilemap in the World. It contains one or multiple Layers.

* [Fields](#Fields)
* [Methods](#Methods)

## Fields

- [`world`](#world)
- [`name`](#name)
- [`iid`](#iid)
- [`uid`](#uid)
- [`size`](#size)
- [`position`](#position)
- [`bg_color`](#bg_color)

### world
```c++
const ldtk::World* ldtk::Level::world
```
Pointer to the World object that contains the Level.

<p align=right><a href=#Fields>&#x1F51D;</a></p>

### name
```c++
const std::string ldtk::Level::name
```
Name of the Level.

<p align=right><a href=#Fields>&#x1F51D;</a></p>

### iid
```c++
const std::string ldtk::Level::iid
```
Unique instance ID of the Level.

<p align=right><a href=#Fields>&#x1F51D;</a></p>

### uid
```c++
const int ldtk::Level::uid
```
Unique identifier of the Level.

<p align=right><a href=#Fields>&#x1F51D;</a></p>

### size
```c++
const ldtk::IntPoint ldtk::Level::size
```
Size of the Level in pixels.


<p align=right><a href=#Fields>&#x1F51D;</a></p>

### position
```c++
const ldtk::IntPoint ldtk::Level::position
```
Position in pixels of the Level in the World.

<p align=right><a href=#Fields>&#x1F51D;</a></p>

### bg_color
```c++
const ldtk::Color ldtk::Level::bg_color
```
Background color of the Level.

<p align=right><a href=#Fields>&#x1F51D;</a></p>

## Methods

- [`allLayers`](#allLayers)
- [`getLayer`](#getLayer)
- [`hasBgImage`](#hasBgImage)
- [`getBgImage`](#getBgImage)
- [`getNeighbours`](#getNeighbours)
- [`getNeighbourDirection`](#getNeighbourDirection)

### getLayer
```c++
ldtk::Level::getLayer(const std::string& layer_name) const -> const ldtk::Layer&
```
Returns the Layer matching the given name. If no Layer is found, an `invalid_argument` exception is thrown.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### allLayers
```c++
ldtk::Level::allLayers() const -> const std::vector<ldtk::Layer>&
```
Returns the vector containing all Layers of the Level.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### hasBgImage
```c++
ldtk::Level::hasBgImage() const -> bool
```
Returns true if the Level has a background image, returns false otherwise.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getBgImage
```c++
ldtk::Level::getBgImage() const -> const ldtk::BgImage&
```
Returns the background image data of the Level.

See [[BgImage]].

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getNeighbours
```c++
ldtk::Level::getNeighbours(const ldtk::Dir& direction) const -> const std::vector<const ldtk::Level*>&
```
Returns a vector of **pointers** to all the neighbour Levels placed at the given direction.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getNeighbourDirection
```c++
ldtk::Level::getNeighbourDirection(const ldtk::Level& level) const -> ldtk::Dir
```
Get the direction of a neighbour Level. If the given Level is not a neighbour, returns `ldtk::Dir::None`.

See [[Dir|DataTypes#enum-class--ldtkDir]].

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getField\<T>
```c++
template <typename T>
ldtk::Level::getField<T>(const std::string& name) const -> const ldtk::Field<T>&
```
Returns the field matching the given name and type. Returned field can be null.

`T` can either be a `ldtk::FieldType` value, or one of the following types: `int`, `float`, `bool`, `std::string`, `ldtk::Color` , `ldtk::Point`, `ldtk::Enum`, `ldtk::FilePath`.

For example, if your entity has a field of type color named "hair_color", you can either do :

```c++
const auto& field = my_entity.getField<ldtk::Color>("hair_color")
if (!field.is_null()) {
    // do something with field.value()
}
```

or

```c++
const auto& field = my_entity.getField<ldtk::FieldType::Color>("hair_color")
if (!field.is_null()) {
    // do something with field.value()
}
```

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getArrayField\<T>
```c++
template <typename T>
ldtk::Level::getArrayField<T>(const std::string& name) const -> const ldtk::ArrayField<T>&
```
Returns the array field matching the given name and type. `ldtk::ArrayField<T>` is actually a `std::vector<ldtk::Field<T>>`
and can be iterated over like a normal vector. Fields can be null.

`T` can be one of the following types: `int`, `float`, `bool`, `std::string`, `ldtk::Color` , `ldtk::Point`, `ldtk::Enum`, `ldtk::FilePath`.

<p align=right><a href=#Methods>&#x1F51D;</a></p>
