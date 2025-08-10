## System setup
To build the docker containing the whole ROS 2 software needed use the following command inside the repository:

```bash
docker compose build
```

## Communication with the differential drive firmware

To stablish communication with the firmware through micro-ROS library the micro-ROS communication service must be run:

```bash
docker compose run micro-ros-comm
```

## Visualization tools

To open Plotjuggler with communication with the system the following service must be run:

```bash
docker compose run plotjuggler
```

Also, there is a custom layout within the repository at [utils/plotjuggler_layout.xml](https://github.com/gonzafernan/vizcacha-ros2/blob/main/utils/plotjuggler_layout.xml) that could be useful to visualize the base topics used in the system.