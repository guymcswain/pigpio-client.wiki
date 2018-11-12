# Welcome to the pigpio-client wiki!
##  Latest pigpio-client release = v1.0.3
##  Latest pigpio release = V68
You'll want to update your Raspberry Pi with V68 of pigpio to get support for network socket keep-alive
and dead peer removal.

##  Next planned release v1.1.0
### New Features
- Automatic network socket reconnection on startup (available in `autoreconnect` branch)
- Dead network socket peer detection with 'disconnected' event (available in `autoreconnect` branch)
- Pigpio errors returned in descriptive text strings
- Debug messages enabled through environment variable
- New APIs: `gpio.pwm`, `gpio.clock`
### Patches
- Fix `gpio.notify` updates current level only on first call.
- Fix exception thrown when `gpio.endNotify` is called without a callback.
