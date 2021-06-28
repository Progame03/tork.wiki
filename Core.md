## Core
### TorkWheel
A simplified version of Unity's `Wheel Collider`. Much of the information of this is in the Intro section above.

### Ackermann
Tork uses Ackermann steering to turn the wheels in a realistic manner.

### Motor
Essentially the engine of the vehicle. Has a `maxTorque` field that determines the maximum torque it can deliver. It also distributes it among the wheels smartly using the `Ackermann` component of the vehicle. Currently it only supports `All Wheel Drive` with other modes in the works (wheels can be individually marked as "driven").
  
`Value` is the normalized value of the engines output. So `.5` would mean the engine is creating `maxTorque/2` torque.
  
`maxReverseInput` is the highest negative `value` the engine will output. This is because engines usually reverse at and up to a lower speed.

### Brakes
Very similar to `Motor` except that it applies braking torque on the wheels. Please see source to see the similarities.

### Steering
A layer of added feature over `Ackermann`. It stores the maximum steer angle the `Ackermann` will be sent as well as the rate at which the steering happens.
