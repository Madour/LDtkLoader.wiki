### In file `LDtkLoader/defs/FieldDef.hpp`

* Enums
    - [`ldtk::FieldType`](#enum-class--FieldType)

* Struct and classes
    - [`ldtk::FieldDef`](#class--ldtkFieldDef)

* Types
    - [`ldtk::getFieldType<T>`](#type--ldtkGetFieldTypeT)

### In file `LDtkLoader/Field.hpp`

* Struct and classes
    - [`ldtk::Field<T>`](#struct--ldtkFieldT)
    - [`ldtk::ArrayField<T>`](#struct--ldtkFieldT)

---

# Enum class : `ldtk::FieldType`

Contains enum values representing all the possible types of a Field.

0. Int
1. Float
2. Bool
3. String
4. Color
5. Point
6. Enum
7. FilePath
8. EntityRef
9. ArrayInt
10. ArrayFloat
11. ArrayBool
12. ArrayString
13. ArrayColor
14. ArrayPoint
15. ArrayEnum
16. ArrayFilePath
17. ArrayEntityRef

These enum values can be used to get a field from an Entity:

```c++
const auto& field_value = entity.getField<ldtk::FieldType::ArrayEntityRef>();
// The field_value variable will be a ldtk::ArrayField<ldtk::EntityRef>
```

# Class : `ldtk::FieldDef`

## Fields

### type

```c++
ldtk::FieldType ldtk::FieldDef::type;
```
Type of the Field defined by the FieldDef.

### name

```c++
std::string ldtk::FieldDef::name;
```
Name of the Field defined by the FieldDef.

# Type : `ldtk::getFieldType<T>`

> Mainly for internal use
```c++
template<FieldType T>
using getFieldType = typename field_type_from_enum_<T>::type;
```

Utility used to get the underlying type from a FieldType enum value.

For example, to get the underlying type of a `ldtk::FieldType::ArrayColor` field, you can use `ldtk::getFieldType<ldtk::FieldType::ArrayColor>`.

# Struct : `ldtk::Field<T>`

## Methods

### is_null

```c++
constexpr ldtk::Field::is_null() const -> bool
```
Returns true if the Field is optional and does not hold a value, returns false otherwise.

### value

```c++
constexpr value() const -> const T&
```
Returns the value of the field.

### value_or

```c++
constexpr value_or(T&& value) const -> const T&
```
If the Field holds a value, returns it; if the Field is null, returns the value provided as parameter.

# Struct : `ldtk::ArrayField<T>`

`ldtk::ArrayField<T>` inherits from `std::vector<ldtk::Field<T>>`, which means it is a vector that contains `ldtk::Field<T>` objects. Regular `std::vector` methods can be used.
