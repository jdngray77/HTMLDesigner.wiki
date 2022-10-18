HTML Designer contains a dynamic key binding system.

Events in the editor can be bound and customised at will, and the custom key configurations are stored within the [config registry].

# Default key bindings

# A key binding

Within the configuration, the key bindings are stored in text in the following format :

`[TARGET],[MAC],[WINDOWS],[LINUX];`

For example :

`EDITOR_NEXT,Alt+Tab,Alt+Tab,Alt+Tabs;`

`EDITOR_REQUEST_CLOSE,Meta+W,Ctrl+W,Ctrl+W;`

`Menu > HTML Designer > Run a Task...,Meta+Shift+A,Ctrl+Shift+A,Ctrl+Shift+A;`

## `TARGET`

Target is the destination trigger of the key combination. This system supports either a menu item or a key event (see below).

### Menu target

For menu items, the target is specified as a path traversing the menu bar by text. The path starts with '`Menu > `', followed by the text found within the menu, submenu's and the target item, with each sub menu separated with '` > `'.

For example :

`Menu > Editor > Save`, and `Menu > HTML Designer > Debug > IDE > Throw and exception`.

Menu item key bindings are assigned into JavaFX as accellerators through [`MenuItem.accellerator`](). This causes the key binding to be displayed on the MenuBar, and provides user feedback when pressed if supported.

### Enumerated key events

For global events triggered by key bindings, the name of the enumerated event is the target.

For example : 

`EDITOR_REQUEST_CLOSE`, or `EDITOR_NEXT`

## Mac, Windows, Linux

Users of different platforms will expect different key combinations, so this standard accepts different combinations for Mac OS, Linux, and Windows. The IDE will determine which to use when loading the configuration.

# Key Event bindings

Some key bindings may not be desired to be a menu bar item, and for these cases an event system is implemented.

The [KeyBindings]() file contains an enumeration of events, which can be triggered on a key binding. Systems within the IDE can listen for these events to trigger an action.

For example, the [EditorManager]() uses `CMD+TAB` to switch to the next editor. To do so, it enumerates an event, `EDITOR_NEXT`, then binds that event to the binding in the config 

`EDITOR_NEXT,Alt+Tab,Alt+Tab,Alt+Tab;`

Then, to trigger the editor switching the [EditorManager]() binds to the event

```Kotlin
bindKey(KeyBindings.KeyEvent.EDITOR_NEXT) { nextEditor() }
```

These key bindings are assigned into JavaFX as accellerators through the main scene.

To summarise, to create a global key event : 

1. Create an enumeration in the [KeyBindings]()
2. Create a key binding that will trigger it in the [Config]()
3. Bind your code to the event in your system.

# Static bindings

Objects within the editor may bind to key events at anytime after boot, such as an [Editor]() when it is created. 

However, there are many static systems in the IDE that may want key bindings too. These static systems are only created once so initialisers cannot be used to bind to key configure bindings the bindings will not be re-configured if the IDE is soft restarted.

```Kotlin
// i.e this is bad
init {
    bindKey(...) {...}
}
```

To solve this issue, use the [KeybindingListener]() interface on static systems (object classes) that use key event bindings.

```Kotlin
object EditorManager : KeybindingListener {

    override fun bindKeybindings() {
        bindKey(KeyBindings.KeyEvent.EDITOR_REQUEST_CLOSE) { activeEditor()?.requestClose() }
        ...
    }

  ...
}
```



