## What is Akkoro?
In short, it allows you to automate mouse movement, keyboard input, monitor screens and other generic tasks that you might wish when writing an automation script.

It's inspired by automation tools such as AutoHotKey, which often have complicated and non-consistent APIs and many undocumented/clunky features or quirks. Akkoro is my effort to make automation less cumbersome and more accessible, even to those with limited programming knowledge.

## How do I create a script?
Simply create a new file somewhere with the `.lua` extension. In Akkoro, select the yellow page icon in the top-left and open your script. That's it!

The API for Akkoro, along with various examples, can be found on the sidebar over [on the wiki](https://github.com/Kruithne/Akkoro/wiki)!

## Script Environment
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

## Feedback? Bugs?
Feedback of any kind is welcome, simply open an issue on the repository and providing it's within the scope of the project I'll do my best! If you're more of a hands-on person, feel free to fork the project and create a pull-request upstream.

<p align="center">
  <img src="https://raw.githubusercontent.com/Kruithne/Akkoro/master/screenshot.png">
</p>