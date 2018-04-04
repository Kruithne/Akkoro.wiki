## Overview

| Function | Description |
| -------- | ----------- |
| [Status](#status) | Set the status of the script. |
| [SetScriptName](#setscriptname) | Set the name of the script. |
| [Stop](#stop) | Terminate the script. |
| [Sleep](#sleep) | Suspend the script thread for a period of time. |
| [CopyToClipboard](#copytoclipboard) | Copy a string of text to the clipboard. |

***

### Status
Set the status of the script.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| text | `string` | The current status of the script in brief. |

| Return | Type | Description |
| ------ | ---- | ----------- |
| | `nil` | This function does not return anything. |

When a script has been loaded and activated, it will display a **status** to the user. By default, this will just show as `Active`, but we can change that within our script to give a better idea of what our script is actively doing by using the `Status()` function.

```Lua
local count = 0;
Every(1000, function()
	count = count + 1;
	Status("Counted to: " .. count);
end);
```

The above script, when started, will increment the `count` variable every 1 seconds (1000ms) and display the updated count as the status to the script.

***

### SetScriptName

By default a script will be displayed using the filename without the extension. For example,  a script called `HelloWorld.lua`, will have the title will be `HelloWorld`. Using `SetScriptName` we can change the default title for our script.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| name | `string` | The title of the script to display on the script bar. |

| Return | Type | Description |
| ------ | ---- | ----------- |
| | `nil` | This function does not return anything. |

***

### Sleep

Every script is executed in its own thread. We can suspend the thread for a script by calling `Sleep` with a delay in milliseconds.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| delay | `number` | How long to sleep, defined in milliseconds. |

| Return | Type | Description |
| ------ | ---- | ----------- |
| | `nil` | This function does not return anything. |

The following example will increment a counter displayed in the script status with a 1 minute sleep between each iteration.

```Lua
local count = 1;
while true do
    Status("Count: " .. count);
    count = count + 1;
    Sleep(1000 * 60);
end
```

While this is functional, it's not practical since it will suspend the entire thread for the script. Unless absolutely required, it is better to use the Timer API provided by Akkoro.

***

### Stop

Terminate the current script.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| | | This function does not take any parameters.

| Return | Type | Description |
| ------ | ---- | ----------- |
| | `nil` | This function does not return anything. |

Once started, a script will remain **active** until something stops it. There are a number of things that can cause a script to stop executing.

- An error is encountered, which will also display a message box with details.
- The script triggers an assertion error using `assert`.
- The user clicks the **stop** or **close script** button for the script.
- The script calls `Stop()`.
- The user hits F1 twice in rapid succession, terminating all scripts.
- Akkoro is closed.

***

### CopyToClipboard

Copy a string of text onto the clipboard.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| text | `string` | Text to copy onto the clipboard. |

| Return | Type | Description |
| ------ | ---- | ----------- |
| | `nil` | This function does not return anything. |