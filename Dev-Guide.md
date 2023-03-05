This is a section of the wiki specifically aimed at helping those who're interested in contributing. Specifically, I'm going to document various pieces of information that'll prove relevant for those developing health software (myself included), or looking to understand how their health software works.

Please see some related pages below, or reference the sidebar.

# Plug-Ins
Plug-ins are how OHS manages data. A plug-in can do as little as return "Hello World", or as much as run DOOM if you put your mind to it.

In essence, a plug-in is a folder a couple files; 
* a YML that contains the info about the plugin, like the name, version, and creator
* a Python script that does the basic, TUI-side of the work. This would typically be things like creating, modifying, and reading back appropriate data.

For most applications, a plug-in will likely want to create a database. In this case, it should make it in the `config` path, with the naming convention of `PLUGINNAME.DB`. Any additional files a plug-in may need, should be in the plug-in's own directory.

## Future plans

### WebGUI / Entity types

Additionally, I want to add a sort of convention for how different types of data should interact with the Web GUI, with static entities, historical data, predictive data, and whatnot, however, this will be fleshed out later on.

### Versioning

Right now, the "template" for a plug-in does not state what version of OHS it's compatible with (or at least aiming for). Later on, it may be appropriate to add a `OHS_VER` variable or similar, but I think it's unnecessary in the software's current state.