### In file `LDtkLoader/DataTypes.hpp`

* Structs and classes:
    * [`ldtk::Point<T>`](#struct-ldtkpointt)
    * [`ldtk::Rect<T>`](#struct-ldtkrectt)
    * [`ldtk::NineSliceBorders`](#struct-ldtkninesliceborders)
    * [`ldtk::Color`](#struct-ldtkcolor)
    * [`ldtk::IntGridValue`](#struct-ldtkintgridvalue)

# struct ldtk::Point\<T>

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

# struct ldtk::Rect\<T>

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

# struct ldtk::NineSliceBorders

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

# struct ldtk::Color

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

# struct ldtk::IntGridValue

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
