# NAV-C: SLAM & Nav2 on Simulated KUKA youBot

Research deliverable for [issue #34](https://github.com/rp-course-2026-2027/brain/issues/34) (`team-NAV-C`).

Builds on NAV-A's KUKA youBot simulation environment (`gokulkchenchani/youbot_nav2_ros2` @ `53d1ca9` + the three URDF/build patches from `research/nav-a-find-youbot-gazebo`) and adds:

- **2D SLAM mapping** with two selectable ROS 2 Humble backends:
  - **Cartographer 2D** (`slam_backend:=cartographer`, default — aligned with NAV-A #30 and ready for dual-lidar expansion)
  - **SLAM Toolbox** (`slam_backend:=slam_toolbox`, modern ROS 2 successor to ROS 1 `slam_gmapping`)
- **Nav2 path planning and holonomic control** (`nav_c_navigation`) tuned for the omnidirectional KUKA youBot base (`OmniMotionModel` AMCL, holonomic DWB local planner, holonomic `velocity_smoother`, accurate rectangular footprint, NavFn A* global planner, and BehaviorServer recoveries).
- **Programmatic goal execution & verification scripts** (`send_nav_goal.py`, `verify_stack.py`) and offline configuration unit tests (`tests/unit/`).

## Layout

```text
research/nav-c/
├── README.md
├── docker/                    # ROS 2 Humble + Gazebo Classic + Cartographer + SLAM Toolbox + Nav2
├── patches/                   # NAV-A URDF and build patches for youbot_nav2_ros2 @ 53d1ca9
├── scripts/
│   ├── setup_sim.sh           # Downloads pinned youbot_description + youbot_gazebo and applies patches
│   └── save_map.sh            # Saves /map (.pgm + .yaml) and optional Cartographer .pbstream
├── nav_c_navigation/          # ROS 2 package: configs, launch files, goal client, smoke test
├── maps/                      # Saved map artifacts
├── docs/nav2-slam-report.md   # Technical report, upstream bug analysis, and Lyrical/MuJoCo notes
└── tests/unit/                # Offline config & contract tests
```

## Quick Start (Docker)

Requires Docker Engine with Compose v2 (`docker compose`).

### 1. Build image and fetch simulation packages

```bash
cd research/nav-c/docker
docker compose build
docker compose up -d sim
docker exec -it nav-c-sim-headless scripts/setup_sim.sh
docker exec -it nav-c-sim-headless bash -ic "colcon build --symlink-install --base-paths sim nav_c_navigation"
```

For GUI windows (Gazebo + RViz2) on Linux hosts:

```bash
xhost +SI:localuser:root
docker compose --profile gui up -d gui
```

Replace `nav-c-sim-headless` with `nav-c-sim-gui` in the commands below and pass `gui:=true use_rviz:=true`.

### 2. One-command Live SLAM + Nav2 Demo

Starts Gazebo (`youbot_empty.world` with `test_zone` arena), spawns the youBot, launches 2D Cartographer SLAM, and brings up Nav2:

```bash
docker exec -it nav-c-sim-headless bash -ic \
  "ros2 launch nav_c_navigation demo_slam_nav2.launch.py gui:=false use_rviz:=false slam:=true slam_backend:=cartographer"
```

To use **SLAM Toolbox** instead of Cartographer:

```bash
docker exec -it nav-c-sim-headless bash -ic \
  "ros2 launch nav_c_navigation demo_slam_nav2.launch.py gui:=false use_rviz:=false slam:=true slam_backend:=slam_toolbox"
```

### 3. Verify Topics, TF Tree, and Nav2 Lifecycle

In a second terminal:

```bash
docker exec -it nav-c-sim-headless bash -ic "ros2 run nav_c_navigation verify_stack.py"
```

### 4. Send Autonomous Navigation Goals

Single goal `(x=1.5, y=0.5, yaw=0.0)` in `map` frame:

```bash
docker exec -it nav-c-sim-headless bash -ic \
  "ros2 run nav_c_navigation send_nav_goal.py --x 1.5 --y 0.5 --yaw 0.0"
```

Multi-waypoint square route:

```bash
docker exec -it nav-c-sim-headless bash -ic \
  "ros2 run nav_c_navigation send_nav_goal.py --demo-route"
```

### 5. Mapping Workflow (Teleop + Save Map + Navigate with AMCL)

1. Start simulation:
   ```bash
   docker exec -it nav-c-sim-headless bash -ic "ros2 launch nav_c_navigation sim.launch.py gui:=true"
   ```
2. Start SLAM (Cartographer or SLAM Toolbox):
   ```bash
   docker exec -it nav-c-sim-headless bash -ic "ros2 launch nav_c_navigation slam_cartographer.launch.py use_rviz:=true"
   # or:
   docker exec -it nav-c-sim-headless bash -ic "ros2 launch nav_c_navigation slam_toolbox.launch.py use_rviz:=true"
   ```
3. Drive around the arena with keyboard teleop (supports omnidirectional motion):
   ```bash
   docker exec -it nav-c-sim-headless bash -ic "ros2 run teleop_twist_keyboard teleop_twist_keyboard"
   ```
4. Save the map (add `--pbstream` when using Cartographer):
   ```bash
   docker exec -it nav-c-sim-headless bash -ic "scripts/save_map.sh test_zone --pbstream"
   ```
5. Stop SLAM and run Nav2 with `map_server` + AMCL on the saved map:
   ```bash
   docker exec -it nav-c-sim-headless bash -ic \
     "ros2 launch nav_c_navigation nav2_bringup.launch.py slam:=false map:=/nav-c/maps/test_zone.yaml use_rviz:=true"
   ```
6. Send a goal (waits for AMCL and sets the initial pose to origin):
   ```bash
   docker exec -it nav-c-sim-headless bash -ic \
     "ros2 run nav_c_navigation send_nav_goal.py --wait-for-amcl --set-initial-pose --x 1.5 --y 0.0"
   ```

## Offline Unit Tests

```bash
pytest research/nav-c/tests/unit/
```

See [docs/nav2-slam-report.md](docs/nav2-slam-report.md) for the full design rationale, upstream bug findings, and Lyrical/MuJoCo migration notes.
