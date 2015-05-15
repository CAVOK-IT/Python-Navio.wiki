```python
>>> import navio
>>> nio = navio.Navio(rc_input_signal=navio.RC_MODE_SBUS)
>>> nio.PPM_enable()
>>> nio.PPM_read()
[1023, 1023, 351, 1023, 1695, 1695, 1695, 1695, 1023, 1023, 1023, 1023, 1023, 1023, 1023, 1023, 1, 1, 0, 0, 0, 0, 0, 0]
```

