The (TagProperties) dock uses a (PropertySheet) to edit CSS styles within the style attribute on the selected tag.

The (CSSPropertySheetItem) forms the architecture of items and editors to make this possible.

For implementation into the IDE, see [TagPropertiesDock].

## Explanation of the architecture

[Element]'s can hold a single attribute to hold all styles, which is shared by all CSS properties applied to this element.

i.e

<tag style="property1 = x; property2 = y;".../>

The property sheet does not know how to handle this.

That is the purpose of this file.

It creates representations of css properties that may be edited by the user,
and provides some editor to the user. The result is captured, formatted into the CSS,
and applied to the tag's style attribute.

The [Element] stores the entire style as a single string, and it is shared by many properties.
When editing it, we must read the current value, interpret it, make the changes, then write it back.

The [StyleAttributeSnapshot] does this work for us. It is a wrapper around the style attribute that reads the
properties and stores them in a map, and converts them to a string to write back.
 
![CSSPropertySheetItem](https://user-images.githubusercontent.com/50697488/181767339-033ca529-f86f-4767-83a0-0c04a8504ca9.png)

## Creating a new editor

Many properties can be accessed directly using a [CSSPropertySheetItem], however if the data type in the control presented to the user is anything other than a string, you're likely going to have to create a new editor to handle the casting

### 1 : Create an editor, with the correct data type and GUI control.

```Kotlin
class CSSColorPropertyEditor(

    /**
    * The item the editor is editing.
    */
    property: CSSPropertySheetItem

) : CSSPropertyEditor<Color>(property, ColorPicker()) {}

```

### 2 : Attach the change listener to the control

This notifies the editor when the user has edited the control

```Kotlin
    init {
        (editor as ColorPicker).valueProperty().addListener(onUserEditedEditor())
    }
```

### 3 : Implement the getters and setters.

> N.B : The value received with the setter may be null.

```Kotlin
    override fun setValue(value: Color?) {
        (editor as ColorPicker).value = value
    }

    override fun getValue() =
        (editor as ColorPicker).value
```

### 4 : Provide an observable value of the editor's value.

The property sheet uses this for update triggers, similar to what we did above for the editor.

```
    override fun getObservableValue() =
        (getEditorEarly() as ColorPicker).valueProperty()
```

### 5 : Provide the CSS compatible result of the editor.

i.e if the control is editing a `Color` object, provide a web safe version of it.

This value will be placed into the css like this :

`css-property: getCSSValue();`

```Kotlin
    override fun getCSSValue(): String =
        (editor as ColorPicker).value.toHex()
```

### 6 : Add an entry to the `CSSPropertyEditorFactory`, found in the same file.

This class is a map of `item > editor`. You'll need to add an entry that declares what CSSPropertyItem's should be edited with your new editor.

If you're not creating an extension of CSSPropertyItem, you can do this by testing it's `type` property in the first 'when' statement :

```Kotlin
...
return when (item.type) {
           Color::class.java -> CSSColorPropertyEditor(item as CSSPropertySheetItem)
...
```

If you're using a custom CSSPropertyItem, you'll add an entry to the second 'when' statement instead.

```Kotlin
else -> when (item) {
            is CSSColorPropertySheetItem -> CSSColorPropertyEditor(item)
```


### The final result of a new editor :

```Kotlin
class CSSColorPropertyEditor(

    property: CSSPropertySheetItem

) : CSSPropertyEditor<Color>(property, ColorPicker()) {

    init {
        (editor as ColorPicker).valueProperty().addListener(onUserEditedEditor())
    }

    override fun setValue(value: Color?) {
        (editor as ColorPicker).value = value
    }

    override fun getValue() =
        (editor as ColorPicker).value

    override fun getCSSValue(): String =
        (editor as ColorPicker).value.toHex()

    override fun getObservableValue() =
        (getEditorEarly() as ColorPicker).valueProperty()
}


```