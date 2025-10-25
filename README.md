# 🚗 Autonomous Formula Student Car — ROS 2 Pipeline

A modular ROS 2 (Humble) software stack for an autonomous Formula Student race car. The system integrates sensor drivers, SLAM, perception, path planning, and vehicle control into a cohesive pipeline running on Ubuntu 22.04.

> **Note**
> This repository is intended as a public showcase of the architecture and selected components. Some modules, configurations, and datasets may be private due to team and sponsor confidentiality.

---

## 📦 Prerequisites

* **Ubuntu 22.04 (Jammy)**
* **ROS 2 Humble** (desktop/full recommended)
* **gcc-12** (ensure `gcc` and `g++` point to version 12)
* System packages: `libpopt-dev`, `libqt5serialbus5-dev`, `cmake`, `cgal`, `pcl`
* ROS packages: `ros-humble-can-msgs`, `ros-humble-velodyne`
* Optional/External drivers: `peak-linux-driver` (install per vendor manual)

> If dependencies change over time, please update this section accordingly.

---

## 🛠️ Installation

```bash
# 1) Source ROS 2 environment
source /opt/ros/humble/setup.bash

# 2) Create a workspace and clone the repository
mkdir -p ~/ros2_ws/src && cd ~/ros2_ws/src
git clone git@github.com:nikodemseb/as_pipeline.git
cd ~/ros2_ws

# 3) Initialize submodules (if the repo uses them)
git submodule update --init --recursive

# 4) Ensure gcc-12 is the default (if multiple versions are installed)
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-12 120 \
  --slave /usr/bin/g++ g++ /usr/bin/g++-12
sudo update-alternatives --set gcc /usr/bin/gcc-12

# 5) Install dependencies via apt/rosdep
sudo apt update
sudo apt install -y libpopt-dev libqt5serialbus5-dev cmake libcgal-dev libpcl-dev
# rosdep resolves remaining ROS dependencies
rosdep update || true
sudo rosdep init || true
rosdep update
rosdep install --from-paths src --ignore-src -r -y

# 6) Build the workspace
colcon build --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release

# 7) Source the workspace (add to bashrc for convenience)
source install/setup.bash
echo "source $(pwd)/install/local_setup.bash" >> ~/.bashrc
```

### Optional: Install and Build Vendor Drivers

#### Livox LiDAR Driver (livox_ros_driver2)

```bash
cd ~/ros2_ws/src
git clone https://github.com/Livox-SDK/livox_ros_driver2.git
cd ..
colcon build --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release
```

#### ZED Camera Wrapper

```bash
cd ~/ros2_ws/src
git clone --recursive https://github.com/stereolabs/zed-ros2-wrapper.git
cd ..
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release
```

#### PEAK CAN Driver

Follow the vendor manual to install `peak-linux-driver`, then reboot if required.

---

## 🔧 Package & Node Overview

| Package/Node                       | Description                                                  |
| ---------------------------------- | ------------------------------------------------------------ |
| `controller`                       | Vehicle control module (path/trajectory tracking; MPC-ready) |
| `delaunay_pipeline`                | Path planning using Delaunay-based methods                   |
| `delaunay_python`                  | **Deprecated** planning prototype in Python                  |
| `example_sender_can`               | Playground for controller utils and CAN message testing      |
| `graph_slam_wrapper`               | Landmark-based SLAM via GTSAM (iSAM2)                        |
| `g2o_slam_wrapper`                 | SLAM implementation using g2o                                |
| `launch_files`                     | Centralized storage for launch files                         |
| `lidar_pipeline`                   | LiDAR point cloud processing and landmark detection          |
| `odom_preprocessing`               | Odometry preprocessing and filtering                         |
| `perception_filter`                | Landmark filtering based on recurrence/validation            |
| `pointcloud_transformer`           | TF to vehicle frame; point cloud transforms                  |
| `ros2_candecode` / `ros2_qtcanbus` | CAN bus decoding of vehicle state                            |

