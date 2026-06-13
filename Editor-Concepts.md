# GameComponents and GameObjects
A `GameObject` ("object") is a thing in a level that isn't a tile. `GameObject` extends from `GameComponent` ("component"). A component that is not an object (e.g. `Lock`, `KeyCounterElement`), must be attached to an object (`Door`, `KeyCounter`, respectively). Components are defined in `scripts/components`.

Components must define the following constants:
* `CREATE_PARAMETERS:Array[StringName]`: the parameters that get passed in a dictionary when instantiating the object. It's mostly so that a non-object component can be forced to be created with a reference to its parent and I thought it would be used more but it should probably be written.
* `PROPERTIES:Array[StringName]`: the properties that should be saved with this component when the level is saved. Remember to also mention in `LoadV1to2`.
* `ARRAYS:Dictionary[StringName,Variant]`: the arrays that should be saved with this component when the level is saved. The value should be the type of the array. For base types, use a value of the [`Variant.TYPE`](https://docs.godotengine.org/en/stable/classes/class_%40globalscope.html#enum-globalscope-variant-type) enum. Remember to also mention in `LoadV1to2`.

Additionally, objects must define the following constants:
* `SCENE:PackedScene`: the scene that gets instantiated, under `scenes/objects`, whose root node should be an instance of the object.

When creating a new component, remember to update `Game.COMPONENTS`, `Game.NON_OBJECT_COMPONENTS`, `Game.RECTANGLE_COMPONENTS`, `Game.RESIZABLE_COMPONENTS`, `LoadV1to2.COMPONENTS` and `LoadV1to2.NON_OBJECT_COMPONENTS`, if necessary.

## OtherObjects
These are objects that show up in the other objects search bar. These objects must define the following constants:
* `SEARCH_ICON:Texture2D`: the image that gets shown in the search menu. Should be 32x32.
* `SEARCH_NAME:String`: the name that gets shown in the search menu and that you can search by.
* `SEARCH_KEYWORDS:Array[String]`: the keywords that get shown in the search menu and that you can search by.

# Changes

# Focus

# Quickset

# Playtest

# Play
