# TanksLua Documentation
This documentation is for version `0.2.0`, extra stuff like extension and level script callbacks coming soon.\
This was written while very tired, so it may be incomplete.

## `tanks` library
The `tanks` library is globally available across all script contexts. It contains shortcuts to things that would otherwise be possible with the `java` library.

----
### Fields
| Name | Type | Description |
|-|-|-|
|version|`string`|A string that is equal to the field `version` in the class `tanks.Game`. Exists for convenience.
|isModApi|`boolean`|A boolean that will be true if the game is running [ModAPI](https://github.com/pythoncoder1234/Tanks-Multiplayer-Modding-API)|
----

### sendNotification (`optionTable`: `table`)
Send a notification to the player using TanksLua's Notification API
#### Arguments
1. `optionTable`: A table with keys describing the notification:
* `text` (`string`): The text that should be displayed in the notification
* `seconds` (`number?`): The amount of seconds the notification should be active for. Cannot exceed 20.
----
### playSound (`soundName`: `string`, `pitch`: `number?`, `volume`: `number?`)
Send a notification to the player using TanksLua's Notification API
#### Arguments
1. `soundName`: The file name of the sound to play (must be in the vanilla game)
2. `pitch`: The pitch to play the sound at
3. `volume`: The volume to play the sound at
----

## `java` library
This library allows interfacing with tanks' Java classes. It is not implemented by TanksLua, but by the LuaJava library which it depends on. \
For the main documentation of this library, see the [LuaJava documentation](https://gudzpoz.github.io/luajava/).

There do however exist convenience extensions to this library, implemented by TanksLua.

----
### instanceOf (`class`: `__jclass__`, `object`: `__jobject__`)
Performs the equivalent of Java's `instanceof` operation.
#### Arguments
1. `class`: The class to check if `object` is an instance of.
2. `object`: The object to check for if it's an instance of `class`.
----