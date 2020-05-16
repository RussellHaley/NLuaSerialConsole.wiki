Bug notes: 
- The system cannot output numbers, only strings. There doesn't seem to be a way to overload the delegate. use `string.format("%d",num)` or `tostring(num)` to output a number. Working on a fix...
- Sometimes the system outputs the type of value, not the value. Need to reproduce...
- wiring event handlers in Lua was broken I think. I seem to remember it was a bug in NLua. Need to Triage.
 
## Help
```
Commands:
>q - quit.
>open <port> - open a serial port. Opens the port specified or the currently configured port. See Settings File.
>close - close any open port.
>run <filename> - execute a lua script.
>load settings - reload the settings file. Hard coded to ./settings.lua in the executable directory.
>script [close] | <filename> - Opens a file and dumps all stdin and stdout to that file. 
   script close will close the file. Only one file is allowed at a time.
>show [version|ports] - 'version' displays the current version. 'ports' lists all the ports on the computer.
>clear - clears the screen.

Switches:
> - Execute a console command. See Commands.
! - Execute lua command. To buffer multiple lines use '! <line one> + ' and then end your final line with =.
    Example:
    ! t = {'a','b','c'} =
    ! for i,v in pairs(t) do
    ! print(i,v)
    ! end =
? - Print a value from lua.
    Example: ?src.PortName
    (Equivelent to the lua command print(src.PortName)

Important Lua Functions:

log - The application logger. Uses log4net. example: log:Error("Oops")
    [Error|Warn|Info|Debug].
```

## Script Interface.

The following commands are in addition to the standard Lua 5.3.5 language:


### Input/Output
* **WriteConsole** - _string_ - Write to the stdout console
* **print** - _string_ - synonym for WriteConsole. (This is an override of the Lua print function, to allow for logging capture)
* **ReadConsole** - Read from stdinput. Returns string.

* **Send** - _string_, _bool_ - Send to Remote.
* **SetBinary** - _bool_ - Set the input mode. All characters are rendered as hex
* **SendBinary** - _byte[]_ - Send byte array including Lua binary strings. 

### Input capture
Script is used to capture all input to stdout, including serial port data. (I don't remember if it captures log data?)
* **Script** - _string_ - Start logging to the file in filename. If relative path, logs to the settings.log_path variable (NOT IMPLEMENTED)
* **EndScript** - End execution of a script. (?)

### Port Functions
* **OpenPort** - _string_ - port to open. case insensitive.
* **Open** - Opens default serial port.
* **ClosePort** - Close the currently open port.
* **IsOpen** - Checks if there is an open port.
* **GetPort** - returns the port name.
* **SetPort** - _string_ - sets the current port. (What happens if a port is open?)

### Misc
* **Show** - _string_ - ports|version (TODO: settings, cwd)
* **GetSettings** - Return the settings table. (Is this writeable? does it affect the current evironment?)
* **WireUp** - _string_ - This is supposed to wire a Lua function to input from the serial port. (I don't remember where this is at)
* **Unhook** - _string_ - Unregister the event handler
* **Log** - _string_ - Adds a string to the log. Use string.format to format things first.