> Naming and module boundaries may evolve; check each package README for details.

---

## 🚀 Launch Files

All launch files are located in `launch_files/launch/`.

| Launch File                                                 | Purpose                                              |
| ----------------------------------------------------------- | ---------------------------------------------------- |
| `camera_launch.py`                                          | Starts ZED (or other) camera nodes                   |
| `can_*_launch.py`                                           | Launches CAN drivers/decoders/control modules        |
| `controller_launch.py`                                      | Brings up the vehicle control stack                  |
| `ekf_launch.py`                                             | Extended Kalman Filter for state estimation          |
| `lidars_launch.py`, `livox_launch.py`, `velodyne_launch.py` | Launch specific LiDAR drivers                        |
| `path_planning_launch.py`                                   | Starts path planning modules                         |
| `perception_launch.py`                                      | Full perception stack with landmark detection        |
| `slam_launch.py`                                            | SLAM node (`graph_slam_wrapper`) with odometry input |
| `transformer_launch.py`                                     | TF2 frame broadcasters/transformers                  |
| `ros_bag_single_launch.py`, `ros_bags_launch.py`            | Record configured topics (single or multiple files)  |
| `sensors_launch.py`, `sensors_bags_launch.py`               | Full sensor stack (without/with rosbag recording)    |

---

## 🧪 Running the System

Each command below targets a separate functional slice. Use what you need for testing days or module development.

```bash
# SLAM + odometry
ros2 launch launch_files slam_launch.py

# Perception stack
ros2 launch launch_files perception_launch.py

# Full sensor stack with recording (typical for track testing)
ros2 launch launch_files sensors_bags_launch.py

# Replay recorded data
ros2 bag play /path/to/your.bag
```

---

## 🧠 Development Workflow

* Create a feature branch using the convention: `<initial>.<lastname>/<feature>`

  * Examples: `l.hirsch/adjust_launch_files`, `n.zymla/mpc-improvements`
* Open a PR early and iterate via code reviews.
* Keep heavy data, credentials, and hardware-specific configs **out** of the repo. Use `.gitignore` and environment files.

---

## 📁 Repository Structure (suggested)

```
as_pipeline/
├─ docs/
│  ├─ architecture_diagram.png
│  ├─ perception_flowchart.png
│  └─ system_overview.md
├─ launch_files/
│  └─ launch/
├─ src/
│  ├─ controller/
│  ├─ perception/
│  ├─ planning/
│  ├─ slam/
│  ├─ can/
│  └─ utils/
├─ scripts/
├─ CMakeLists.txt
├─ package.xml
└─ README.md
```

---

## 🧰 Tech Stack

* **Languages:** C++, Python
* **Frameworks:** ROS 2 Humble, GTSAM, g2o, OpenCV, PCL
* **Drivers/Sensors:** Livox, Velodyne, ZED, CAN (PEAK)
* **Build:** CMake, colcon
* **Tools:** Docker (optional), Git

---

## 🙌 Credits & Contacts

Developed by members of the **RunningSnail Racing Team (OTH Amberg‑Weiden)**.

**Contacts**

* Lukas Hirsch — *Maintainer*
* Florian Krebs — *Perception/SLAM*
* Nikodem Zymla — *Team Lead / Planning & Control*

For inquiries: `nikodem.zymla@gmail.com`

---

## 🔒 Access to Full Codebase

This public repository highlights the architecture and selected modules. The full implementation (including proprietary configs and datasets) can be provided for review upon request.

---

## 📜 License

Specify a license for the public parts of this repository (e.g., **MIT** or **BSD-3-Clause**). Create a `LICENSE` file at the top level.

---

## ✅ Checklist (before you push)

* [ ] All external dependencies are listed under **Prerequisites**
* [ ] Launch files tested on Ubuntu 22.04 + ROS 2 Humble
* [ ] No secrets or proprietary configs in the repo
* [ ] `README.md` updated with any new modules or changes
* [ ] Optional: add a short demo video/GIF under `docs/`

