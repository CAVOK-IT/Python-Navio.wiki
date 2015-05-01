# Python-Navio
## ADC
### Basic Usage
    >>> import navio
    >>> nio = navio.Navio()
    >>> nio.ADC_read_all()
    (571.75, 0.0, 0.0, 0.0)

### Config
_instance method_ **ADC_get_mux_mode**()  
  > Gets the current ADC multiplexer mode.  
  > Returns: one of the constants defined below.

_instance method_ **ADC_set_mux_mode**(mux_mode)  
  > Sets the ADC multiplexer mode.  
  > Returns: ***None***  
  > Parameters:
  >  * mux_mode: see the constants defined below.  
  >
  > _raises_ ***ValueError*** if an invalid mode is passed as the argument.  

_instance method_ **ADC_get_gain**()  
 > Gets the current ADC gain.

_instance method_ **ADC_set_gain**(gain)  
 > Sets the ADC gain.
 > Allowable values:
_instance method_ **ADC_get_mode**()  
_instance method_ **ADC_set_mode**(mode)  
_instance method_ **ADC_get_rate**()  
_instance method_ **ADC_set_rate**(rate)  
_instance method_ **ADC_read**()  
_instance method_ **ADC_read_all**()  

#### Constants
###### Gain
`ADC_GAIN_0`  
`ADC_GAIN_1`  
`ADC_GAIN_2`  
`ADC_GAIN_4`  
`ADC_GAIN_8`  
`ADC_GAIN_16`

###### MUX Mode
`ADC_MUX_AIN0_AIN1`  
`ADC_MUX_AIN0_AIN3`  
`ADC_MUX_AIN1_AIN3`  
`ADC_MUX_AIN2_AIN3`  
`ADC_MUX_AIN0_GND`  
`ADC_MUX_AIN1_GND`  
`ADC_MUX_AIN2_GND`  
`ADC_MUX_AIN3_GND`

###### Mode
`ADC_MODE_CONT`  
`ADC_MODE_SINGLE`

###### Rate
`ADC_RATE_8`  
`ADC_RATE_16`  
`ADC_RATE_32`  
`ADC_RATE_64`  
`ADC_RATE_128`  
`ADC_RATE_250`  
`ADC_RATE_475`  
`ADC_RATE_860`

