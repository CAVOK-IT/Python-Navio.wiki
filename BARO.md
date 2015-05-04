# Python-Navio
## Baro / temperature
### Basic Usage
```python
>>> import navio
>>> nio = navio.Navio()
>>> nio.BARO_get_temp_and_press()
{'press': 999.8275756835938, 'temp': 34.181156158447266}
```

### Methods and properties
_instance method_ **BARO_get_temp_and_press**()
 > Gets calculated temperature (in degrees Celsius) and pressure (in mbar).  
 >  
 > Returns: (dict) Measured pressure and temperature.
