Fiber builds around an IR, or immediate representation. It's a tree that represents the structure, names, values, default values, constraints, and more metadata of each item in our configuration file.

More concrete, each element of the IR is a *tree item*. All such an item has is a name: it doesn't need any more information to pass as a tree item. Of course, you're probably going to assign more data to the IR when creating a complex configuration.

Fiber offers two main ways to programatically build the IR tree:
* Using [[annotations|Using-the-annotation-system]]
* Using [[builders|Using-the-builder-system]]

The annotation system wraps around the builder system and does the heavy lifting for you. It's easier to use and probably looks prettier. However, it is slightly more limited, and more susceptible to change.

The builder system is more robust, specific and with less magic involved.