### In file `LDtkLoader/Entity.hpp`

# Class : `ldtk::Entity`

Represents an Entity instance.

Note : To get the correct sprite data of the Entity as it is shown in the editor,
you should use `hasSprite` to check if the Entity has a sprite, and then `getTileset` and `getTextureRect` to get the texture data.

## Fields

- [`iid`](#iid)

### iid
```c++
const std::string ldtk::Entity::iid
```
Unique instance ID of the Entity.

<p align=right><a href=#Fields>&#x1F51D;</a></p>

## Methods

- [`getName`](#getName)
- [`getSize`](#getSize)
- [`getColor`](#getColor)
- [`getPosition`](#getPosition)
- [`getGridPosition`](#getGridPosition)
- [`getWorldPosition`](#getWorldPosition)
- [`getPivot`](#getPivot)
- [`hasSprite`](#hasSprite)
- [`getTexturePath`](#getTexturePath)
- [`getTextureRect`](#getTextureRect)
- [`hasNineSlice`](#hasNineSlice)
- [`getNineSliceBorders`](#getNineSliceBorders)
- [`hasTag`](#hasTag)
- [`getTags`](#getTags)
- [`allFields`](#allFields)
- [`getField<T>`](#getFieldT)
- [`getArrayField<T>`](#getArrayFieldT)

### getName
```c++
ldtk::Entity::getName() const -> const std::string&
```
Returns the name of the Entity.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getSize
```c++
ldtk::Entity::getSize() const -> const ldtk::IntPoint&
```
Returns the size in pixels of the Entity.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getColor
```c++
ldtk::Entity::getColor() const -> const ldtk::Color&
```
Returns the color of the Entity.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getPosition
```c++
ldtk::Entity::getPosition() const -> const ldtk::IntPoint&
```
Returns the position in pixels of the Entity relative to the parent Layer.

If the layer has an offset different than (0, 0), the layer's total offset should be added to get the position in pixels relative to the parent Level :

```c++
auto entity_level_pos = entity.getPosition() + entity.layer->getOffset();
```

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getGridPosition
```c++
ldtk::Entity::getGridPosition() const -> const ldtk::IntPoint&
```
Returns the position in grid coordinates of the Entity.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getGridPosition
```c++
ldtk::Entity::getGridPosition() const -> const ldtk::IntPoint&
```
Returns the computed position in pixels of the Entity relative to the World.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getPivot
```c++
ldtk::Entity::getPivot() const -> const ldtk::FloatPoint&
```
Returns the pivot of the Entity, a point from (0.f, 0.f) to (1.f, 1.f).

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### hasSprite
```c++
ldtk::Entity::hasSprite() const -> bool
```
Returns true if the Entity has a sprite associated to it, returns false otherwise.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getTexturePath
```c++
ldtk::Entity::getTexturePath() const -> const std::string&
```
Returns the path to the texture of the sprite. Returns an empty string if the Entity has no sprite.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getTextureRect
```c++
ldtk::Entity::getTextureRect() const -> const ldtk::IntRect&
```
Returns the texture rectangle of this Entity's sprite.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### hasNineSlice

```c++
ldtk::Entity::hasNineSlice() const -> bool
```
Returns true if the Entity's sprite has a 9-slices scaling, returns false otherwise.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getNineSliceBorders

```c++
ldtk::Entity::getNineSliceBorders() const -> const ldtk::NineSliceBorders&
```
Returns the Entity's 9-slices borders. See [[NineSliceBorders|DataTypes#struct--ldtkNineSliceBorders]].

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### hasTag

```c++
ldtk::Entity::hasTag(const std::string&) const -> bool
```
Returns true if the Entity has the given tag, returns false otherwise.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getTags
```c++
ldtk::Entity::getTags() const -> const std::vector<std::string>&
```
Returns a vector containing all tags of the Entity.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getField\<T\>
```c++
template <typename T>
ldtk::Entity::getField<T>(const std::string& name) const -> const ldtk::Field<T>&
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

### getArrayField\<T\>
```c++
template <typename T>
ldtk::Entity::getArrayField<T>(const std::string& name) const -> const ldtk::ArrayField<T>&
```
Returns the array field matching the given name and type. `ldtk::ArrayField<T>` is actually a `std::vector<ldtk::Field<T>>`
and can be iterated over like a normal vector. Fields can be null.

`T` can be one of the following types: `int`, `float`, `bool`, `std::string`, `ldtk::Color` , `ldtk::Point`, `ldtk::Enum`, `ldtk::FilePath`.

<p align=right><a href=#Methods>&#x1F51D;</a></p>
