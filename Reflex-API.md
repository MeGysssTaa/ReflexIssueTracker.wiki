# Introduction
There are often situations when one may want to somehow interact with an application they haven't got access to the source code of through their own one. The best way to do that is to use the **API (Application Programming Interface)** of that desired application. **Reflex** has also got a comprehensive API to enable people to create comprehensive addons of any kind. 


**NOTE:** this chapter requires you to have at least some basic Java and Bukkit programming knowledge. If you are just a server owner and looking for a way to interact with Reflex through custom plugins, refer this page to your developer(s) instead.


# Getting started
The API of Reflex is **not static**. This means that code like this:
```java
int ping = ReflexAPI.getPing(player);
```
will not compile. Instead, the API is bound to a **one single instance** that is created upon **complete Reflex startup**. This is necessary to prevent any plugins from attempting to interact with Reflex before it gets ready.


In order to get the main and **the only working** `ReflexAPI` instance, you should listen for a `ReflexLoadEvent` (a regular Bukkit event, handled just like any other events, for example, like `PlayerJoinEvent`), and in it, assign your class field which you created somewhere before using `ReflexAPIProvider#getAPI()`.


We hold our API version separate from plugin version. You can retrieve it in many ways, for example, from a public static field `API_VERSION` in class `ReflexAPI`. The API version is only changed when there are either a) backward-incompatible changes made, or b) massive changes (even backward compatible) or new features added. If you don't want to face unexpected and sometimes difficult to debug ("phantom") bugs/issues, we heavily recommend you to **bind your plugin to a single Reflex API version**, and shut down forcefully throwing a warning in case of API versions mismatch. That is, if you're creating your plugin for Reflex API version, say, `5`, you should make your plugin **fail to start with an error** (or disable Reflex hooks with a warning) if it finds out the server is running Reflex with API version, say, `6`. And when you find out your plugin is bound to an outdated API version (in case of an update), you should check the changelog, find out what's changed in the new API version, and update your plugin.


An example of a good Reflex hook may look as follows:
```java
public class ReflexListener implements Listener {

    /**
     * Our hook is designed to work with Reflex API version 5 only.
     *
     * TODO: change this field and make the appropriate changes to the code
     *       when a new API version comes out.
     */
    private static final int RAPI_VERSION = 5;    

    private ReflexAPI reflexApi;

    @EventHandler
    public void reflexLoaded(ReflexLoadEvent e) {
        if (e.getApiVersion() == RAPI_VERSION) {
            // Now we can use the `reflexApi` field to interact with Reflex from our plugin.
            reflexApi = ReflexAPIProvider.getApi();
            MyReflexHook.getInstance().getLogger().info("Successfully " + 
                                "hooked into Reflex API version " + RAPI_VERSION);
        } else {
            MyReflexHook.getInstance().getLogger().warn(String.format("Incompatible Reflex API! " + 
                                "The plugin is designed to work with version %s, but the server " +
                                "is running Reflex with version %s", RAPI_VERSION, e.getApiVersion()));
            Bukkit.getPluginManager().disablePlugin(MyReflexHook.getInstance());
        }
    }

}
```