# ROS 2 self-driving car

Our car for the UEH Creative Robot Contest 2026 (Team 7). It runs ROS 2 on a Jetson Nano, follows the right lane line with a camera and stops for obstacles with a LiDAR.

![Lane line and green light found in a video from the contest track](docs/lane_and_light.jpg)

*Testing the lane and traffic light detection on a video from the contest track.*

## Hardware

- NVIDIA Jetson Nano 4 GB
- IMX219 CSI camera, 640 x 480 at 30 fps
- RPLIDAR C1
- Yahboom ROS board V3.0, JGB37-520 motors (1:30, with encoder), 65 mm wheels

## How it drives

The main program is `src/crc_sim/crc_sim/starter_node.py`. It runs 20 times per second.

- It looks only for the right lane line, in `lane_detector.py`. A top-hat filter removes the glare of the ceiling lights on the dark track.
- A PD controller (Kp = 0.0035, Kd = 0.0008) and the gyro keep the car in its lane. It drives at 0.38 m/s on straights and 0.18 m/s in corners.
- When the line is lost it slows to 0.16 m/s and goes on until the line is back.
- It stops when the LiDAR sees something closer than 0.28 m. After the tunnel it can also drive around a stopped car.
- When it sees the ramp sign, it holds its heading with the IMU and drives at 0.42 m/s for 5 seconds.
- A web page shows the camera, the lane view, speed and battery. The car waits until START is pressed there.

## Run

On the car, after the setup in [docs/jetson_setup.md](docs/jetson_setup.md) (Vietnamese):

```bash
python3 deploy_to_jetson.py   # from the computer: copy src/ to the car and build
car start "PYTHONUNBUFFERED=1 ros2 launch crc_sim run_with_viewer.launch.py"   # on the car
```

Then open `http://<car-ip>:8080` and press START. The values to tune are in [docs/tuning.md](docs/tuning.md).

## Folders

- `src/crc_sim/`: our driving code, in the package given by the contest
- `video_vision_lab/`: lane, traffic light and sign detection tested on a recorded video
- `analysis/`: speed and path measurements from the simulator
- `lane_fix/`: an earlier version of the lane following
- `simulation_round/`: report and video of Nguyen Tuan Kiet's entry in the simulation round

## Team and credits

Tran Dinh Anh Tuan and Nguyen Tuan Kiet, University of Economics Ho Chi Minh City (UEH).

`crc_car/`, `src/crc_team/` and `UEH_CRC_2026_Student_Kit/` were provided by the contest organizers.
