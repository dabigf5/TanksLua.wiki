# `tanks` library
The `tanks` library is globally available across all script contexts. It contains shortcuts to things that would otherwise be possible with the `java` library.

The primary purpose of this library is to make it possible to run your scripts on multiple versions with relative ease.

----
## Fields
| Name | Type | Description |
|-|-|-|
|version|`string`|A string that is equal to the field `version` in the class `tanks.Game`. Exists for convenience.
|isModApi|`boolean`|A boolean that will be true if the game is running [ModAPI](https://github.com/pythoncoder1234/Tanks-Multiplayer-Modding-API)|
----

## sendNotification (`optionTable`: `table`)
Send a notification to the player using TanksLua's Notification API
### Arguments
1. `optionTable`: A table with keys describing the notification:
* `text` (`string`): The text that should be displayed in the notification
* `seconds` (`number?`): The amount of seconds the notification should be active for. Cannot exceed 20, or an error will happen.
----