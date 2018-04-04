## Overview

| Function | Description |
| -------- | ----------- |
| [GetCursorPosition](#getcursorposition) | Get the current position of the cursor. |
| [SetCursorPosition](#setcursorposition) | Set the current position of the cursor. |
| [MoveCursor](#movecursor) | Guide the cursor gracefully to a position. |
| [StopMovingCursor](#stopmovingcursor) | Stops any movement caused by `MoveCursor` |
| [Click](#click) | Perform a left, right or middle mouse click with an optional delay. |
| [MouseDown](#mousedown) | Hold down a mouse button. |
| [MouseUp](#mouseup) | Release a mouse button. |

***

### GetCursorPosition

Get the current position of the cursor on the screen.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| | | This function does not take any parameters. |

| Return | Type | Description |
| ------ | ---- | ----------- |
| x | `number` | The current position of the cursor on the X axis. |
| y | `number` | The current position of the cursor on the Y axis. |

The following example will set the status of the script to show the current cursor position, updated every 100 milliseconds.
```Lua
Every(100, function()
    local x, y = GetCursorPosition();
    Status("Cursor position: " .. x  .. ", " .. y);
end);
```
***

### SetCursorPosition

Set the current position of the cursor on the screen.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| x | `number` | Position on the X axis to set the cursor. |
| y | `number` | Position on the Y axis to set the cursor. |

| Return | Type | Description |
| ------ | ---- | ----------- |
| | `nil` | This function does not return anything. |

In this example, we'll set the cursor to move 10 pixels to the right (X+) every second.

```Lua
Every(1000, function()
    local x, y = GetCursorPosition();
    SetCursorPosition(x + 10, y);
end);
```

An important thing to note about `SetCursorPosition` is that the cursor is teleported to the new location, not moved gracefully as if a human was controlling a mouse. For graceful movement, check [MoveCursor](#movecursor).

***

### MoveCursor

Guide the cursor gracefully to a position.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| x | `number` | Position on the X axis to set the cursor. |
| y | `number` | Position on the Y axis to set the cursor. |
| speed | `number` | *(Optional)* Movement speed, defaults to 1. |
| callback `function` | *(Optional)* Function to invoke when movement is done. |

| Return | Type | Description |
| ------ | ---- | ----------- |
| | `nil` | This function does not return anything. |

It's important to note that this function is non-blocking. If you wish to wait for it to finish, you should make use of the `callback` parameter. To stop the cursor moving prematurely, you can cancel any cursor movement by calling `StopMovingCursor()`.

***

### StopMovingCursor

Stop any active movement of the mouse cursor caused by `MoveCursor`.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| | | This function does not take any parameters. |

| Return | Type | Description |
| ------ | ---- | ----------- |
| | `nil` | This function does not return anything. |

***

### Click

Perform a left, right or middle mouse click with an optional delay.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| type | `number` | Mouse.LEFT, Mouse.RIGHT or Mouse.MIDDLE |
| delay | `delay` | *Optional* Delay in milliseconds between the press and release. |

| Return | Type | Description |
| ------ | ---- | ----------- |
| | `nil` | This function does not return anything. |

***

### MouseDown

Hold down a mouse button.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| type | `number` | Mouse.LEFT, Mouse.RIGHT or Mouse.MIDDLE |

| Return | Type | Description |
| ------ | ---- | ----------- |
| | `nil` | This function does not return anything. |

***

### MouseUp

Release a mouse button.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| type | `number` | Mouse.LEFT, Mouse.RIGHT or Mouse.MIDDLE |

| Return | Type | Description |
| ------ | ---- | ----------- |
| | `nil` | This function does not return anything. |