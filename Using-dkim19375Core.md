# Using dkim19375Core
**All utilities are found in [this package.](https://github.com/dkim19375/dkim19375Core/tree/master/src/main/java/me/dkim19375/dkim19375core)**

## Some of the classes and methods
_Note that this will not be updated often._
### Normal Utilities which do act inside the core plugin only.
[ConfigFile.java](https://github.com/dkim19375/dkim19375Core/blob/master/src/main/java/me/dkim19375/dkim19375core/ConfigFile.java).
This is a config class to configure and create data and configuration files.

[CoreJavaPlugin.java](https://github.com/dkim19375/dkim19375Core/blob/master/src/main/java/me/dkim19375/dkim19375core/CoreJavaPlugin.java).
This is a class that extends JavaPlugin, with some extra methods. You can extend CoreJavaPlugin instead of JavaPlugin.

[PlayerUtils.java](https://github.com/dkim19375/dkim19375Core/blob/master/src/main/java/me/dkim19375/dkim19375core/PlayerUtils.java).
This class has some utilities related to players, such as converting a UUID or username to a Player.

### External Utilities that are not in just the core plugin. It may have other dependencies, so be careful when using these!

[FormattingUtils.java](https://github.com/dkim19375/dkim19375Core/blob/master/src/main/java/me/dkim19375/dkim19375core/external/FormattingUtils.java).
This class has some utilities related to chat formatting such as setting translating chatcolors and/or setting placeholders.

[JsonUtils.java](https://github.com/dkim19375/dkim19375Core/blob/master/src/main/java/me/dkim19375/dkim19375core/external/JsonUtils.java).
This is a class to help parse json.

[PapiExpansion.java](https://github.com/dkim19375/dkim19375Core/blob/master/src/main/java/me/dkim19375/dkim19375core/external/PAPIExpansion.java).
This is a class that acts similar to CoreJavaPlugin. It extends PlaceholderExpansion, automatically filling some methods to make it easier and quicker to make a PlaceholderAPI expansion.

[UpdateChecker.java](https://github.com/dkim19375/dkim19375Core/blob/master/src/main/java/me/dkim19375/dkim19375core/external/UpdateChecker.java).
This is a class that can check for updates on Spigot or an external site.

[WorldGuardUtils.java](https://github.com/dkim19375/dkim19375Core/blob/master/src/main/java/me/dkim19375/dkim19375core/external/WorldGuardUtils.java).
Utilities to make the WorldGuard API more easier to use.