### In file `LDtkLoader/containers/TagsContainer.hpp`

# Class : `ldtk::TagsContainer`

Base class for objects that can be tagged. Tags are strings.

## Methods

### hasTag

```c++
ldtk::TagsContainer::hasTag(const std::string&) const -> bool
```
Returns `true` if the TagsContainer contains the given tag, returns `false` otherwise.

### allTags

```c++
ldtk::TagsContainer::allTags() const -> const std::vector<std::string>&
```
Returns a vector containing all the tags in the TagsContainer.

<p align=right><a href=#class--ldtkTagsContainer>&#x1F51D;</a></p>
