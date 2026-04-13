# PawnBot Technical Design Document
> Partially generated with knowledge from tutorials [starting here](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Configuring-ROS2-Environment.html) and [stopping around here](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Monitoring-For-Parameter-Changes-Python.html). Features/Tasks generated from this.

> Allegedly the 2d stuff used for turtlesim is old ros1 stuff and ros2 hardly works with it. Reason why going for Gazebo straight out the gate. May not be true and I may verify if Gazebo turns out to be complicated af or I cant find a partially completed URDF.

## 1. Executive Summary

**Project Name**: PawnBot - Room Explorer Robot Simulation

**Goal**: Build a 4-wheeled differential drive robot with simulated LIDAR navigating a 15m × 15m room, goal/waypoint orientated. 

**Timeline**: Due Date 2026/04/27 (2 weeks)

---

## 2. Problem Statement

This project serves as a comprehensive learning exercise for ROS2 development, simulating a real-world robot deployment scenario. The robot will navigate autonomously using goal waypoints while producing LIDAR data for obstacle detection and SLAM mapping.

---

## 3. System Architecture

### High-Level Block Diagram

```mermaid
flowchart TB
    subgraph Client_Layer
        WP[Waypoint Client<br/>Python]
    end

    subgraph Nav_Stack
        Nav2[Navigation Stack<br/>Nav2]
    end

    subgraph Control_Layer
        CB[Control Bridge<br/>rclpy / ros2_control]
    end

    WP --> Nav2
    Nav2 --> CB

    subgraph ROS2_DDS
        DDS[ROS 2 DDS Layer]
    end

    Nav2 --> DDS
    CB --> DDS

    subgraph Nodes
        SLAM[SLAM Node<br/>slam_toolbox]
        LIDAR[LIDAR Driver]
        MOTOR[Motor Controllers<br/>ros2_control]
    end

    DDS --> SLAM
    DDS --> LIDAR
    DDS --> MOTOR

    subgraph Data
        MAP[Map Publisher]
        ROBOT[Robot URDF/Xacro]
    end

    SLAM --> MAP
    MOTOR --> ROBOT

    subgraph Simulation
        GAZEBO[Gazebo<br/>All Phases]
    end

    ROBOT --> Simulation

    subgraph Deployment
        K8S[MicroK8s<br/>Phase 7]
    end

    Simulation --> K8S
```

---

## 4. Robot Platform Specification

### 4.1 Physical Dimensions

| Parameter | Value |
|-----------|-------|
| Length    | 0.8m  |
| Width     | 0.8m  |
| Height    | 0.25m |
| Mass      | ~10kg (estimated) |

### 4.2 Wheel Configuration

- **Drive Wheels (2)**: left and right sides - differential drive
- **Caster Wheels (2)**: front and back sides - omnidirectional rollers for stability
- **Wheel Diameter**: 0.1m (suggested)
- **Track Width**: 0.6m (between drive wheels)

### 4.3 Sensor Configuration

| Sensor | Type | Topic | Description |
|--------|------|-------|-------------|
| LIDAR | Simulated LaserScan | `/scan` | 360 deg coverage, 0.1m - 10m range |
| Odometry | tf transform | `/odom` | Wheel encoder simulation |

### 4.4 URDF and Xacro

The robot model is defined in Xacro (XML Macros), which is a macro language that generates URDF at build time. URDF (Unified Robot Description Format) is the XML format ROS2 uses to describe a robot's kinematics, geometry, and sensors. Xacro is preferred over raw URDF because it supports variables, includes, and macros — making large robot descriptions maintainable.

**Required links:**
- Base link (chassis)
- 2 drive wheel links with joint physics
- 2 caster wheel links (fixed or floating)
- LIDAR sensor link (simulated)
- TF transforms for odometry

The Xacro file is processed at launch time by `robot_state_publisher`, which parses it into URDF and broadcasts the TF tree.

---

## 5. Learning Progression (Phased Implementation)

By using Gazebo from Phase 1, we avoid a mid-project simulator migration and instead build on a consistent physics environment throughout. The time saved from eliminating migration is reinvested in `ros2_control` (Phase 6), which is the production-standard hardware abstraction layer.

