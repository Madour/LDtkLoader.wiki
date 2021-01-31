## Class : `ldtk::Entity`

###### In file `LDtkLoader/Entity.hpp`

Contains data of a single Entity

#

### Methods

- `ldtk::Entity::`
  - [`getName`](#getName)
  - [`getSize`](#getSize)
  - [`getPosition`](#getPosition)
  - [`getGridPosition`](#getGridPosition)
  - [`getColor`](#getColor)
  - [`getPivot`](#getPivot)
  - [`hasIcon`](#hasIcon)
  - [`getIconTileset`](#getIconTileset)
  - [`getIconTexturePos`](#getIconTexturePos)
  - [`getField<T>`](#getField<T>)
  - [`getArrayField<T>`](#getArrayField<T>)

---

##### getName
```c++
ldtk::Entity::getName() const -> const std::string&;
```
Returns the name of the Entity.

---

##### getSize
```c++
ldtk::Entity::getSize() const -> const ldtk::IntPoint&;
```
Returns the size of the Entity.

---

##### getPosition
```c++
ldtk::Entity::getPosition() const -> const ldtk::IntPoint&;
```
Returns the position in pixels of the Entity.

---

##### getGridPosition
```c++
ldtk::Entity::getGridPosition() const -> const ldtk::IntPoint&;
```
Returns the position in grid coordinates of the Entity.

---

##### getColor
```c++
ldtk::Entity::getColor() const -> const ldtk::Color&;
```
Returns the color of the Entity.

---

##### getPivot
```c++
ldtk::Entity::getPivot() const -> const ldtk::FloatPoint&;
```
Returns the pivot of the Entity, a point from (0.f, 0.f) to (1.f, 1.f).

---

##### hasIcon
```c++
ldtk::Entity::hasIcon() const -> bool;
```
Returns true if the Entity has a tile/icon associated to it, returns false otherwise.

---

##### getIconTileset
```c++
ldtk::Entity::getIconTileset() const -> const ldtk::Tileset&;
```
Returns the tileset that contains this Entity's tile/icon.

---

##### getIconTexturePos
```c++
ldtk::Entity::getIconTexturePos() const -> ldtk::IntPoint;
```
Returns texture coordinates of the tile/icon in the Tileset.

---

##### getField\<T\>
```c++
template <typename T>
ldtk::Entity::getField<T>(const std::string name) const -> const ldtk::Field<T>&;
```
Returns the field matching the given name and type. Returned field can be null.

For example, if your entity has a field of type color named "blood_color", you can do : 

```c++
const auto& field = my_entity.getField<ldtk::Color>("blood_color");
if (!field.is_null()) {
    // do something with field.value()
}
```

---

##### getArrayField\<T\>
```c++
template <typename T>
ldtk::Entity::getArrayField<T>(const std::string name) const -> const ldtk::ArrayField<T>&;
```
Returns the array field matching the given name and type. `ldtk::ArrayField<T>` is actually a `std::vector<ldtk::Field<T>>`
and can be iterated over like a normal vector. Fields can be null.

---
