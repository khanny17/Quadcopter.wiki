The sensors in our IMU don't give us readings in degrees. There is a bit of work that goes into taking the raw data from the sensors and converting that to some common units (specifically degrees).

### Gyroscope
The first thing we have to do for the gyroscope is convert the value we get from the sensor to degrees/sec. To do this, we just divide the raw value by a constant found in the datasheet for the gyroscope. The catch here though, is that a gyroscope does not measure an angle. Rather, it measures angular velocity, or how fast it is turning along each axis. 

To get a position from this value we use integration. If you don't know what that is, no problem! We can't perform exact integration in our discrete world, so you're off the hook. To get an angular position, you do something like this:

`angular_position = previous_angle + (angular_velocity * delta_time)`

Where "delta_time" is the time since you last measured the angle (usually a few milliseconds in our case). Why does this give us an angular position? Well, if we know where we were a moment ago, we take a look at how fast we've been turning for the past few milliseconds and say "Well, we've been spinning at 5 degrees per second for 5 milliseconds. That means we've turned 0.025 degrees from where we were before! (note that we ASSUME we've been going the same speed for the past few milliseconds - not the case in the real world)

In this way, we keep adding up the little changes and we now have a position in degrees. However, there is a problem. Remember when we made that little assumption? Well the world isn't perfect, and we get a tiny error every time we make this assumption. These little errors add up over time, and this is what causes our gyroscope to drift. This drift is why we need to use other sensors to keep ourselves accurate.

