### In file `LDtkLoader/Enum.hpp`

* Structs
    - [`ldtk::Enum`](#struct--ldtkEnum)
    - [`ldtk::EnumValue`](#struct--ldtkEnumValue)

# Struct : `ldtk::Enum`

* [Fields](#Fields)
* [Methods](#Methods)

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
- [`allTags`](#allTags)

### operator[]

```c++
ldtk::Enum::operator[](const std::string&) const -> const ldtk::EnumValue&
```
Returns the [EnumValue](#struct--ldtkEnumValue) matching the provided name.

If no [EnumValue](#struct--ldtkEnumValue) is found, an `invalid_argument` exception is thrown.

<p align=right><a href=#struct--ldtkEnum>&#x1F51D;</a></p>

### hasIcons

```c++
ldtk::Enum::hasIcons() const -> bool
```
Returns true if the Enum has icons, returns false otherwise.

<p align=right><a href=#struct--ldtkEnum>&#x1F51D;</a></p>

### getIconsTileset

```c++
ldtk::Enum::getIconsTileset() const -> const ldtk::Tileset&
```
Returns the [[Tileset|Tileset#class--ldtkTileset]] used by this Enum's icons.

<p align=right><a href=#struct--ldtkEnum>&#x1F51D;</a></p>

### hasTag

> Inherited from [[TagsContainer|TagsContainer#class--ldtkTagsContainer]]

```c++
ldtk::Enum::hasTag(const std::string&) const -> bool
```
Returns `true` if the Enum contains the given tag, returns `false` otherwise.

<p align=right><a href=#struct--ldtkEnum>&#x1F51D;</a></p>

### allTags

> Inherited from [[TagsContainer|TagsContainer#class--ldtkTagsContainer]]

```c++
ldtk::Enum::allTags() const -> const std::vector<std::string>&
```
Returns a vector containing all the tags in the Enum.

<p align=right><a href=#struct--ldtkEnum>&#x1F51D;</a></p>

# Struct : `ldtk::EnumValue`

* [Fields](#Fields)
* [Methods](#Methods)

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
[[Color|DataTypes#struct--ldtkColor]] of the EnumValue.

### type

```c++
const ldtk::Enum& ldtk::EnumValue::type
```
[Enum](#struct--ldtkEnum) object owning this EnumValue.

Allows to access the name of the [Enum](#struct--ldtkEnum), for example :

```c++
const auto& enum_value = project.getEnum("Items")["SilverSword"];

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
Returns the [[Tileset|Tileset#class--ldtkTileset]] of the icon.

### getIconTextureRect

```c++
ldtk::EnumValue::getIconTextureRect() const -> const ldtk::IntRect&
```
Returns the texture rectangle of this EnumValue's icon.

<p align=right><a href=#>&#x1F51D;</a></p>
