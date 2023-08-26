# Konquest API
Include the Konquest JAR as a reference library in your plugin's project. There is no Maven repository or anything like that set up yet.

Refer to the [Javadoc](https://rumsfield.github.io/konquest/) for API details.

## Using the API
In your plugin, get an instance of the KonquestAPI class to access the rest of the API methods. For example:

```
KonquestAPI api = null;
Plugin konquest = Bukkit.getPluginManager().getPlugin("Konquest");
if (konquest != null && konquest.isEnabled()) {
    RegisteredServiceProvider<KonquestAPI> provider = Bukkit.getServicesManager().getRegistration(KonquestAPI.class);
    if (provider != null) {
        api = provider.getProvider();
        Bukkit.getServer().getConsoleSender().sendMessage("Successfully enabled Konquest API");
    } else {
        Bukkit.getServer().getConsoleSender().sendMessage("Failed to enable Konquest API, invalid provider");
    }
} else {
    Bukkit.getServer().getConsoleSender().sendMessage("Failed to enable Konquest API, plugin not found or disabled");
}
```

Once you have the KonquestAPI object, get some manager classes from it and do cool stuff. You can also listen for events from the Konquest events packages just like normal Bukkit events.