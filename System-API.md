## System API Functions
### system.restart( )

Restarts the computer.

### system.shutdown( )

Shuts the computer down.

### system.pushEvent( _string_ EventName, ... )
**Returns:** _boolean_ Success

Pushes an event into the event queue. Returns a boolean value, with the value being true if the event was successfully put into the queue. If the value was false, that means the queue has too many events in it as it is.

### system.startTimer( _number_ time )
**Returns:** _number_ TimerID

The value given for time is recognized as seconds. When using this function, an event will be queued once the timer has gone off, with the second argument of the event being the TimerID given to you.

### system.cancelTimer( _number_ timerID )

This cancels a timer, preventing it from queuing an event before it has gone off.

### system.playTone( _number_ frequency, _number_ amplitude, _number_ durationSeconds )
**Returns:** _boolean_ Success

Plays a tone of the specified frequency. If amplitude or duration are not given, they are assumed to 1.
The system can only play one tone at a time, making this mostly useful for notifications and debugging.

### system.address( )
**Returns:** _string_ Address

The address (mostly) follows the format of a [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier); xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx.

### system.memoryUsage( )
**Returns:** _number_ MemoryKB

Returns the amount of memory being used by the computer in kilobytes.

### system.freeMemory()
**Returns:** _number_ MemoryKB

Returns the amount of memory that is available to be used in kilobytes.

### system.totalMemory()
**Returns:** _number_ MemoryKB

Returns the amount of memory that the computer has in total in kilobytes.