| Phase | Topic | ROS2 Concepts | Duration |
|-------|-------|---------------|----------|
| 1 | Gazebo Setup + Basic Movement | URDF/Xacro, Publishers, cmd_vel, geometry_msgs/Twist | Day 1-2 |
| 2 | LIDAR Reading | Subscribers, sensor_msgs/LaserScan, RViz | Day 2-4 |
| 3 | Obstacle Avoidance | Services, Actions, nav_msgs | Day 4-5 |
| 4 | Navigation2 | Nav2 stack, lifecycle nodes, DWB controller | Day 5-7 |
| 5 | SLAM Mapping | slam_toolbox, OccupancyGrid, map persistence | Day 7-9 |
| 6 | ros2_control | Hardware abstraction, diff_drive_controller, lifecycle | Day 9-10 |
| 7 | MicroK8s Deployment | K8s manifests, Helm, ArgoCD GitOps | Day 10-13 |
| 8 | C++ Optimization | rclcpp, performance, lifecycle (optional) | Day 13-14 |

---

## 6. Package Structure

```
ros2_ws/
├── WORKSPACE                 # Root Bazel workspace definition
├── BUILD                     # Root Bazel build definition
└── src/
    ├── pawnbot_description/      # URDF, xacro, meshes
    │   ├── BUILD             # Bazel build rules for description
    │   ├── urdf/
    │   │   └── pawnbot.urdf.xacro
    │   ├── meshes/
    │   └── launch/
    │       └── robot_state_publisher.launch.py
    │
    ├── pawnbot_control/          # ros2_control config, control bridge
    │   ├── BUILD            
    │   ├── launch/
    │   │   └── controller.launch.py
    │   ├── config/
    │   │   └── controllers.yaml
    │   └── src/
    │       └── control_bridge.py
    │
    ├── pawnbot_navigation/       # Nav2, SLAM, waypoint handler
    │   ├── BUILD  
    │   ├── launch/
    │   │   ├── nav2_bringup.launch.py
    │   │   └── slam.launch.py
    │   ├── config/
    │   │   ├── nav2_params.yaml
    │   │   └── slam_params.yaml
    │   └── src/
    │       ├── waypoint_client.py
    │       └── navigator.py
    │
    ├── pawnbot_gazebo/           # Gazebo world, plugins
    │   ├── BUILD  
    │   ├── worlds/
    │   │   └── room15x15.world
    │   ├── launch/
    │   │   └── gazebo.launch.py
    │   └── models/
    │       └── obstacles/
    │
    └── pawnbot_tests/            # Unit and integration tests
        ├── test/
        │   ├── test_lidar.py
        │   ├── test_navigation.py
        │   └── test_control.py
        └── scripts/
            └── run_tests.sh
```

**Workspace note**: The project uses **Bazel** for all builds and tests. Instead of `colcon`, use `bazel build //...` to build the entire workspace or `bazel build //src/pawnbot_description/...` for specific packages. Bazel ensures hermetic builds and strictly manages all dependencies via the `WORKSPACE` file.

---

## 7. ROS2 Interfaces

### 7.1 Published Topics

| Topic | Type | Description |
|-------|------|-------------|
| `/scan` | sensor_msgs/LaserScan | LIDAR scan data |
| `/odom` | nav_msgs/Odometry | Robot odometry |
| `/map` | nav_msgs/OccupancyGrid | SLAM map (when active) |
| `/tf` | tf2_msgs/TFMessage | Transform tree |

### 7.2 Subscribed Topics

| Topic | Type | Description |
|-------|------|-------------|
| `/cmd_vel` | geometry_msgs/Twist | Velocity commands |
| `/goal_pose` | geometry_msgs/PoseStamped | Navigation goal |

### 7.3 Services

| Service | Type | Description |
|---------|------|-------------|
| `/reinitialize_global_localization` | std_srvs/srv/Empty | Re-seed AMCL localization estimate |
| `/reset_odom` | std_srvs/srv/Empty | Reset odometry |

### 7.4 Actions

| Action | Type | Description |
|--------|------|-------------|
| `/navigate_to_pose` | nav2_msgs/NavigateToPose | Navigate to goal |
| `/follow_waypoints` | nav2_msgs/FollowWaypoints | Follow waypoint list |

---

## 8. Navigation Behavior

### 8.1 Goal Navigation Mode
- Accepts PoseStamped goals via action client
- Uses Nav2 stack with DWB controller
- Autonomous path planning and obstacle avoidance

### 8.2 Waypoint Mode
- Accepts list of waypoints via FollowWaypoints action
- Sequential navigation between points
- Useful for patrol/tour scenarios

### 8.3 Switch Mechanism
- Service or parameter to toggle between modes
- Goal navigation: single target pose
- Waypoint mode: array of PoseStamped

---

## 9. Simulation Environment

### 9.1 Gazebo (All Phases)

