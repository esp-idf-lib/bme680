bme680
======

Driver for the Bosch BME680 environmental sensor: temperature, barometric
pressure, relative humidity and a gas resistance that changes with the mix of
volatile organic compounds in the air.

The driver speaks I2C, the chip also has an SPI mode that is not implemented
here. It answers on ``0x76`` (``SDO`` to ground) or ``0x77`` (``SDO`` to VDDIO);
``bme680_init_desc()`` rejects any other address with ``ESP_ERR_INVALID_ARG``.
The datasheet allows 1.2–3.6 V on both VDD and VDDIO, and the driver sets the port
to 1 MHz — the chip supports 3.4 MHz, but the ESP-IDF I2C master does not, and
on a weak bus even 1 MHz may need lowering the ``I2C_FREQ_HZ`` constant.

Values
------

A measurement cycle produces four quantities, available in integer or floating
point form: temperature in °C (×100), pressure in Pa (hPa in the float
structure), humidity in %RH (×1000) and the gas resistance in ohms. An axis
that was not measured keeps its invalid marker — ``INT16_MIN`` for the
temperature and zero for the rest in ``bme680_values_fixed_t``, and
``-327.68f``/``0.0f`` in ``bme680_values_float_t``. The sensor skips whatever is
set to ``BME680_OSR_NONE``. Temperature cannot be skipped while pressure or
humidity is enabled: both are compensated with the temperature of the same
cycle, and ``bme680_set_oversampling_rates()`` rejects that combination.

The gas resistance is not a calibrated quantity: it depends on the heater
temperature, the humidity and the age of the sensor, so treat it as a relative
signal rather than a concentration.

Measuring
---------

``bme680_measure_fixed()`` and ``bme680_measure_float()`` compute the duration of
the cycle, switch the chip to forced mode, sleep and read the results. The
duration comes from the datasheet — 1.25 ms to wake up, about 2.3 ms per
oversampled conversion of T, P and H, plus the heater time of the gas profile —
and is padded with a few milliseconds and one extra RTOS tick, so the call
blocks slightly longer than the chip needs.

The lower-level sequence is ``bme680_force_measurement()``,
``bme680_is_measuring()`` and ``bme680_get_results_fixed()`` or
``bme680_get_results_float()``. Starting a second measurement before the
results are read, or reading without a started measurement, returns
``ESP_ERR_INVALID_STATE``; a read while the conversion is running returns the
same error, and a status without new data returns ``ESP_ERR_INVALID_RESPONSE``.

After ``bme680_init_sensor()`` the sensor uses oversampling 1× on all three
axes, an IIR filter of 3 and heater profile 0 at 320 °C for 150 ms.

Gas measurement
---------------

The heater is described by ten profiles. ``bme680_set_heater_profile()`` stores a
target of 200…400 °C and a duration of 1…4032 ms, and
``bme680_use_heater_profile()`` selects the profile used by the next cycle or
disables gas measurement with ``BME680_HEATER_NOT_USED``. Profiles are written to
the chip immediately. Selecting a profile that was never configured returns
``ESP_ERR_INVALID_STATE`` instead of silently turning the gas measurement off.

Every gas reading carries two flags — the raw value is valid, and the heater was
stable during the measurement. When either is missing the driver warns and
leaves the resistance at zero, which is normal right after power-on.

Ambient temperature
-------------------

Pressure compensation uses the measured temperature of the same cycle, not this
value. The ambient temperature kept in the descriptor is an input of the heater
resistance calculation. It defaults to 25 °C and is never updated from the
measured temperature automatically; ``bme680_set_ambient_temperature()`` stores a
new value in the range −40…85 °C and rewrites the resistance of the configured
heater profiles. Values outside the range are rejected.

Limitations
-----------

- Only I2C is supported; the SPI mode of the chip is not implemented.
- The bus speed is a compile-time constant, not an argument of
  ``bme680_init_desc()``.
- The driver does not calibrate the gas sensor, does not keep a baseline and
  does not compute an air quality index.
- Humidity is not an input of the gas compensation: the driver converts the raw
  resistance and its range only. Humidity still changes the physical signal, so
  readings taken at very different humidity are not comparable.
- The descriptor mutex covers single register accesses, not a whole measurement
  cycle: two tasks calling ``bme680_measure_float()`` on one descriptor can
  interleave and get ``ESP_ERR_INVALID_STATE``.
- ``bme680_free_desc()`` deletes the mutex only; the bus belongs to i2cdev and is
  released by ``i2cdev_done()``.

.. doxygenfile:: bme680.h
