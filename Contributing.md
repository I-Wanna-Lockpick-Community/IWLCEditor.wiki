# How to get started
- Get [Godot](https://godotengine.org/download/)
- Clone the repository.
- If you don't know what that means:
  - Get [Github Desktop](https://desktop.github.com/download/)
  - In GitHub Desktop: Add -> Clone Repository -> URL -> `I-Wanna-Lockpick-Community/IWLCEditor`
- Import the project in godot. It's looking for the `project.godot` file.
- For each meaningful change you make, make a **commit** with a reasonable name. See the history for (bad) examples.
- When you're done with everything you wanted to do, **push to origin**, then make a **pull request**. We'll check your changes and fix things if necessary.

# How to read this
Properties/functions are described in `monospace blocks`. A property `Foo.bar` means a property named "bar" in a class named "Foo", which can be found in the file "foo.gd", in some folder. You can search by file name in the File System widget in godot, or by any other way you know how to. A `.tscn`, instead, is a filename, referring to a godot [scene](https://docs.godotengine.org/en/stable/getting_started/step_by_step/nodes_and_scenes.html). There are other exceptions but they should be obvious from context.

# Help, I don't understand something!
- Try reading the code.
  - If you need to implement something and don't know how, try to figure out how something else does something similar.
  - If you don't know what something does, read its code.
  - If you don't know how something is used, search for mentions of it in files.
  - If a piece of code is hard to figure out, leave a comment once you figure it out to make it easier for the next person.
  - If you're worried about writing a comment that isn't useful or succinct or accurate or whatever, don't worry, it'll get caught in the pull request.
- Try reading the wiki.
  - Hi! You're doing that! Good job
  - Concepts and processes are explained here.
  - If it's confusing and not on the wiki, try writing it on the wiki.
  - If you're worried about writing an article/section that isn't useful or succinct or accurate or whatever, you can ask `@_apia_` about it on the discord to check it.
- Try looking it up.
  - There are ways to find information on the internet, especially if your query is about git or godot or programming. Finding information on the internet is a very important skill for programming in general.
- Try asking on the discord.
  - `@_apia_` is usually available for questions, but you can ask even if they're offline and maybe someone else will know the answer.

# How to define a mod (easy)
- Add a mod in `Mods.mods`. The array is for possible problems in problem detection. Start with an empty array.
- Put the mod in `SelectMods.ModTree`.
- For every mechanic you make:
  - Define a problem in the mod's problems list. Problem detection is the process to make sure your level doesn't still use a mod's mechanics if you decide to remove the mod.
  - Check for the problem in `FindProblems.findProblems()`
  - Set the text for the problem in `ProblemDisplay.getProblemName()`

# How to add a property to a GameComponent (medium)
Within the component's code:
- Make a variable

To make it save:
- Add the variable's name to `PROPERTIES`
- Increment `Saving.FILE_FORMAT_VERSION` if it hasn't been already for the upcoming version
- Add an injector at the start of `LoadV1toCurrent.loadFile()`. Like, one of the things that check the `formatVersion`. You'll figure it out

User interface:
- In `focusDialog.tscn`, add a button or whatever in a reasonable place. (You'll probably want to enable the button's Toggle Mode)
- Add a receiver method in the relevant dialog.
- Connect the `toggled` signal of the button (or the `valueSet` signal of a `NumberEdit` or the `select` signal of a `Selector`) to the receiver method.
- In `focus()` of the relevant dialog (or `focusComponent()` if it's a component), add a thing that sets the button/whatever's value to that of the object/component.
- Set its visibility there if it depends on the state of the object.
- If the visibility depends on a mod being active, put a check in `changedMods()`.
- If it depends on both, put it in both, but know that `main.focused`/`main.componentFocused` aren't guaranteed to be the component you're looking for (or to be non-null at all), so you'd have to check that.

Hotkey (not necessary but nice to have):
- Add an action in Project Settings -> Input Map. Make sure to follow the naming conventions you see there, and drag it to be near related hotkeys in the list.
- You don't have to set a default keybind for it if you don't want to.
- Implement the hotkey in the relevant dialog's `receiveKey()` method.
- Add a `hotkeySetting` for it in `settingsMenu.tscn`. Just duplicate one of the preexisting ones and configure it.

Hotkey explainer:
- Add the `explained` group to the button.
- Add metadata named "explanation" to the button, and put a `ControlExplanation` in it.
- Each element in the Hotkeys array will replace one `%s` in the explanation.

# How to add a color (easy)
In `game.gd`:
- increment `COLORS`
- add to the end of `COLOR`
- add name to the end of `COLOR_NAMES`
- add color defaults to the end of `DEFAULT_HIGH`, `BRIGHT_HIGH`, etc. If the color is textured, these define the debris particle colors
- add a default quickset pattern to `ColorQuicksetSetting.DEFAULT_MATCHES`. This should be unique from the others and reasonably easily activated by a left hand on a qwerty keyboard in resting position. The characters of the combination should be in alphabetical order.

Add to `Mods.colors()`. The ordering does not matter. UIs check this to see what colors are currently available

## Textured Colors (medium)
Add number of animation frames in `ColorsTextureLoader.colorFrames()`, if more than 1. Should be a factor of 12<br>
For door and lock textures:
- add to `Game.NONFLAT_COLORS` and `Game.TEXTURED_COLORS`
- If animated, add to `Game.ANIMATED_COLORS`
- If textures should tile, add to `Game.TILED_TEXTURE_COLORS`
- Assets (where [color] should be replaced with your `Game.COLOR_NAMES` in lowercase):
  - add textures to `res://assets/game/colorTexture/[color][frame index, if animated].png`
  - add glitch textures to `res://assets/game/door/glitch/[color].png`
  - add lock glitch textures to `res://assets/game/lock/fill/[locksize]glitch/[color].png`

For key textures:
- add to `KeyBulk.TEXTURED_COLORS`
- Assets (where [color] should be replaced with your `Game.COLOR_NAMES` in lowercase):
  - add key and glitch textures to `res://assets/game/key/[color]/`
  - Add default match key combination to `ColorQuicksetSetting.DEFAULT_MATCHES`

## Shader Colors (hard)
- Add to `Game.NONFLAT_COLORS`.
- add cases for it in `Door.drawDoor()` and `Lock.drawLock()`. Choose a reasonable canvas item (RID) to draw it with; note that each canvas item can only have one shader, and one set of shader instance parameters.
- Make the shader, attach it to a material (put these in `res://resources/`), and add a constant for it in `game.gd`.
- Apply the material to your canvas item using `RenderingServer.canvas_item_set_material`.

If possible, avoid using shader instance parameters, because there is a limit to amount of instances*parameters that depends on the machine running it that is stupidly low for some machines and still pretty annoying for others.<br>
If you've never made a shader before, [this tutorial](https://docs.godotengine.org/en/stable/tutorials/shaders/your_first_shader/your_first_2d_shader.html) is decent. Good luck!