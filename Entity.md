## Class : `ldtk::Entity`

###### In file `LDtkLoader/Entity.hpp`

Contains data of a single Entity

Note : To get the correct sprite data of the Entity as it is shown in the editor, 
you should use `hasTile` to check if the Entity has a sprite, and then `getTileset` and `getTextureRect` to get the data.  
In case you want to get the Icon of the Entity, you should use `hasIcon`, `getIconTileset` and `getIconTexturePos` to get the data.

#

### Methods

- `ldtk::Entity::`
  - [`getName`](#getName)
  - [`getSize`](#getSize)
  - [`getPosition`](#getPosition)
  - [`getGridPosition`](#getGridPosition)
  - [`getColor`](#getColor)
  - [`getPivot`](#getPivot)
  - [`hasTile`](#hasTile)
  - [`getTileset`](#getTileset)
  - [`getTextureRect`](#getTextureRect)
  - [`hasIcon`](#hasIcon)
  - [`getIconTileset`](#getIconTileset)
  - [`getIconTexturePos`](#getIconTexturePos)
  - [`getField<T>`](#getFieldt)
  - [`getArrayField<T>`](#getArrayFieldt)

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

##### hasTile
```c++
ldtk::Entity::hasTile() const -> bool;
```
Returns true if the Entity has a tile associated to it, returns false otherwise.

---

##### getTileset
```c++
ldtk::Entity::getTileset() const -> const ldtk::Tileset&;
```
Returns the Tileset that contains this Entity's tile.

---

##### getTextureRect
```c++
ldtk::Entity::getTextureRect() const -> ldtk::IntPoint;
```
Returns texture rectangle of this Entity's tile in the Tileset.

---

##### hasIcon
```c++
ldtk::Entity::hasIcon() const -> bool;
```
Returns true if the Entity has an icon associated to it, returns false otherwise.

---

##### getIconTileset
```c++
ldtk::Entity::getIconTileset() const -> const ldtk::Tileset&;
```
Returns the tileset that contains this Entity's icon.

---

##### getIconTexturePos
```c++
ldtk::Entity::getIconTexturePos() const -> ldtk::IntPoint;
```
Returns texture coordinates of the icon in the Tileset.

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
