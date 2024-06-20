`SENSOR` : `HAP`, `MID-360`

`OS & ROS` : `Ubuntu 20 & ROS 1 Noetic`, `Ubuntu 22 & ROS 2 Humble`

`ROS 1 & 2 DRIVER` : `livox_ros_driver2`

# Livox-SDK2

Click to see the original [README.md](./README_ORIGINAL.md)

- **Build**

  ```bash
  # clone
  cd ~/
  git clone https://github.com/dasol-aero/Livox-SDK2.git

  # make and install
  cd ~/Livox-SDK2/
  mkdir build && cd build
  cmake .. && make -j
  sudo make install

  # ldconfig
  sudo ldconfig
  ```