Gazebo is used as the sole simulator throughout this project. Using a single simulator eliminates the migration overhead that comes with starting in a 2D simulator and porting to 3D physics later — a process that involves rewriting launch files, reconfiguring plugin interfaces, and revalidating all navigation parameters from scratch.

**Tradeoff**: Gazebo is heavier than a 2D simulator and iteration cycles are slightly slower. Mitigate this by keeping the initial world simple (flat floor, box obstacles) and avoiding complex mesh assets until Phase 5+.

**Key features used:**
- Full 3D physics (ODE engine)
- Realistic sensor simulation via Gazebo plugins
- Plugin-based LIDAR (`libgazebo_ros_ray_sensor`)
- Differential drive plugin (`libgazebo_ros_diff_drive`)

### 9.2 Room World (15m x 15m)
- Indoor environment with walls
- Static box obstacles for navigation testing
- Open area for goal waypoint testing
- Keep the initial world lightweight — add obstacle complexity incrementally

---

## 10. ros2_control Integration (Phase 6)

`ros2_control` is the standard ROS2 hardware abstraction layer. It separates the *what* (controller logic) from the *how* (hardware or simulator interface), making it straightforward to swap between simulation and physical hardware.

### 10.1 Components

- **`diff_drive_controller`**: Takes `/cmd_vel` and converts to left/right wheel velocity commands
- **`joint_state_broadcaster`**: Publishes `/joint_states` from encoder feedback
- **Hardware interface**: In simulation, Gazebo acts as the hardware interface via `gazebo_ros2_control`

### 10.2 Why Not Skip It

For a learning project it is tempting to write a simple custom control bridge and move on. However, `ros2_control` is what you will encounter on any real robot platform (TurtleBot4, Clearpath, etc.), and the lifecycle management patterns it uses are directly reused in Nav2. Learning it here pays forward to every later phase.

### 10.3 controllers.yaml

```yaml
controller_manager:
  ros__parameters:
    update_rate: 50

diff_drive_controller:
  ros__parameters:
    left_wheel_names: ["left_wheel_joint"]
    right_wheel_names: ["right_wheel_joint"]
    wheel_separation: 0.6
    wheel_radius: 0.05
    publish_rate: 50.0
```

---

## 11. MicroK8s Deployment Architecture

### 11.1 Design Principles

- **Autonomy**: Independent MicroK8s cluster on each robot ensures operation during network failures
- **Reliability**: No pod eviction risk during disconnections
- **Consistency**: GitOps-based fleet management for declarative updates

### 11.2 Architecture Components

```mermaid
flowchart TB
    subgraph Git_Server
        GIT[Git Repository<br/>Helm Charts + Manifests]
    end

    subgraph Central_Management
        ARGO[ArgoCD<br/>GitOps Controller]
    end

    GIT -->|Pull| ARGO

    subgraph Robot_1_MicroK8s
        direction LR
        R1P1[nav2-stack] --- R1P2[slam-toolbox]
        R1P2 --- R1P3[lidar-driver]
        R1P3 --- R1P4[control-bridge]
    end

    subgraph Robot_2_MicroK8s
        direction LR
        R2P1[nav2-stack] --- R2P2[slam-toolbox]
        R2P2 --- R2P3[lidar-driver]
        R2P3 --- R2P4[control-bridge]
    end

    ARGO -->|Sync| R1P1
    ARGO -->|Sync| R2P1
```

### 11.3 Network Configuration

**DDS Multicast**: The critical setting is `hostNetwork: true`, which allows ROS2 DDS discovery to work across pods using the host network interface rather than the pod overlay network.

**ROS_DOMAIN_ID isolation**: Each robot must set a unique `ROS_DOMAIN_ID` environment variable in its pod specs. Without this, robots on the same LAN will receive each other's topics, causing unpredictable navigation behaviour. Set this as a K8s environment variable per deployment:

```yaml
env:
  - name: ROS_DOMAIN_ID
    value: "1"   # Unique per robot
```

For multi-robot fleets, consider also providing a custom DDS XML profile (`FASTRTPS_DEFAULT_PROFILES_FILE`) to restrict discovery to specific interfaces or subnets.

### 11.4 Deployment Manifests

```yaml
# Example K8s manifest structure
apiVersion: apps/v1
kind: Deployment
spec:
  template:
    spec:
      hostNetwork: true     # Required for DDS multicast
      # hostPID and hostIPC are NOT needed for ROS2 and should be omitted
      # unless a specific use case requires them — they add unnecessary
      # security exposure.
      containers:
        - name: pawnbot
          env:
            - name: ROS_DOMAIN_ID
              value: "1"
          securityContext:
            privileged: true   # Required only for /dev access (physical sensors)
      volumes:
        - name: dev
          hostPath:
            path: /dev
        - name: ros-sockets
          hostPath:
            path: /run
```

