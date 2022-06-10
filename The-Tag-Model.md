
> This page is Deprecated. JSoup is now used in place of the Tag Model.
____
> This page is Deprecated. JSoup is now used in place of the Tag Model.
____
> This page is Deprecated. JSoup is now used in place of the Tag Model.
____



HTML Designer models a HTML document tag-by-tag with a custom proprietary representation.

# Tags

The programme uses an object to represent each xml `Tag` found in a HTML document. It stores properties about the tag, such as it's styles, classes, ID, inner content, children and parent.

The `serialize` or `toString` method on any `tag` will transform this information into text in the following format :

```
<[name] ID="[ID]" [config] class="[cssClasses]" style="[styles]">
[content]
[children]
</[name]>
```

> Note that optional items in the output string are only added if the data for it as present.
>
> i.e A tag with no styles will never result in `style=""`

You'll note that the tag will automatically serialize it's children too, meaning the operation is recursive.

Since `HTML` is also a tag, simply invoking `serialize` or `toString` on the `HTML` document itself will traverse the tree and convert it all to text. 

The HTML tag adds some extra behaviour on it's serialization: 
 - The model will be injected within a HTML:5 boilerplate
 - The generated HTML string will be parsed and validated by [Jsoup](https://github.com/jhy/jsoup) (Just to be safe).
 - Jsoup's object model will be cached inside of the `HTML` tag object, but will not be saved to disk. This gives easy entry to performing jsoup operations with the export, such as sanitisation.

# The Tag Model

The `Tag Model` is a linked-hierarchy tree data structure of Tag objects, starting at the `html` tag.

As mentioned, tags have a bi-directional link - an automatic reference to their parent and to their children. This makes improves the ability to navigate and mutate the structure. 

The `Tag` API contains methods for mutating this structure in many ways, such as adding children,

