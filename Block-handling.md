# Requirements

- Look up by id
  - And back again
- Grouping of blocks
- Looking up of properties
- To be able to go from one block of a set to another by changing a property.
- Properties can be enums, bools or ints (currently).
- 'Static properties' like hardness, solidness etc
- Need to be able to update a block based on its position in the world (e.g. stairs, vines)

# Ideas

- Trait objects

    Wont work due to lack of downcasting and ability to use generics.

- Enum abuse?

    Might not be very efficient but does allow us to match on blocks