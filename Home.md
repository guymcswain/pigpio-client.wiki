# Welcome to the pigpio-client wiki!
##  Latest pigpio-client release = v1.2.0
##  Latest pigpio release = V68
You'll want to update your Raspberry Pi with V68 of pigpio to get support for network socket keep-alive
and dead peer removal.

##  v1.2.0
### New APIs
- **`gpio.glitchSet(steady, cb)`** Sets a glitch filter (0-300000) on gpio in microseconds. Only effects notifications. [`gpioGlitchFilter`](http://abyz.me.uk/rpi/pigpio/cif.html#gpioGlitchFilter)
- **`gpio.setServoPulsewidth(pulseWidth, cb)`** Starts servo pulses on gpio. Pulsewidth can be set to 0 (off) and from 500 (most anti-clockwise) to 2500 (most clockwise). Be aware that you can damage your servo when setting a too high pulseWidth. A value of 1500 (mid-point) is a good starting point to check range of your servo. [`gpioServo`](http://abyz.me.uk/rpi/pigpio/cif.html#gpioServo)
### Documentation cleanup
- Readme.md: Fix link to pigpio library, fix usage examples, add new APIs.
