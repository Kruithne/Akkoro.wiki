## Overview

| Function | Description |
| -------- | ----------- |
| [KeyDown](#keydownkeyup) | Hold down a keyboard button. |
| [KeyUp](#keydownkeyup) | Release a keyboard button. |
| [TypeKeys](#typekeys) | Type of serious of keys with a specific delay and padding. |
| [TypeString](#typestring) | Type a string of text with a specific delay and padding. |
| [HookKey](#hookkey) | Register a callback for a specific (or all) key press. |

***

### KeyDown/KeyUp

Signals for the provided keys to be pressed or released. Keys must be provided using their names, which can be found in the [Keys Reference](https://github.com/Kruithne/Akkoro/wiki/API:-Key-Reference) under the **Key** column.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| key... | `string` | String ID of the key to hold down. |

| Return | Type | Description |
| ------ | ---- | ----------- |
| | `nil` | This function does not return anything. |

Fundamentally, keyboard input boils down to two events, **press** and **release**. To emulate these, we can use the `KeyDown` and `KeyUp` calls.

```Lua
KeyDown("SPACE");
After(1000, function()
    KeyUp("SPACE");
end);
```

The above example will hold the **space** bar down for one second. Despite "holding" the key for one second, most applications will only register one space character. The repetitive input you expect when holding a key down is done by the micro-controller on your keyboard itself, not the computer.

Casing of the literals does not effect the output. Both `A` and `a` will produce a lower-case letter `a`. To get upper-case letters using this method, you need to hold the modifiers yourself. See the next example.

```Lua
KeyDown("LShiftKey", "H");
KeyUp("H", "LShiftKey");
```

In the above example, we've demonstrated how to achieve an upper-case letter `H` by first sending the `LShiftKey` event. You'll also notice in the example we've sent `LShiftKey` and `H` into the same call. Both `KeyDown()` and `KeyUp()` accept a variable about of parameters.

Being able to send key **press** and **release** events is useful to have, but it's not very sane for typing strings of text. See [TypeKeys](#typekeys) or [TypeString](#typestring) for that use case.

***

### TypeKeys

Processes a string of space/comma delimited key literals, defined at the bottom of this document, pressing and releasing them in order. Keys must be provided using their names, which can be found in the [Keys Reference](https://github.com/Kruithne/Akkoro/wiki/API:-Key-Reference) under the **Key** column.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| keys | `string` | String of space/comma delimited keys. |
| holdTime | `number` | *(Optional)* Defines how long in each (in milliseconds) is held for. |
| spacingTime | `number` | *(Optional)* Defines the delay (in milliseconds) between each key press. |

| Return | Type | Description |
| ------ | ---- | ----------- |
| | `nil` | This function does not return anything. |

Placing `^` at the start of a literal will indicate the key should not be released. In reverse, placing `!` at the start of a literal will indicate only a key release.

```Lua
TypeKeys("^LShiftKey H !LShiftKey E L L O Space W O R L D Decimal");
-- Output: Hello world.
```

While good for repetitive key sequences, it is recommended to use [TypeString](#typestring) for inputting a string of sane text somewhere.

***

### TypeString

Processes a string of text, automatically mapping the characters and casing, pressing and releasing them in order.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| keys | `string` | String of space/comma delimited key literals. |
| holdTime | `number` | *(Optional)* Defines how long in each (in milliseconds) is held for. |
| spacingTime | `number` | *(Optional)* Defines the delay (in milliseconds) between each key press. |

| Return | Type | Description |
| ------ | ---- | ----------- |
| | `nil` | This function does not return anything. |

Not only does it map the keys and handle the **press**/**release** events, but it also automatically handles the character casing, too.

```Lua
TypeString("Hello, world.");
-- Output: Hello, world.
```

A list of all keys supported by this function can be found in the [Keys Reference](https://github.com/Kruithne/Akkoro/wiki/API:-Key-Reference), under the **Literal** column.

***

### HookKey

Provides the system with a function to callback every time a specific key is pressed. 

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| key | `number` | Constant from the Key global, such as `Key.SPACE`. |
| callback | `function` | Function to invoke when the key is pressed. |

| Return | Type | Description |
| ------ | ---- | ----------- |
| | `nil` | This function does not return anything. |

If you wish to listen for all key presses, you can pass the `Key.ALL` constant as the first parameter and your callback will receive the numeric value of the key pressed as the first parameter.

```Lua
-- Generically listen for all key presses..
HookKey(Key.ALL, function(key)
    Status("Key Press: " .. key);
end);

-- Listen for the space key, and stop the script.
HookKey(Key.SPACE, function()
    Stop();
end);
```

A list of all constants that can be used with `HookKey` can be found in the [Keys Reference](https://github.com/Kruithne/Akkoro/wiki/API:-Key-Reference) under the **Name** column.