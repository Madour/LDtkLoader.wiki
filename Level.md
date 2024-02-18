## Class : `ldtk::Level`

###### In file `LDtkLoader/Level.hpp`

A Level represents a single tilemap in the World. It contains one or multiple Layers.

#

* [Properties](#Properties)
* [Methods](#Methods)

#

### Properties

- `ldtk::Level::`
  - [`world`](#world)
  - [`name`](#name)
  - [`ìid`](#iid)
  - [`uid`](#uid)
  - [`size`](#size)
  - [`position`](#position)
  - [`bg_color`](#bg_color)
  
---

#### world
```c++
const ldtk::World* ldtk::Level::world;
```
Pointer to the World object that contains the Level.


##### name
```c++
const std::string ldtk::Level::name;
```
Name of the Level.

---

##### iid
```c++
const std::string ldtk::Level::iid;
```
Unique instance ID of the Level.

---

##### uid
```c++
const int ldtk::Level::uid;
```
Unique identifier of the Level.

---

##### size
```c++
const ldtk::IntPoint ldtk::Level::size;
```
Size of the Level in pixels.


---

##### position
```c++
const ldtk::IntPoint ldtk::Level::position;
```
Position in pixels of the Level in the World.

---

##### bg_color
```c++
const ldtk::Color ldtk::Level::bg_color;
```
Background color of the Level.

#

### Methods

- `ldtk::Level::`
  - [`allLayers`](#allLayers)
  - [`getLayer`](#getLayer)
  - [`hasBgImage`](#hasBgImage)
  - [`getBgImage`](#getBgImage)
  - [`getNeighbours`](#getNeighbours)
  - [`getNeighbourDirection`](#getNeighbourDirection)

---

##### getLayer
```c++
ldtk::Level::getLayer(const std::string& layer_name) const -> const ldtk::Layer&;
```
Returns the Layer matching the given name. If no Layer is found, an `invalid_argument` exception is thrown.

---

##### allLayers
```c++
ldtk::Level::allLayers() const -> const std::vector<ldtk::Layer>&;
```
Returns the vector containing all Layers of the Level.

---

##### hasBgImage
```c++
ldtk::Level::hasBgImage() const -> bool;
```
Returns true if the Level has a background image, returns false otherwise.

---

##### getBgImage
```c++
ldtk::Level::getBgImage() const -> const ldtk::BgImage&;
```
Returns the background image data of the Level : image path, position, scale and crop.

---

##### getNeighbours
```c++
ldtk::Level::getNeighbours(const ldtk::Dir& direction) const -> const std::vector<const ldtk::Level*>&;
```
Returns a vector of **pointers** to all the neighbour Levels placed at the given direction.

---

##### getNeighbourDirection
```c++
ldtk::Level::getNeighbourDirection(const ldtk::Level& level) const -> ldtk::Dir;
```
Get the direction of a neighbour Level. If the given Level is not a neighbour, returns `ldtk::Dir::None`.

---

##### getField\<T\>
```c++
template <typename T>
ldtk::Level::getField<T>(const std::string& name) const -> const ldtk::Field<T>&;
```
Returns the field matching the given name and type. Returned field can be null.

`T` can either be a `ldtk::FieldType` value, or one of the following types: `int`, `float`, `bool`, `std::string`, `ldtk::Color` , `ldtk::Point`, `ldtk::Enum`, `ldtk::FilePath`.

For example, if your entity has a field of type color named "hair_color", you can either do :

```c++
const auto& field = my_entity.getField<ldtk::Color>("hair_color");
if (!field.is_null()) {
    // do something with field.value()
}
```

or

```c++
const auto& field = my_entity.getField<ldtk::FieldType::Color>("hair_color");
if (!field.is_null()) {
    // do something with field.value()
}
```

---

##### getArrayField\<T\>
```c++
template <typename T>
ldtk::Level::getArrayField<T>(const std::string& name) const -> const ldtk::ArrayField<T>&;
```
Returns the array field matching the given name and type. `ldtk::ArrayField<T>` is actually a `std::vector<ldtk::Field<T>>`
and can be iterated over like a normal vector. Fields can be null.

`T` can be one of the following types: `int`, `float`, `bool`, `std::string`, `ldtk::Color` , `ldtk::Point`, `ldtk::Enum`, `ldtk::FilePath`.

---
