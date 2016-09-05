## Introduction to CPUs

_**Note:** When describing a CPUs specs, it should be done as nUPs-nt (where n is a number, UPs is updates per second, and t is threads). EX: 20UPs-1t, 60UPs-4t, 40UPs-2t, etc._

A CPUs speed is dependent on it's UPs (updates per second, spoken as the plural of the word "up") and the amount of threads it has. When upgrading a CPU, upgrading the UPs is what will have a direct improvement on the speed of the CPU. While in theory a 20UPs-2t CPU is the equivalent of a 40UPs-1t CPU, the speed gain will only be visible if one actually takes advantage of the second thread. Following this logic, a 60UPs-4t CPU can effectively be the same as a 240UPs-1t CPU, given one takes full advantage of all four threads.

It should be noted that all threads share the same memory, or _ENV.

## Spec Tiers

20UPS -> 40UPs -> 60UPs

1t -> 2t -> 3t -> 4t

## Introduction to GPUs
Once creating your GPU and popping it into your system, it will automatically be detected, and all functions will be put into a table called "gpu". By default, all GPUs will have the same functions as each other, with the only difference between them being the colors you have available.

In this mod, the color system is based on channels and the amount of bits given to them.
For example, with 24bit color, the same thing your monitor is most likely using now, three channels, namely r, g, and b, each get 8bits, allowing for each rgb value to have a color between 0-255.

When there is a bit count that's not evenly dividable by three, then certain channels take priority over other ones.
The g channel has the most priority, while the b channel has the least. This was chosen because of how our retinas work, as we have the highest sensitivity to green, and the lowest sensitivity to blue. 

You'll never have to worry about the colors per channel unless you want to change it. Using the GPU, you can set the bits per channel. For example, if you have a 4 bit system, by default, the r and b channels will get 1 bit, while the g channel gets 2. Though this can be changed so that, for example, you can have all 4 bits in the r channel, leaving the g and b channels with none. This of course would make it so that there are 16 (2^4) colors, ranging from black to red, creating a sort of "colored" gray scale.

## GPU Functions
**Note:** Arrays refer to one-dimensional tables. Arguments enclosed in "<>" means they are optional.

**Note:** Functions which take an optional color value will not set the current color to the given one.

### gpu.bind( _number_ port )
The GPU will attempt to bind to whatever peripheral the port given is connected to. In this case, only a monitor can really make use of a GPU, so the a port pointing to a monitor should be given.

### gpu.getSize( )
**Returns:** _number_ Width, _number_ Height

Returns the resolution of the monitor the GPU is bound to.

### gpu.setColor( _number_ color )

Sets the current color to be used by the GPU. It's recommended to have the colors in hex format (`0xRRGGBB`) for increased readability.

### gpu.getColor( )
**Returns:** _number_ color

Returns the current color of the GPU. The color by default is `0x000000`.

### gpu.clear( <_number_ color> )

Clears the entire screen to the current color of the GPU, or to the color given.

### gpu.offset( <_number_ offsetX, _number_ offsetY, _number_ color> )

Moves the entire contents of the screen horizontally, vertically, or both by the specified offset, with newly drawn parts of the screen being the current color or the specified color.

**Note:** _offsetX_ and _offsetY_ can only be positive numbers, meaning the screen can only be offset to the right or downwards. 

**Note:** While offsetting the screen vertically will make pixels placed off screen disappear, offsetting horizontally will make the pixels **wrap** around the screen.

### gpu.point( _number_ x, _number_ y )

Draws a pixel at the given coordinates with the current color.

### gpu.line( _number_ x1, _number_ y1, _number_ x2, _number_ y2 <, _number_ color> )

Draws a line from _x1_, _y1_ to _x2_, _y2_. The color of the line is the current color or the given color.

### gpu.rectangle( _string_ mode, _number_ x, _number_ y, _number_ width, _number_ height <, _number_ color> )

Draws a rectangle at the given coordinates of size _width_ and _height_. The color of the rectangle is the current color or the given color.

### gpu.drawTexture( _table_ texture, _number_ x, _number_ y, _number_ width, _number_ height )

Draws a texture at the given coordinates of size _width_ and _height_. The texture must be a one-dimensional table with either number values or anything that does not evaluate to false. When placing any individual pixel, if the texture index of that pixel is a number, it will set the color of the pixel to that color. If it's a non-false value, it will use the current color instead.

### gpu.totalChannelBits( )
**Returns:** _number_ bits

Returns the number of bits the GPU has for color channel delegation.

### gpu.setChannelBits( _string_ channel, _number_ bits )

Sets the amount of bits the channel _channel_ has. The string _channel_ can only be "r", "g", or "b".

### gpu.getChannelBits( __string_ channel )
**Returns:** _number_ bits

Returns the amount of bits the channel _channel_ has, where _channel_ can only be "r", "g", or "b".