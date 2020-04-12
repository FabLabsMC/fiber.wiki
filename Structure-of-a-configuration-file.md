As intermediary for configuration files, fiber uses a tree called the IR (_immediate representation_). The IR contains all information about your configuration: the structure, names, values, metadata, everything.

Let's first take a look at how such a tree is built. Later we will see how fiber can interact with your IR and how others can interact with it.

## Building the IR

Suppose we're making a small mod: it has a feature named `op_feature` some server owners may want to disable, and some visual elements the user may want to tweak. All of our visual elements go in a category 'gui', making the configuration easy to navigate.

A JSON representation of this configuration may look like this:

```json
{
  "gui": {
    "flickering_lights": false,
    "space_between_buttons": 10,
    "title": "Config"
  },
  "op_feature": false
}
```

Let's get around to specifying the same configuration, but using fiber's IR!

### Using builders

Builders are the primary way to compose an IR. Everything starts with a `ConfigTreeBuilder`:

```java
ConfigBranch.builder() // Naming hasn't been the easiest issue to overcome in fiber's development.
...
```

Now, we want to add our first entry: `op_feature`. It is of type `boolean`, is named `op_feature` and has a default value of `false`.
Primitive values like these are called scalar values. The other type is 'aggregate', which are values like collections and arrays.

We can declare a node like `op_feature` by using `withValue`. This method must take a name, and the default value:
```java
ConfigBranch.builder()
    .withValue("op_feature", false)
...
```

> If your setting doesn't have a default value, pass the type instead:
> `.withValue("op_feature", Boolean.class)`

and that's it for `op_feature`: we gave fiber everything it needs to know about. A name, a default value, and the type which it was able to infer from the default value. Of course, we can add more metadata to it such as comments, listeners, etc. We'll look into that later!

Next up is the `gui` category: in the IR, this is called a branch. We can 'start' one by using `fork(String name)`:
```java
...
    .fork("gui")
...
```
`fork` will return an entirely new `ConfigTreeBuilder`, one which we can add everything in the `gui` category to - and then return to our root builder.

Just as with `op_feature`, let's add `flickering_lights`, `space_between_buttons`, and `title`:

```java
...
    .fork("gui")
    .withValue("flickering_lights", false)
    .withValue("space_between_buttons", 10)
    .withValue("title", "Config")
    .finishBranch()
...
```

`finishBranch` tells the builder "I'm done with gui, take me back!". It returns the original builder you made.

All done! Just build the entire thing using `build()`, and save the return value in a variable:

```java
ConfigBranch root = ConfigTree.builder()
        .withValue("op_feature", false)
        .fork("gui")
        .withValue("flickering_lights", false)
        .withValue("space_between_buttons", 10)
        .withValue("title", "Config")
        .finishBranch()
        .build();
```