### Basic Usage
```python
>>> import navio
>>> nio = navio.Navio(rc_input_signal=navio.RC_MODE_SBUS)
>>> nio.PPM_enable()
>>> nio.PPM_read()
[1023, 1023, 351, 1023, 1695, 1695, 1695, 1695, 1023, 1023, 1023, 1023, 1023, 1023, 1023, 1023, 1, 1, 0, 0, 0, 0, 0, 0]
>>>
>>> def cbfunc(channel_data):
...     print("Yay, got a frame!")
...     print(repr(channel_data))
...     nio.PPM_disable()  # prevents infinite loop in interactive interpreter, normally not needed.
...
>>> nio.PPM_register_callback(cbfunc)
>>> nio.PPM_enable()
Yay, got a frame!
[1023, 1023, 351, 1023, 1695, 1695, 1695, 1695, 1023, 1023, 1023, 1023, 1023, 1023, 1023, 1023, 1, 1, 0, 0, 0, 0, 0, 0]
```

### Methods and properties
_instance method_ **PPM_enable**(_number_of_channels_=0)
 > Enables scanning of the PPM input pin.  
 > If the scanner is set to decode SBUS, setting the _number_of_channels_ parameter has no effect.
 >
 > Returns: _**None**_  
 > Parameters:
 >  * _number_of_channels_: (int) The number of channels in the PPM stream. If > 8 the parser will be set to 8 channels (current max.). This is also the case if set to 0 or omitted.
 >
 > _raises **OverflowError**_ if _number_of_channels_ is not within the range 0-255. 

_instance method_ **PPM_disable**()
 > Disables scanning of the PPM input pin.  
 >  
 > Returns: _**None**_  

_instance method_ **PPM_read**()
 > Reads the parsed channel values from the buffer.  
 > If the scanner is set to decode SBUS, there will be 16 proportional channels (0-2047), 2 digital channels (0-1), a frame-drop flag (0-1) and a fail-safe flag (0-1). The other 4 list items are set to 0. This is independent of the amount of channels your tx actually has.  
 > If the scanner is set to decode PPM or PPM_RAW, there will be 1-8 (depending on _number_of_channels_ set) proportional channels (PPM: 0-2047, PPM_RAW: 1000-2000us). The other list items are set to 0.
 >  
 > Returns: (list of ints) Parsed channel values. The list is always 24 items long, with the surplus items set to _0_.

_instance method_ **PPM_register_callback**(_callback=**None**_)
 > Registers a callback function to be called upon reception of a valid frame.  
 > The callback function should accept a list as the single parameter. The passed list is identical to the one returned by _PPM_read()_.  
 > To disable the callback, call this function without parameters.  
 > Only one callback can be registered at a time. Setting a new callback replaces the previous one (if set).
 > This function always disables scanning of the PPM input pin, as to not corrupt any data. You will have to  manually call _PPM_enable()_ afterwards if you want the scanning enabled again.  
 >  
 > Returns: _**None**_  
