### In file `LDtkLoader/Enum.hpp`

* Structs
    - [`ldtk::Enum`](#struct--ldtkEnum)
    - [`ldtk::EnumValue`](#struct--ldtkEnumValue)

# Struct : `ldtk::Enum`

## Fields

### name

```c++
const std::string ldtk::Enum::name
```
Name of the Enum.

### uid

```c++
const int ldtk::Enum::uid
```
Unique identifier of the Enum.

<p align=right><a href=#>&#x1F51D;</a></p>

## Methods

- [`operator[]`](#operator)
- [`hasIcons`](#hasIcons)
- [`getIconsTileset`](#getIconsTileset)
- [`hasTag`](#hasTag)
- [`getTags`](#getTags)

### operator[]

```c++
ldtk::Enum::operator[](const std::string&) const -> const ldtk::EnumValue&
```
Returns the EnumValue matching the provided name. If no EnumValue is found, an `invalid_argument` exception is thrown.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### hasIcons

```c++
ldtk::Enum::hasIcons() const -> bool
```
Returns true if the Enum has icons, returns false otherwise.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getIconsTileset

```c++
ldtk::Enum::getIconsTileset() const -> const ldtk::Tileset&
```
Returns the Tileset used by this Enum's icons.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### hasTag

```c++
ldtk::Enum::hasTag(const std::string&) const -> bool
```
Returns true if the Enum has the given tag, returns false otherwise.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

### getTags
```c++
ldtk::Enum::getTags() const -> const std::vector<std::string>&
```
Returns a vector containing all tags of the Enum.

<p align=right><a href=#Methods>&#x1F51D;</a></p>

# Struct : `ldtk::EnumValue`

## Fields

### name

```c++
const std::string ldtk::EnumValue::name
```
Name of the EnumValue.

### color

```c++
const ldtk::Color ldtk::EnumValue::color
```
Color of the EnumValue.

### type

```c++
const ldtk::Enum& ldtk::EnumValue::type
```
Enum object owning this EnumValue.

Allows to access the name of the Enum, for example :
```c++
const auto& enum_type = project.getEnum("Items");
// ....
const auto& enum_value = enum_type["SilverSword"];

std::cout << enum_value.type.name;
// output: Items
```

<p align=right><a href=#>&#x1F51D;</a></p>

## Methods

### hasIcon

```c++
ldtk::EnumValue::hasIcon() const -> bool
```
Returns true if the EnumValue has an icon, returns false otherwise.

### getIconTileset

```c++
ldtk::EnumValue::getIconTileset() const -> const ldtk::Tileset&
```
Returns the Tileset of the icon.

### getIconTextureRect

```c++
ldtk::EnumValue::getIconTextureRect() const -> const ldtk::IntRect&
```
Returns the texture rectangle of this EnumValue's icon.

<p align=right><a href=#>&#x1F51D;</a></p>
