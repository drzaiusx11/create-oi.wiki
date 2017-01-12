## on(event, cb)
Attach an event handler function for a given event.

events:
### `ready` 
The `ready` event is triggered once the Create has started up and is ready to accept further commands.

Data passed to callback: None
### `bump`
A `bump` event is triggered when one of the Create's 3 bumper is hit.

Data passed to callback: Object with 'which' property with possible values of 'left', 'right' or 'forward'
### `wheeldrop`

### drive(forwardVelocity, radius)

### rotate(rotationalVelocity)