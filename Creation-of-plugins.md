Photon can be extended by plugins, written in Scala.

# Global and World plugins
In Photon there are two types of plugins:
- **Global plugins**: they have one instance for the entire server, and can be enabled in several worlds at the same time. The worlds in which a global plugin is enabled can change while the server is running, so a global plugin must handle these changes.
- **World plugins**: they have only one instance per world. Multiple instances of the same plugin class may exist, but in different worlds. Because each instance is tied to a world that cannot change at runtime, world plugins are a little easier to develop.

## Should I develop a global or a world plugin?
It all depends on what your plugin does. If its actions can be separated per world, create a world plugin. On the contrary, if it needs data from multiple worlds or if it doesn't depend on a world at all, create a global plugin. To understand, here are a few examples:
* Should be a world plugin:
  * A plugin that adds spells commands
  * A jump plugin
  * A plugin that associates commands to blocks or items
* Should be a global plugin:
  * A plugin that collects statistics about the entire server
  * An auth plugin that asks a password when a player joins the server
  * An economy plugin that allows players to have money

# Environment setup
_(coming soon)_

# How to create a world plugin
Create a class that extends WorldPlugin and override the necessary methods and values:
```scala
import org.mcphoton.plugin.WorldPlugin

class MyPlugin(w: World) extends WorldPlugin(w) {
    val name = "MyPlugin"
    val version = "1.0.0"

    def onEnable() = {
       println("Hello, World!")
    }
    def onDisable() = {
        println("Goodbye, World!")
    }
}
```
You guessed it, the `onEnable` method is called when the plugin is enabled by the server, and the `onDisable` when the plugin is disabled. Be careful that **a plugin may be loaded long after the server startup**, and some players may already be connected.

A WorldPlugin is tied to a specific world, that's why a constructor parameter is needed.

**After this, there's a last thing you must do**: annotate your class with `@PluginMain`. This macro annotation will generate a companion object to make the plugin's informations (name, version, etc) available before its instance is created. Without it, the plugin won't be loaded by the server!

# How to create a global plugin
It's similar to a world plugin, but GlobalPlugin is used instead of WorldPlugin:
```scala
import org.mcphoton.plugin.GlobalPlugin
import com.electronwill.macros.PluginMain

@PluginMain
class MyPlugin extends GlobalPlugin {
    val name = "MyPlugin"
    val version = "1.0.0"

    def onGlobalEnable = {
        println("Hello, World!")
    }
    def onGlobalDisable = {
        println("Goodbye, World!"
    }
    def onEnable(implicit w: World) = {
        println("Enabled in world " + w.getName)
    }
    def onDisable(implicit w: World) = {
        println("Disabled in world " + w.getName)
    }
}
```
`onGlobalEnable` and `onGlobalDisable` are called once, when the plugin is loaded/unloaded. `onEnable(world)` and `onDisable(world)` are called each time the plugin is enabled/disabled in some world.