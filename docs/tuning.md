# Tuning

The values are ROS 2 parameters at the top of `src/crc_sim/crc_sim/starter_node.py`.

| Parameter | Value | What it does |
| --- | --- | --- |
| `target_right_x` | 600 px | Where the right line should be in the 640 px image. Lower moves the car to the right, higher moves it to the left. |
| `straight_speed` | 0.38 m/s | Speed on straights |
| `corner_speed` | 0.18 m/s | Speed in corners. Much lower and the inner wheel can stall. |
| `lost_line_speed` | 0.16 m/s | Speed while the line is lost |
| `kp` | 0.0035 | Higher reacts faster, too high makes the car weave |
| `kd` | 0.0008 | Damps the weaving |
| `deadzone` | 10 px | Errors smaller than this are ignored |
| `max_steer_step` | 0.06 rad/s | Largest steering change per cycle |
| `stop_distance` | 0.28 m | LiDAR distance at which the car stops |
| `ramp_boost_speed` | 0.42 m/s | Speed on the ramp, for `ramp_boost_sec` = 5 s |

Motor, camera and wheel settings are in `crc_car.env`. On the car the file is `~/crc_car.env`. `car-tune` changes the left and right motor gains there.