### 11.5 GitOps Workflow

1. **Source**: Git repository with Helm charts and K8s manifests
2. **Controller**: ArgoCD pulls from Git, deploys to MicroK8s cluster
3. **Update Flow**: Git push → ArgoCD sync → Robot updated

### 11.6 Phase 7 Integration Steps

1. Containerize with Docker using `osrf/ros:humble-ros-base` as the base image (see Section 12)
2. Create Helm charts for each ROS2 package
3. Test on single MicroK8s node
4. Validate DDS communication across pods with correct `ROS_DOMAIN_ID`
5. Load image via Buildah `.tar` (see Section 13)

---

## 12. Docker / Container Setup

Containerizing ROS2 has several non-obvious requirements. The base image and entrypoint setup below handle the most common pitfalls.

### 12.1 Base Image

Use the official OSRF image:

```
osrf/ros:humble-ros-base
```

For simulation, use the desktop variant which includes Gazebo:

```
osrf/ros:humble-desktop
```

### 12.2 Dockerfile

```dockerfile
FROM osrf/ros:humble-ros-base

# Install project dependencies
RUN apt-get update && apt-get install -y \
    ros-humble-nav2-bringup \
    ros-humble-slam-toolbox \
    ros-humble-ros2-control \
    ros-humble-diff-drive-controller \
    && rm -rf /var/lib/apt/lists/*

# Copy workspace
WORKDIR /ros2_ws
COPY src/ src/

# Build
RUN /bin/bash -c "source /opt/ros/humble/setup.bash && colcon build --symlink-install"

# Entrypoint: source ROS2 + workspace on every container start
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
CMD ["bash"]
```

### 12.3 entrypoint.sh

```bash
#!/bin/bash
set -ex
source /opt/ros/humble/setup.bash
source /ros2_ws/install/setup.bash
exec "$@"
```

**Why this matters**: Without sourcing both `setup.bash` files in the entrypoint, ROS2 packages and nodes will not be discoverable when the container starts. This is the most common containerization failure point for ROS2.

---

## 13. CI/CD Pipeline and Testing

### 13.1 GitHub Actions Pipeline

```yaml
# .github/workflows/ros2-ci.yml
name: ROS2 CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  # Code Quality
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run linting
        run: |
          bazel test //src/pawnbot_control:lint_tests

  # Unit Tests
  unit-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run all tests
        run: bazel test //src/...


  # Container Build (Buildah - Airgapped Friendly)
  container-build:
    runs-on: ubuntu-latest
    needs: [unit-test]
    steps:
      - uses: actions/checkout@v3
      - name: Install Buildah
        run: sudo apt-get install -y buildah
      - name: Build OCI image
        run: |
          buildah bud -t pawnbot:latest -f Dockerfile
      - name: Save image to file
        run: |
          buildah push pawnbot:latest docker-archive:pawnbot-${{ github.sha }}.tar
      - name: Upload artifact
        uses: actions/upload-artifact@v3
        with:
          name: pawnbot-image
          path: pawnbot-${{ github.sha }}.tar

  # K8s Manifest Validation
  validate-k8s:
    runs-on: ubuntu-latest
    needs: [container-build]
    steps:
      - name: Download artifact
        uses: actions/download-artifact@v3
        with:
          name: pawnbot-image
      - name: Validate K8s manifests
        run: |
          kubectl apply --dry-run=client -f k8s/manifests/
```

**Note**: Buildah creates a portable `.tar` image file that can be transferred to MicroK8s clusters via USB or LAN without needing a container registry. This simulates air-gapped deployment scenarios.

### 13.2 Testing Strategy

#### 13.2.1 Unit Tests (Per Package)

| Package | Test Framework | Coverage Target |
|---------|----------------|-----------------|
| pawnbot_control | pytest + pytest-coverage | 80% |
| pawnbot_navigation | pytest | 70% |
| pawnbot_description | xacro validation | N/A |

#### 13.2.2 Integration Tests

- **LIDAR to Navigation**: Verify LaserScan → obstacle avoidance
- **Goal to Motion**: Verify PoseStamped → cmd_vel output
- **SLAM Consistency**: Verify map updates with movement

#### 13.2.3 Test Execution

