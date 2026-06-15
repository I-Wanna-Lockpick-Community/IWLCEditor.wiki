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
Anything the level creator does in the editor that can be undoed is managed by `Changes`. Changes are kept in a stack-like thing, where a change's `do()` and `undo()` methods define what happens as the pointer (`Changes.stackPosition`) moves forward and backwards throughout the stack. Changes stores references to GameComponents by id instead of by direct reference, since if you undo to before something is created then it has to be recreated if you redo back. To add a change, use `Changes.addChange(Changes.<change type>.new(<args>)`, where change type is the name of one of the types that extend `Changes.Change`.

Similarly, things that happen while playing a level is managed by `GameChanges`. They work pretty much the same; use `GameChanges.addChange(GameChanges.<change type>.new(<args>))` to add a GameChange.

When an undo/redo happens, all changes will be rolled back/forward to the nearest `UndoSeparator` in the stack. To add an `UndoSeparator`, call `<Changes or GameChanges>.bufferSave()`. Call this after each "bundle" of changes.

Changes and GameChanges will probably be rewritten to store things as arrays and operate on them with dedicated functions instead of the current object oriented model, for v1.1.

# Focus

# Quickset

# Playtest

# Play
