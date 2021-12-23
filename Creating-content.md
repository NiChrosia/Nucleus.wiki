## Creating a root

Creating content is done via the Registrar/Member system, allowing you to customize content extensively in an `apply` block. (Usage of this library is primarily intended towards Kotlin.) An example of an empty registrar setup would be:

```kt
// ModInitializer.kt
object ModInitializer : ModRoot<ModInitializer>("insert mod id here"), ModInitializer {
  override val instance = this

  override fun onInitialize() {
    launch()
  }
}
```

The `ModRoot<R>` part is an extension of `RegistrarRoot<R>` created for the purpose of registering basic mod content. It has a category named `content` containing most types of registrars, e.g. items, blocks, recipes, etc.

The `instance` part is a required part to allow the `ModRoot<R>` abstraction to pass in that root object to subclasses, without casting itself to `R`.

The `launch` method is what 'launches' the content, by first internalizing the values contained within `Member`s, then publishing those values to external locations, (`Registry.BLOCK`, `Registry.ITEM`), generating data (lang, models, loot tables), and finally, adding the `RuntimeResourcePack` to the callback that registers the resource pack.

## Adding content

In order to add content, you need to override the `content` variable to provide a custom version of it, with content added. An example of this is as listed:

```kt
// ModInitializer.kt
object ModInitializer /* ... */ {
  /* ... */

  override val content = ModContentCategory(this)

  /* ... */
}

// ModContentCategory.kt
open class ModContentCategory(root: ModInitializer) : ContentCategory<ModInitializer>(root) {
  override val item = ModItemRegistrar(root)
}

// ModItemRegistrar.kt
open class ModItemRegistrar(root: ModInitializer) : ItemRegistrar<ModInitializer>(root) {
  val example by memberOf(root.identify("example")) { Item(FabricItemSettings()) }.apply {
    lang { "Example lang entry" }
    model(::generatedModel)
  }
}
```

The `memberOf` function is the core part of registering individual content entries, returning an instance of `Lazy<T>` for property delegation.

The `apply` block attached to the end of the `memberOf` is used to declare additional properties for the content entry, such as lang, models, blockstates, and various other things depending on the registrar. This is also customizable by overriding `memberOf` in a custom registrar to point to a different class.