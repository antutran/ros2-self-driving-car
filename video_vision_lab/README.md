# Vision tests on a recorded video

This folder tests lane, traffic light and sign detection on a video from the contest track, separately from the code on the car. The video itself is not in the repo because of its size. The path is set in `config.py`.

- `lane_detector.py`: top-hat filter against glare, then a second-order curve through the right line
- `traffic_light_detector.py`: finds the lamp that is on and its color
- `sign_detector.py`: template matching with the sign images in `images/`
- `ramp_sign_test.py`: finds the red triangle ramp sign in a photo
- `run_video.py`: plays the video with the results drawn on it
- `test_samples.py`: runs six scenes and saves the pictures in `snapshots/`

```bash
python3 video_vision_lab/run_video.py              # play, Q to quit
python3 video_vision_lab/run_video.py --scene 5    # jump to a scene (1 to 6)
python3 video_vision_lab/run_video.py --save-video out.mp4 --headless
python3 video_vision_lab/test_samples.py
```

Known problem: in scene 4 the STOP sign is read as a red light.
