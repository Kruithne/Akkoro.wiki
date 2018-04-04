## Script Status
When a script has been loaded and activated, it will display a **status** to the user. By default, this will just show as `Active`, but we can change that within our script to give a better idea of what our script is actively doing by using the `Status()` function.

```Lua
local count = 0;
Every(1000, function()
	count = count + 1;
	Status("Counted to: " .. count);
end);
```

The above script, when started, will increment the `count` variable every 1 seconds (1000ms) and display the updated count as the status to the script.

## Script Title
By default a script will be displayed using the filename without the extension. For example, if I load a script called `HelloWorld.lua`, then the title will be `HelloWorld`. While not as important as a status, a script can also set its own title using `SetScriptTitle()`.

```Lua
SetScriptTitle("UI Automation Test");
```

## Sleeping
As mentioned above, every script is executed in its own thread. It is possible to put this thread to sleep by simply calling `Sleep()` with a delay in milliseconds.

```Lua
if bedTime then
	Status("Sleeping for 1 minute!");
	Sleep(1000 * 60);
end
```

While this is functional, it's not practical since it will suspend the entire thread for the script. Unless absolutely required, it is better to use the Timer API provided by Akkoro.

## Aborting a Script
Once started, a script will remain **active** until something stops it. There are a number of things that can cause a script to stop executing.

- An error is encountered, which will also display a message box with details.
- The script triggers an assertion error using `assert`.
- The user clicks the **stop** or **close script** button for the script.
- The script calls `Stop()`.
- The user hits F1 twice in rapid succession, terminating all scripts.
- Akkoro is closed.