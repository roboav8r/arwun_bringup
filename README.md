# arwun_bringup

Launch files and parameters for the [Arwun](https://github.com/roboav8r/arwun)
field data-collection rig — a Jetson Orin Nano carrying an Intel RealSense
D435i, writing rosbag2 bags.

`ament_cmake`. This is the **integration package**: it starts the RealSense
driver, the joystick, the robot description and the recorder together, and owns
the parameter YAML for all of them. It `exec_depend`s on `arwun_description`
and `arwun_teleop`.

```bash
ros2 launch arwun_bringup record.launch.py
```

## Don't build this on its own

It is one of three package repos assembled by a meta-repo. Clone that instead —
it carries the setup, calibration and offload tooling, and the hardware notes
that explain why the parameters are what they are:

```bash
git clone https://github.com/roboav8r/arwun.git
cd arwun && vcs import src < arwun.repos
colcon build --symlink-install
```

`config/record_params.yaml` is worth reading before changing any of it. The
stream profiles are the result of benchmarking five of them on real hardware,
and at least two of the settings fail *silently* when mismatched — the comments
record which, and what the failure looks like.

## License

MIT — see [LICENSE](LICENSE).
