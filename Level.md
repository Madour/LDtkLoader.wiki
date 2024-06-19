### In file `LDtkLoader/Level.hpp`

# Class : `ldtk::Level`

A Level represents a single tilemap in the [[World|World#class--ldtkWorld]].
It contains one or multiple [[Layer|Layer#class--ldtkLayer]]s.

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
- [`depth`](#depth)

### world

```c++
const ldtk::World* ldtk::Level::world
```
Pointer to the [[World|World#class--ldtkWorld]] object that contains the Level.

<p align=right><a href=#class--ldtkLevel>&#x1F51D;</a></p>

### name

```c++
const std::string ldtk::Level::name
```
Name of the Level.

<p align=right><a href=#class--ldtkLevel>&#x1F51D;</a></p>

### iid

```c++
const std::string ldtk::Level::iid
```
Unique instance ID of the Level.

<p align=right><a href=#class--ldtkLevel>&#x1F51D;</a></p>

### uid

```c++
const int ldtk::Level::uid
```
Unique identifier of the Level.

<p align=right><a href=#class--ldtkLevel>&#x1F51D;</a></p>

### size

```c++
const ldtk::IntPoint ldtk::Level::size
```
Size of the Level in pixels.

<p align=right><a href=#class--ldtkLevel>&#x1F51D;</a></p>

### position

```c++
const ldtk::IntPoint ldtk::Level::position
```
Position in pixels of the Level relatively to the [[World|World#class--ldtkWorld]].

<p align=right><a href=#class--ldtkLevel>&#x1F51D;</a></p>

### bg_color

```c++
const ldtk::Color ldtk::Level::bg_color
```
Background color of the Level.

<p align=right><a href=#class--ldtkLevel>&#x1F51D;</a></p>

### depth

```c++
const int ldtk::Level::depth
```
Depth of the Level. 0 by default.

<p align=right><a href=#class--ldtkLevel>&#x1F51D;</a></p>

## Methods

- [`allLayers`](#allLayers)
- [`getLayer`](#getLayer)
- [`hasBgImage`](#hasBgImage)
- [`getBgImage`](#getBgImage)
- [`getNeighbours`](#getNeighbours)
- [`getNeighbourDirection`](#getNeighbourDirection)
- [`getField<T>`](#getFieldT)
- [`getArrayField<T>`](#getArrayFieldT)

### allLayers

```c++
ldtk::Level::allLayers() const -> const std::vector<ldtk::Layer>&
```
Returns the vector containing all [[Layer|Layer#class--ldtkLayer]]s of the Level.

<p align=right><a href=#class--ldtkLevel>&#x1F51D;</a></p>

### getLayer

```c++
ldtk::Level::getLayer(const std::string& layer_name) const -> const ldtk::Layer&
```
Returns the [[Layer|Layer#class--ldtkLayer]] matching the given name.

If no [[Layer|Layer#class--ldtkLayer]] is found, an `invalid_argument` exception is thrown.

<p align=right><a href=#class--ldtkLevel>&#x1F51D;</a></p>

### hasBgImage

```c++
ldtk::Level::hasBgImage() const -> bool
```
Returns true if the Level has a background image, returns false otherwise.

<p align=right><a href=#class--ldtkLevel>&#x1F51D;</a></p>

### getBgImage

```c++
ldtk::Level::getBgImage() const -> const ldtk::BgImage&
```
Returns the background image data of the Level. See [[BgImage|BgImage#struct--ldtkBgImage]].

<p align=right><a href=#class--ldtkLevel>&#x1F51D;</a></p>

### getNeighbours

```c++
ldtk::Level::getNeighbours(const Dir&) const -> const std::vector<ref_wrapper<const Level>>&
```
Returns a vector containing all the neighbour Levels placed at the given direction.

<p align=right><a href=#class--ldtkLevel>&#x1F51D;</a></p>

### getNeighbourDirection

```c++
ldtk::Level::getNeighbourDirection(const ldtk::Level& level) const -> ldtk::Dir
```
Get the direction of a neighbour Level. If the given Level is not a neighbour, returns `ldtk::Dir::None`.

See [[Dir|DataTypes#enum--ldtkDir]].

<p align=right><a href=#class--ldtkLevel>&#x1F51D;</a></p>

### getField\<T\>

> Inherited from [[FieldsContainer|FieldsContainer#class--ldtkFieldsContainer]]

```c++
template <FieldType T>
ldtk::Level::getField(const std::string& name) const -> const ldtk::getFieldType<T>&
```
Returns the field matching the given name and type. Returned field can be null.

`T` must be one of the values of the [[FieldType|DataTypes#enum--ldtkFieldType]] enum.

This overload allows to get either single value fields or array fields:

```c++
// get a single value field
const auto& field = entity.getField<ldtk::FieldType::Color>("hair_color");

if (!field.is_null()) {
    // get the field value
    const auto& hair_color = field.value();
}
```

```c++
// get an array field
const auto& array_field = level.getField<ldtk::FieldType::ArrayPoint>("spawns");

// iterate on the array field
for (const auto& field : array_field) {
    if (!field.is_null()) {
        // get the field value
        const auto& point = field.value();
    }
}
```

---

```c++
template <typename T>
ldtk::Level::getField(const std::string& name) const -> const ldtk::Field<T>&
```
Returns the field matching the given name and type. Returned field can be null.

`T` must be one of the following types : `int`, `float`, `bool`, `std::string`, `ldtk::Color`,
`ldtk::IntPoint`, `ldtk::Enum`, `ldtk::FilePath`.

For example, if your Level has a field of type [[Color|DataTypes#struct--ldtkColor]] named "color", you can write :

```c++
const Level& object = ...; // get the Level

// get the field
const auto& field = object.getField<ldtk::Color>("color");

if (!field.is_null()) {
    // get the field value
    const auto& color = field.value();
}
```

<p align=right><a href=#class--ldtkLevel>&#x1F51D;</a></p>

### getArrayField\<T\>

> Inherited from [[FieldsContainer|FieldsContainer#class--ldtkFieldsContainer]]

```c++
template <typename T>
ldtk::Level::getArrayField(const std::string& name) const -> const ldtk::ArrayField<T>&
```
Returns the array field matching the given name and type.

`ldtk::ArrayField<T>` is equivalent to `std::vector<ldtk::Field<T>>` and can be iterated over like
a normal vector. [[Field|Fields#struct--ldtkFieldT]]s can be null.

`T` must be one of the following types : `int`, `float`, `bool`, `std::string`, `ldtk::Color`,
`ldtk::IntPoint`, `ldtk::Enum`, `ldtk::FilePath`.

For example, if your Level has a field of type Array[[Point|DataTypes#struct--ldtkPointT]] named "spawns", you can write :

```c++
const Level& object = ...; // get the Level

// get the field
const auto& array_field = object.getArrayField<ldtk::IntPoint>("spawns");

// iterate on the array field
for (const auto& field : array_field) {
    if (!field.is_null()) {
        // get the field value
        const auto& point = field.value();
    }
}
```

<p align=right><a href=#class--ldtkLevel>&#x1F51D;</a></p>
