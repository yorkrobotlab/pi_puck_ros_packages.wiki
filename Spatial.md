## IMU Server

This node is responsible for publishing data from the IMU on the Pi-puck extension board (an LSM9DS1).

### Parameters

* `~rate`, `float`: the data publish rate in hertz (default: `10`).
* `~sample_rate`, `float`: the data sample rate in hertz (default: `128`). This should be set to the same as `~rate` if `~calculate_full_orientation` is `false.`
* `~calculate_full_orientation`, `bool`: whether to calculate the full 3D orientation using an AHRS system (default: `true`). This option can take up a lot of processing time on the Pi-puck so consider turning it off it you don't need the full 3D orientation, or switching to an external AHRS system.
* `tf_prefix`, `str`: the transform prefix for the sensor frames of reference.