```bash
# Run all workspace tests
bazel test //src/...

# Run tests for a specific package
bazel test //src/pawnbot_navigation/...

# Run with coverage (if bazel-coverage installed)
bazel coverage //src/...
```

### 13.3 Quality Gates

- [ ] Linting passes (ament_lint, flake8, black)
- [ ] Unit tests > 70% coverage
- [ ] All integration tests pass
- [ ] Buildah image builds successfully
- [ ] Image loads on MicroK8s node
- [ ] K8s manifest validates (kubectl --dry-run)

### 13.4 ament_lint Configuration

```xml
<!-- pawnbot_control/package.xml -->
<export>
  <build_type>ament_python</build_type>
</export>
```

```bash
# Run all ament_lint checks
colcon test --packages-select pawnbot_control --cmake-args -DCMAKE_BUILD_TYPE=Debug

# Run specific linters
ament_flake8 src/
ament_pep257 src/
ament_copyright src/
```

---

## 14. Acceptance Criteria

### Phase 1: Gazebo Setup + Basic Movement
- [ ] Robot URDF loads correctly in Gazebo
- [ ] Robot responds to cmd_vel messages
- [ ] RViz displays robot model and TF tree

### Phase 2: LIDAR Reading
- [ ] LIDAR publishes valid LaserScan data
- [ ] RViz displays laser scans overlaid on robot

### Phase 3: Obstacle Avoidance
- [ ] Robot detects obstacles via LaserScan
- [ ] Reactive avoidance behaviour triggers correctly

### Phase 4: Navigation2
- [ ] Nav2 stack starts without errors
- [ ] Robot navigates to given PoseStamped goal
- [ ] Obstacle avoidance functions during navigation

### Phase 5: SLAM
- [ ] slam_toolbox produces valid OccupancyGrid
- [ ] Map persists and updates during robot movement
- [ ] Robot can localize within map

### Phase 6: ros2_control
- [ ] diff_drive_controller manages wheel velocity
- [ ] joint_state_broadcaster publishes joint states
- [ ] Navigation stack integrates with ros2_control without regression

### Phase 7: MicroK8s
- [ ] Buildah creates portable image (.tar)
- [ ] Image loads on MicroK8s cluster
- [ ] Helm charts deploy to MicroK8s
- [ ] ROS2 communication works across pods with correct ROS_DOMAIN_ID isolation

### Phase 8: C++ Optimization (Optional)
- [ ] Critical paths use rclcpp
- [ ] Performance meets real-time requirements

### Final Acceptance
- [ ] Robot autonomously navigates 15m x 15m room
- [ ] Accepts goal waypoints via action client
- [ ] LIDAR detects obstacles in real-time
- [ ] SLAM generates valid map
- [ ] Deployed on MicroK8s with GitOps

---

## 15. Timeline

| Day | Phase | Deliverables |
|-----|-------|--------------|
| 1-2 | Phase 1 | Robot URDF, Gazebo world, basic movement |
| 2-4 | Phase 2 | LIDAR integration, RViz visualization |
| 4-5 | Phase 3 | Obstacle avoidance, services |
| 5-7 | Phase 4 | Nav2 integration, goal navigation |
| 7-9 | Phase 5 | SLAM mapping functional |
| 9-10 | Phase 6 | ros2_control, diff_drive_controller |
| 10-13 | Phase 7 | MicroK8s deployment, Buildah images |
| 13-14 | Phase 8 | C++ optimization (if time permits) |

---

## 16. Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Gazebo simulation performance | Medium | Use simple world geometry, avoid complex meshes early |
| Nav2 tuning difficult | High | Start with default params, adjust incrementally |
| ros2_control integration complexity | Medium | Phase 6 is intentionally after Nav2 is stable; ros2_control is additive |
| MicroK8s resource constraints | Medium | Optimize container sizes, use minimal images |
| DDS cross-robot interference | Medium | Set unique ROS_DOMAIN_ID per robot from the start |

---

## 17. References

- [ROS2 Documentation](https://docs.ros.org/en/humble/)
- [Navigation2 Docs](https://navigation.ros.org/)
- [slam_toolbox](https://github.com/SteveMacenski/slam_toolbox)
- [ros2_control Documentation](https://control.ros.org/humble/index.html)
- [Gazebo Sim Documentation](https://gazebosim.org/docs)
- [MicroK8s Documentation](https://microk8s.io/docs)
- [ArgoCD Documentation](https://argo-cd.readthedocs.io/)
- [OSRF ROS Docker Images](https://hub.docker.com/r/osrf/ros)