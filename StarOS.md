StarOS is a terminal-based OS which provides basic APIs, programs, and utilities for users who are looking for rapid programming. The OS itself can be bought from the Outpost (Not yet implemented) or crafted for quick availability. Here you'll find information about how to use the various APIs provided to users and the programs that come built-in.

# Table of Contents
## Programs
* Adv
* Cdisp
* Cmd
* Edit
* Lua
* Paint

## Libraries
* Event
* [Font](https://github.com/DetectiveSmith/ComputerBound/wiki/StarOS#font)
* [Filesystem](https://github.com/DetectiveSmith/ComputerBound/wiki/StarOS#filesystem)
* [Term](https://github.com/DetectiveSmith/ComputerBound/wiki/StarOS#term)
* [Colors](https://github.com/DetectiveSmith/ComputerBound/wiki/StarOS#colors)
* [Json](https://github.com/DetectiveSmith/ComputerBound/wiki/StarOS#json)
* [Keys](https://github.com/DetectiveSmith/ComputerBound/wiki/StarOS#keys)
* Shell
* Soundsystem
* [Other](https://github.com/DetectiveSmith/ComputerBound/wiki/StarOS#other)

# Programs

# Libraries
## Event

## Font
The Font API is a table index by characters usable by keyboards. It contains said data in texture format as to be drawn to the GPU quickly, as well as extra information such as character offset to be used by the Term API. Be aware that it's not like the Keys API, and that while you would do keys.one for the Keys API, you would do font["1"] for the Font API.

## Filesystem
The filesystem API, shortened to just "fs", is built ontop of the IO API, providing for protection and automatic folder generation when referring to paths that don't exist. The protection offered by the fs API can easily be bypassed by the IO API, if one ever needs to do so.

### fs.open( _string_ file, _string_ mode )
**Returns:** _file_ File

Works just like `io.open`, except it prevents writing to files that are protected.

### fs.preparePath( _string_ path )
Automatically creates folders to the given path if there aren't any already.

### fs.makeDir( _string_ dir )
Works just like `io.makeDir`, except it prevents writing to files that are protected.

### fs.copy( _string_ path1, _string_ path2 )
Copies the entire folder or file from path1 to path2, given path2 is non-existant and is not protected.

### fs.move( _string_ path1, _string_ path2 )
Moves the entire folder or file from path1 to path2, given path2 is non-existant and is not protected.

### fs.delete( _string_ path1, _string_ path2 )
Works just like `os.remove`, except it prevents the deletion of protected files and folders.

### fs.listFiles( _string_ path )
**Returns:** _table_ fileList

Uses `io.list` to return a table indexed numerically with file names.

### fs.listFolders( _string_ path )
**Returns:** _table_ fileList

Uses `io.list` to return a table indexed numerically with folder names.

### fs.protect( _string_ path )
Protects the file or entire folder given from modification.

## fs.isProtecting( _string_ path )
**Returns:** _boolean_ hasProtection

Returns whether or not the file or folder given is being protected by fs.

## Term
The Term API is used to display text, be it colored or not, on the screen, making it very useful for outputting text that needs to be easily seen.

### term.setCursorPos(_number_ x, _number_ y)
### term.getCursorPos()
### term.offsetCursorPos(_number_ offsetX, _number_ offsetY)
### term.setOrigin(_number_ originX, _number_ originY)
### term.getOrigin()
### term.setSize(_number_ width, _number_ height)
### term.getSize()
### term.setTextColor(_number_ color)
### term.setBackColor(_number_ color)
### term.push( <...> )
### term.pop()
### term.scroll(_number_ lines)
### term.write(_string_ text <, _number_ x, _number_ y>)
### term.read(<_string_ replaceChar, _table_ history>)

## Colors
The Colors API is a table full of color names for more convienient and readable color switching. It has 16 names, the names being that of the colors available to the first tier GPU. They are as follows:
colors.black ![](http://dummyimage.com/16x16/000000/000000.png)

colors.camarone ![](http://dummyimage.com/16x16/005500/005500.png)

colors.jlaurel ![](http://dummyimage.com/16x16/00AA00/00AA00.png)

colors.green ![](http://dummyimage.com/16x16/00FF00/00FF00.png)

colors.blue ![](http://dummyimage.com/16x16/0000FF/0000FF.png)

colors.bribbon ![](http://dummyimage.com/16x16/0055FF/0055FF.png)

colors.azurer ![](http://dummyimage.com/16x16/00AAFF/00AAFF.png)

colors.cyan ![](http://dummyimage.com/16x16/00FFFF/00FFFF.png)

colors.red ![](http://dummyimage.com/16x16/FF0000/FF0000.png)

colors.iorange ![](http://dummyimage.com/16x16/FF5500/FF5500.png)

colors.worange ![](http://dummyimage.com/16x16/FFAA00/FFAA00.png)

colors.yellow ![](http://dummyimage.com/16x16/FFFF00/FFFF00.png)

colors.magenta ![](http://dummyimage.com/16x16/FF00FF/FF00FF.png)

colors.pinkf ![](http://dummyimage.com/16x16/FF55FF/FF55FF.png)

colors.lrose ![](http://dummyimage.com/16x16/FFAAFF/FFAAFF.png)

colors.white ![](http://dummyimage.com/16x16/FFFFFF/FFFFFF.png)

## Json
The Json API allows for the encoding of tables into JSON formatted strings, and the conversion of said strings back into table format.

### json.encode( _table_ Json )
**Returns:** _string_ Json

Turns a table into a JSON formatted string, useful for saving to file to allow for easily editable user configs. It should be noted that it cannot encode functions, userdata, nor threads. It should also be noted that it doesn't do very well with mixed tables; If the table has any non-nil value at it's first index, then it will treat the table as an array. If not, it will treat the table as an object, so be sure to keep your tables non-mixed. Lastly, the only way to have any particular value be saved as a `null` is to set said value to the string "null".

### json.decode( _string_ Json )
**Returns:** _table_ Json

Turns a formatted JSON string into it's table equivalent. All values set to `null` will be ignored.

## Keys
The Keys API is simply a table to allow for number to key conversion and back. For example, if you wanted to know what the letter "a" was in number format when checking keyboard input, you'd lookup `keys.a`. However, if you wanted to know what letter the number 43 represents, you'd lookup `keys[43]`.

## Shell

## Soundsystem

## Other
The following don't really belong anywhere else but here.

### print( ... )
Writes the values given to it on screen with a new line for every value given.

### printError(_string_ error)
Writes the given error string on screen in the color red. Be aware that this does **not** actually exit from your program.

The following functions have been re-implemented in the OS:
### os.tmpname()
**Returns: ** _string_ fileName

Returns a temporary file name that can be written to.

### os.getenv(_string_ varname)
**Returns:** var

Can be used to get OS environment variables, where _var_ is usually a string or number.
The following variables are currently gettable/settable:
* `OS` (Defaults to `"StarOS"`)
* `Version` (Defaults to `1.0`)
* `ComputerName` (Defaults to `"Computer"`)
* `%TMP%` (Defaults to `"C:/tmp"`)
* `%DATA%` (Defaults to `"C:/data"`)
* `%STARTUP%` (Defaults to `"C:/startup.lua"`)

### os.setenv(_string_ varname, data)
Can be used to set OS environment variables, where data is recommended to be a string or number.

### os.execute(_string_ command)
Uses a separate shell, works as an alias for shell.execute() for said separate shell.

### io.tmpfile()
**Returns:** _file_ temporaryFile

Returns a file that can be written to.

### io.stdin()
Currently an alias for term.read()

### io.stdout()
Currently an alias for term.write()

### io.stderr()
Currently an alias for printError()