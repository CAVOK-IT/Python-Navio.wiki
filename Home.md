# Python-Navio
Python-Navio aims to be an easy to use, yet powerful, interface to the [Navio(+) shield](http://www.emlid.com/) for the [Raspberry Pi](https://www.raspberrypi.org/).

### Important!!!
This extension is in pre-alpha state. It is in no way stable and guaranteed to work correctly. Please use at your own risk! There are several (mayor) bugs still to fix and functionality to add, so please check back often for revised code and examples.

## Features
##### Current
 * IMU gyro/accel
 * ADC
 * Baro/temp.
 * FRAM read/write
 * GPS read-only
 * RGB-LED / PWM output
 * Futaba SBUS input/decoding
 * PPM input/decoding

##### Planned
 * Implement callback support for time consuming operations (like waiting for GPS messages).
 * GPS config writing
 * IMU magnetometer/compass
 * Proper calibration routines for gyroscopes/accelerometers/magnetometer

## Documentation
 * [Installation & Basic Usage](Basic-Usage)
 * [Importing, Setup and Initialization](Import-Setup-and-Init)
 * [IMU](IMU)
 * [ADC](ADC)
 * [Baro/temp](BARO)
 * [GPS](GPS)
 * [FRAM](FRAM)
 * [LED / PWM](PWM-&-LED)
 * [PPM / SBUS](PPM-&-SBUS)
 
