# Chessboard AR with OpenCV

A rotating cloud of 1,000 points follows a chessboard as the camera moves. The demo estimates the board pose in each frame, projects a 3D sphere onto the video, and displays the camera position in board coordinates.

![Rotating point cloud projected onto a chessboard](https://github.com/qowngus33/chessboard-ar/assets/83813866/b8adda79-f421-4782-9602-8083d69a908e)

## Run the demo

Use Python 3.10 on a desktop with a display. Run these commands from the repository root in a fresh environment. The example pins NumPy because the script uses the legacy `np.float` alias.

```bash
python -m pip install numpy==1.23.5 opencv-python==4.8.1.78 matplotlib==3.7.5
python pose_estimation.py
```

The sample [video](data/chessboard.MOV) and [calibration](result/calibration_results.txt) are included. Press **Space** to pause, any key to resume, or **Esc** during playback to exit.

## Use another camera

1. Record a board with 10 × 7 inner corners. The example assumes a square size of 0.025 m.
2. Set the video path and board dimensions in [the calibration script](camera_calibration_to_txt.py) and [the pose demo](pose_estimation.py). Back up the sample calibration before regenerating it.
3. Run `python camera_calibration_to_txt.py` and inspect the result with [the distortion correction viewer](distortion_correction_from_txt.py).

To change the shape of the overlay, start with [the point sampler](sample_point_from_orbit.py).

## Read the overlay

[The pose loop](pose_estimation.py) detects 70 inner corners and uses `solvePnP` to estimate the board-to-camera transform. The overlay shows the **camera center in board coordinates**, computed as `-R.T @ t`. Its units follow the square size used in calibration.

The point cloud rotates by π/8 on each successful detection. When the board leaves the frame, the overlay disappears until the corners are detected again. If the video opens without an overlay, check the inner-corner count and whether the full pattern is visible.
