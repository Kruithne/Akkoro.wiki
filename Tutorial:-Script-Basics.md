## Introduction
All scripts are written in Lua (5.2) and should use the `.lua` extension. We won't cover basic understanding of the Lua scripting language itself here as there are plenty of resources that do a better job; the focus of this tutorial is to cover how Akkoro scripts work.

Each script has it's own global environment that does not effect other scripts in any way, and they're executed asynchronously in their own threads to prevent them blocking each other.

The following base Lua globals are available in a script environment:
- `math` - [Lua math library](https://www.lua.org/manual/5.2/manual.html#6.6).
- `rawequal`, `rawlen`, `rawset`, `rawget` - Operate on a table without invoking metamethods.
- `tostring` - Get the string representation of an object.
- `tonumber` - Get the number representation of an object.
- `coroutine` - [Lua coroutine library](https://www.lua.org/manual/5.2/manual.html#6.2).
- `pair`, `ipairs`, `next` - Iteration functions.
- `type` - Get the type of a given object, returned as a string.
- `select` - Returns all arguments from a list after the given index.
- `bit32` - [Lua bitwise operations](https://www.lua.org/manual/5.2/manual.html#6.7).
- `load`, `loadfile` - Load a Lua chunk (function) from a string or file.
- `dofile` - Calls `loadfile` and then executes the chunk.
- `collectgarbage` - Access to [garbage control operations](https://www.lua.org/manual/5.2/manual.html#pdf-collectgarbage).
- `pcall`, `xpcall` - Protected call to a function, [see manual](https://www.lua.org/manual/5.2/manual.html#pdf-pcall).
- `os` - [Lua OS library](https://www.lua.org/manual/5.2/manual.html#6.9).
- `_G` - The global environment table.
- `debug` - [Lua debug library](https://www.lua.org/manual/5.2/manual.html#6.10).
- `error` - Triggers an error, this will stop your script.
- `io` - [Lua IO library](https://www.lua.org/manual/5.2/manual.html#6.8).
- `_VERSION` - Returns the current Lua version, which should be `Lua 5.2`.
- `string` - [Lua string library](https://www.lua.org/manual/5.2/manual.html#6.4).
- `table` - [Lua table library](https://www.lua.org/manual/5.2/manual.html#6.5).
- `setmetatable`, `getmetatable` - Allows metatable control, for modifying metamethods.
- `require`, `package` - [Lua package library](https://www.lua.org/manual/5.2/manual.html#6.3).
- `assert` - Issues an error when the given value is false.

In addition to the generic Lua API above, Akkoro also provides its own API and constants, which is where most of the functionality from your scripts will come from. A full API reference can be found on the sidebar.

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