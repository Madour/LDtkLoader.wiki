### Class : `ldtk::Level`

###### In file `LDtkLoader/Level.hpp`

A Level represents a single tilemap in the World. It contains one or multiple Layers.

#

#### Properties

- `ldtk::Level::`
  - [`name`](#name)
  - [`uid`](#uid)
  - [`size`](#size)
  - [`position`](#position)
  
---

##### name
```c++
const std::string ldtk::Level::name;
```
Name of the Level.

---

##### uid
```c++
const unsigned int ldtk::Level::uid;
```
Unique identifier of the Level.

---

##### size
```c++
const ldtk::UIntPoint ldtk::Level::size;
```
Size of the Level in pixels.


---

##### position
```c++
const ldtk::IntPoint ldtk::Level::position;
```
Position in pixels of the Level in the World.

#

#### Methods

- `ldtk::Level::`
  - [`allLayers`](#allLayers)
  - [`getLayer`](#getLayer)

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