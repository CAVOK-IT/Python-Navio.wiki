# Python-Navio
## PWM / LED
### Basic Usage
```python
>>> import navio
>>> nio = navio.Navio()
>>> # Set LED RGB value
>>> nio.PWM_set_led(255, 0, 0)      # red
>>> nio.PWM_set_led(0, 255, 0)      # green
>>> nio.PWM_set_led(0, 0, 255)      # blue
>>> nio.PWM_set_led(125, 125, 125)  # approx half-intensity white
>>> nio.PWM_set_led()               # off

>>> # Set PWM output
>>> # Available channels is 1 - 13
>>> # Available values are 0 - 4095
>>> nio.PWM_set(4, 2048)            # set channel 4 to a value of 2048
```

### Methods and properties
_instance method_ **PWM_get_frequency**()  
 > Get the current PWM operating frequency.  
 >  
 > Returns: (float) The current PWM frequency.

_instance method_ **PWM_set_frequency**(_frequency_)  
 > Set the PWM operating frequency.
 > As the output frequency is created by applying a divider on the internal 25MHz clock, the exact frequency might differ from what you set here. The actual set frequency is the returned value.
 >
 > Returns: (float) The actual frequency set.  
 > Parameters:  
   * _frequency_: (float) PWM frequency in Hz. Valid frequency range is 24.0 to 1526.0 Hz.  
 >  
 > _raises **ValueError**_ if you try to set an out-of-range frequency.  

_instance method_ **PWM_set_led**(_R_ = 0, _G_ = 0, _B_ = 0)  
 > Set the RGB values (0-255) of the on-board LED.  
 >  
 > Returns: _**None**_  
 > Parameters:  
   * _R_: (int) The value to be set for the red LED.  
   * _G_: (int) The value to be set for the green LED.  
   * _B_: (int) The value to be set for the blue LED.  
 >  
 > _raises **OverflowError**_ if values are not within the range 0-255.  

_instance method_ **PWM_set_pulse**(_channel_, _length_ = 0, _offset_ = 0)  
 > Set the PWM pulse length (0-4095) of the specified channel (1-13).  
 > 
 > Returns: _**None**_  
 > Parameters:  
   * _channel_: (int) The PWM channel to set the pulse for.
   * _length_: (int) The length of the PWM pulse to set.
   * _offset_: (int) The offset to start the pulse at.  
 >  
 > _raises **ValueError**_ if _channel_ < 1 or _channel_ > 13 (will _raise **OverflowError**_ if channel > 254 or negative).  
 > _raises **ValueError**_ if _length_ < 0 or _length_ > 4095.  

_instance method_ **PWM_set_pulse_ms**(_channel_, _ms_)  
 > Set the PWM pulse length in milliseconds for the specified channel.  
 >  
 > Returns: _**None**_  
 > Parameters:  
   * _channel_: (int) The PWM channel to set the pulse for.  
   * _ms_: (int) The length of the PWM pulse in ms.  
 >  
 > _raises **ValueError**_ if _channel_ < 1 or _channel_ > 13 (will _raise **OverflowError**_ if channel > 254 or negative).  

_instance method_ **PWM_set_pulse_us**(_channel_, _us_)  
 > Set the PWM pulse length in microseconds for the specified channel.
 >  
 > Returns: _**None**_  
 > Parameters:  
   * _channel_: (int) The PWM channel to set the pulse for.  
   * _us_: (int) The length of the PWM pulse in us.  
 >  
 > _raises **ValueError**_ if _channel_ < 1 or _channel_ > 13 (will _raise **OverflowError**_ if channel > 254 or negative).  