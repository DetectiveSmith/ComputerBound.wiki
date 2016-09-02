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

### gpu.bind( _number_ port )

### gpu.getSize( )
**Returns:** _number_ Width, _number_ Height

### gpu.setColor( _number_ r, _number_ g, _number_ b )

### gpu.getColor( )
**Returns:** _number_ r, _number_ g, _number_ b

### gpu.clear( <_number_ r, _number_ g, _number_ b> )

### gpu.clearLine( _number_ y, <_number_ r, _number_ g, _number_ b> )

### gpu.clearArea( _number_ x, _number_ y, _number_ width, _number_ height, <_number_ r, _number_ g, _number_ b> )

### gpu.scroll( _number_ amount, <_number_ r, _number_ g, _number_ b> )

### gpu.point( _number_ x, _number_ y )

### gpu.line( _number_ x1, _number_ y1, _number_ x2, _number_ y2 )

### gpu.rectangle( _string_ mode, _number_ x, _number_ y, _number_ width, _number_ height )

### gpu.circle( _string_ mode, _number_ x, _number_ y, _number_ radius, _number_ segments )

### gpu.blitLine( _table_ array, _number_ x, _number_ y )

### gpu.blitArray( _table_ array, _number_ x, _number_ y, _number_ width, _number_ height )

### gpu.blitTexture( _table_ array, _number_ x, _number_ y, _number_ width, _number_ height )

### gpu.shader( _function_ shader )

### gpu.getMaxChannelBits( )
**Returns:** _number_ bits

### gpu.getFreeChannelBits( )
**Returns:** _number_ bits

### gpu.setChannelBits( _number_ channel, _number_ bits )

### gpu.getChannelBits( _number_ channel )
**Returns:** _number_ bits