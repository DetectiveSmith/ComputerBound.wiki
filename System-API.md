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