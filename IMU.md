# Python-Navio
## ADC
### Basic Usage
```python
>>> import navio
>>> nio = navio.Navio()
>>> # Read accelerometer and gyroscope data
>>> ((ax, ay, az), (gx, gy, gz)) = nio.IMU_get_motion6()
>>> # Read accelerometer, gyroscope and magnetometer data
>>> ((ax, ay, az), (gx, gy, gz), (mx, my, mz)) = nio.IMU_get_motion9()
```

### Methods and properties
_instance method_ **IMU_get_motion6**()  
 > Gets IMU gyroscope and accelerometer data.  
 >  
 > Returns: (tuple of tuples of floats) Accelerometer and gyroscope readings.  

_instance method_ **IMU_get_motion9**()  
 > Gets IMU gyro, accelerometer and magnetometer data.  
 >  
 > Returns: (tuple of tuples of floats) Accelerometer, gyroscope and magnetometer readings.  