---
title: EntityCollection3D
layout: default
mcrf:
  objects:
    - EntityCollection3D
  diataxis: reference
  source: generated
  verified: 0.6.0
  verified_commit: ""
---

# EntityCollection3D

{% raw %}Collection of Entity3D objects: a Viewport3D's entities, or an Entity3D's children.

Supports the list operations of the 2D EntityCollection: indexing (negative indices count from the end),
slicing (get, assign, delete), len(), iteration, membership tests, +, +=, append, extend, insert,
remove, pop, clear, index, count and find.
An entity is in one such collection at most once: every add moves it here, out of its old
collection. Adding an entity to its own children, or to a descendant's, raises ValueError.

entities[key: int | slice] -> Entity3D | list[Entity3D]: IndexError when an index is out of range.

Example:
    viewport.entities.append(entity)
    for entity in viewport.entities:
        print(entity.pos){% endraw %}

## Methods

### `append(entity: Entity3D) -> None`

{% raw %}append(entity: Entity3D) -> None

Add an entity to the end of the collection, moving it out of any collection it is in.
Raises ValueError if it would be its own ancestor (children).{% endraw %}

### `clear() -> None`

{% raw %}clear() -> None

Remove every entity, detaching each as remove() does.{% endraw %}

### `count(entity: Entity3D) -> int`

{% raw %}count(entity: Entity3D) -> int

Count occurrences of entity in the collection.{% endraw %}

### `extend(iterable: Iterable[Entity3D]) -> None`

{% raw %}extend(iterable: Iterable[Entity3D]) -> None

Add all entities from an iterable, validated first, each moved here. Raises TypeError for
a non-Entity3D item, ValueError for a duplicate or an ancestor (children).{% endraw %}

### `find(name: str) -> Entity3D | list[Entity3D] | None`

{% raw %}find(name: str) -> Entity3D | list[Entity3D] | None

Find entities by name. Returns a single entity for an exact match (None if absent), or a
list for wildcard patterns: 'prefix*', '*suffix', '*substring*'.{% endraw %}

### `index(entity: Entity3D) -> int`

{% raw %}index(entity: Entity3D) -> int

Return index of first occurrence of entity. Raises ValueError if absent.{% endraw %}

### `insert(index: int, entity: Entity3D) -> None`

{% raw %}insert(index: int, entity: Entity3D) -> None

Insert entity at index. Like list.insert(), indices past the end append; a member moves.{% endraw %}

### `pop(index: int = -1) -> Entity3D`

{% raw %}pop(index: int = -1) -> Entity3D

Remove and return entity at index (default: last). Raises IndexError if empty or out of range.{% endraw %}

### `remove(entity: Entity3D) -> None`

{% raw %}remove(entity: Entity3D) -> None

Remove first occurrence of entity from the collection. Raises ValueError if absent.{% endraw %}
