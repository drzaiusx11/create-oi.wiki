## on(event, cb)
Attach an event handler function for a given event.

events:
### `ready`, 
callback data: null
When `ready` is triggered the Create has started up and is ready to accept further commands.
### `bump`, 
object with 'which' property that can have a value of 'left', 'right' or 'forward'
When `bump` is triggered
### `wheeldrop`

### drive(forwardVelocity, radius)

### rotate(rotationalVelocity)