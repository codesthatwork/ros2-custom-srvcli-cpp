# entri_ros2_srvcli_cpp

A ROS 2 (Jazzy) C++ package that implements a custom service and client for a smart-factory **robot task allocation** system.

- **Service:** `allocate_robot_task` (custom type `RobotTask`)
- **Service node:** accepts a task request and allocates it based on the task ID
  - Even `task_id` → `success = true`, response `Task <task_name> allocated successfully.`
  - Odd `task_id` → `success = false`, response `Task <task_name> rejected.`
- **Client node:** waits for the service, sends `task_id = 42` and `task_name = "Move_To_A"`, and logs the response

## Package structure

```
entri_ros2_srvcli_cpp/
├── CMakeLists.txt
├── package.xml
├── README.md
├── srv/
│   └── RobotTask.srv
└── src/
    ├── service_node.cpp
    └── client_node.cpp
```

## Service definition (`srv/RobotTask.srv`)

```
int32 task_id
string task_name
---
bool success
string task_response
```

## Prerequisites

- Ubuntu 24.04
- ROS 2 Jazzy installed (`/opt/ros/jazzy`)
- `colcon` build tools (`sudo apt install python3-colcon-common-extensions`)

## Build

Place this package inside the `src` folder of a ROS 2 workspace, then build from the workspace root.

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone <repo-url> entri_ros2_srvcli_cpp

cd ~/ros2_ws
source /opt/ros/jazzy/setup.bash
colcon build --packages-select entri_ros2_srvcli_cpp
source install/setup.bash
```

Check that both executables were installed:

```bash
ros2 pkg executables entri_ros2_srvcli_cpp
```

## Run

Use two terminals. Source the workspace in each one.

**Terminal 1 — service node**

```bash
source /opt/ros/jazzy/setup.bash
source ~/ros2_ws/install/setup.bash
ros2 run entri_ros2_srvcli_cpp service_node
```

**Terminal 2 — client node**

```bash
source /opt/ros/jazzy/setup.bash
source ~/ros2_ws/install/setup.bash
ros2 run entri_ros2_srvcli_cpp client_node
```

## Expected output

**Terminal 1 (service node)**

```
[INFO] [rclcpp]: Incoming request
task_id: 42
task_name: Move_To_A
```

**Terminal 2 (client node)**

```
[INFO] [rclcpp]: Task allocation status: True. Response: Task Move_To_A allocated successfully.
```

## Troubleshooting

| Problem | Fix |
|---|---|
| `Package not found` / `No executable found` | Run `source ~/ros2_ws/install/setup.bash` in that terminal after building |
| Client keeps printing `service not available, waiting again...` | Start `service_node` first in another terminal |
| Stale build errors | `rm -rf build install log` in the workspace root, then rebuild |
