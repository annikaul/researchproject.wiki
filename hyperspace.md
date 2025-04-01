# General
The hyperspace module is responsible for processing the data saved by the chadbench module into a colored point cloud.

# Usage
The files that were created for the module research project, are in the directory hyperspace/akresearchproject. There are two main python scripts that are run: calibration.py and project_pc.py. For the researchproject, those scripts are only run from the chadbench scripts.

# Camera Calibration 
The calibration.py script is used for calibrating a camera. This script should be run via the calibrate-camera.sh script in the chadbench project (see README of chadbench) if the extrinsic parameters of the camera might have been changed (e.g. it was rotated). If available, the script takes an existing calibration file, creates a Pinhole Camera model from the parameters and optimizes the calibration by comparing a camera image to an image projected from the point cloud with the pinhole camera model. In the end, the new calibration is saved into a file.

# Project Colored Point Cloud
Once the camera was calibrated, the script project_colored_pc.py can be run via the chadbench script show-colored-pc.sh (see README of chadbench). With calibration file, a pinhole camera model is created. For each data pair (e.g. /cam_00000000/00000001/... and /lidar_00000000/00000001/...) a point cloud is colored in with the lidar data and camera images. The individual point clouds are composed to one big colored point cloud and presented to the user.