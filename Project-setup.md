To setup the project, do the following steps:
```
git clone --recurse-submodules https://github.com/annikaul/researchproject.git
cd researchproject
git submodule update --remote hyperspace
git submodule update --remote chadbench
cd chadbench
git submodule update --recursive --init src/chad_ros/
cd src/
git clone -b ros2 --recursive https://github.com/ouster-lidar/ouster-ros.git
git clone -b feature/ros2 --recursive https://github.com/vectr-ucla/direct_lidar_inertial_odometry.git
```

How to use the research project code is explained step by step in the README files.