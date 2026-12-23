# CLAUDE.md

Guide for working in this repository.

## What it is

Code of the IROS 2025 paper "An Easy Method for Extrinsic Calibration of Camera and Time-of-Flight Sensor".
It finds the pose of an 8x8-zone ToF sensor relative to a camera from a target of three perpendicular planes:
two white walls (seen by the ToF sensor) and a chessboard on the floor that starts at the corner (seen by the camera).
Python scripts only; no packaging, requirements file, tests or recorded data.

## Architecture

- `configs/config.py`: serial port, sensor resolution, camera matrix K.
- `calib.py`: the whole method.
  - `rs_capture()`: live loop with a RealSense camera and a serial ToF sensor. Fits the two walls, finds the chessboard,
    its vanishing points and the board outline. Key `p` in the plot window appends one pose to `calib/<date>/plane_fitting.txt`.
  - `read_N_and_Vp()`: parses that file.
  - `calib_R()`: rotation by SVD, aligning wall normals (ToF) with vanishing directions (camera).
  - `calib_T()`: translation by least squares. The corner of the three planes must lie on both wall-floor lines in the image.
    The solution `t` is minus the ToF origin in the camera frame: `X_cam = R X_tof - t`.
  - `__main__` only captures; the solving step is commented out below it.
- `TOF_RANSAC.py` (`Plane`), `two_plane_fit.py`: plane fits. `two_planes_fitting` (walls forced perpendicular) is not called.
- `read_data_utils.py`: serial text format (`PythonDataStart`, then 8 rows of `| distance : sigma |`).
- `utils/rs_depth_eval.py`: RMS depth difference between ToF and RealSense, before and after calibration.
- ToF normals are ordered (row, column, depth); `calib_R` and `calib_T` swap the first two.

## Docker

The upstream repository has no Docker files. These were added: `Dockerfile`, `.dockerignore`, `docker/`.

```bash
docker build -t osrr/tianyou-nottingham__tof-camera-calibration:demo .
docker run --rm osrr/tianyou-nottingham__tof-camera-calibration:demo
docker run --rm osrr/tianyou-nottingham__tof-camera-calibration:demo \
  python docker/run_demo.py --seed 1 --close --inspect --poses 30 --repairs
```

- `docker/run_demo.py` runs the authors' functions unmodified and compares the result with the known pose.
- `docker/stand_ins/` holds **synthetic** devices, not the authors' code: `rig.py` (scene, camera and ToF images),
  `pyrealsense2.py`, `serial.py`, and `direction_visualization.py` (a module the authors import but did not publish).
- The demo prints `[demo] RESULT: PASS` or `FAIL` (exit code 0 or 1). The default scenario gives FAIL.
- CPU only, no network needed. `DEMO_OUT` sets the output folder.
