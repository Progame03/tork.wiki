## Add Ons
AddOns are scripts that can be used to add or modify the vehicles behaviour. These derive from `VehicleAddOn` so that `Vehicle` can store them in a list and provide `GetAddOn<T>()` a method that allows any consumer to access the add on by type.

The add ons shipped with Tork are

### CenterOfMassAssigner
Assigns the center of mass of the vehicle. It is to be attached on a GameObject that represents the center of mass. You'd pretty much always need this class. Use it to make sure your center of mass is lower else the vehicle will flip on sharp turns.

### AntiRoll
Vehicles in real life also have anti roll bars that try to keep the vehicle grounded based on the difference in compression of the horizontally opposite wheels. So when you're taking a sharp right turn, the anti roll bars help ensure you don't flip the car anti-clockwise (to the left). 
  
### DownForceVsSpeed
Applies a down force on the car to simulate better aerodynamics. You'd normally want a linear curve
  
### MidAirStabilization
A pretty arcadish feature that tries to ensure that the vehicle lands flat on the ground. When the vehicle is in the air it applies counter torque based on the orientation. 

### MidAirSteering
Another arcasish feature that allows the vehicle to be steered in air.

### MaxSteerAndleVsSpeed
Used to mimic real life driving by changing the max angle by which the wheels will rotate. Unless you're a bad driver, you won't steer the wheels all the way at high speeds and flip it. This class simulates that.

### TorkWheelViewSync
Synchronises the wheel meshes with the rotation and position of their respective `TorkWheel` objects.

### SimpleSoundController
Very simplified placeholder Sound controller until drivetrain behavior is done (example provided)