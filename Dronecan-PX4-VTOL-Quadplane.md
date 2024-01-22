# 1. Prerequisites

**1.1. Software dependency**

It is expected that you have the latest version of [autopilot-tools](https://pypi.org/project/autopilot-tools/) python package. You can install it with the following command:

```
pip install autopilot-tools
```

**1.2. Use the latest version of the repository**

It is expected that you clone the latest version of the repository and updated the submodules.

```bash
git clone https://github.com/ZilantRobotics/innopolis_vtol_dynamics.git --recursive
```

If you are not sure that your version is the latest, don't forget to:

```bash
git pull
git submodule update --init --recursive
```

**1.3. Build the image**

Build the docker image:

```bash
./scripts/docker.sh b
```

**1.4. Connect everything together**

It is expected that all your hardware are connected together.

An example of a connection of [CUAV v5+ autopilot](https://docs.px4.io/master/en/flight_controller/cuav_v5_plus.html) and [RL-sniffer](https://docs.raccoonlab.co/guide/programmer_sniffer/) is shown in the picture below.

<img src="assets/sniffer_connection.png" alt="drawing" width="600"/>

It is expected to use CAN1 on the autopilot side.

# 2. Run the docker container

```bash
./scripts/docker.sh dv --force # dq is abbreviation of dronecan_vtol
```

> It is expected that QGC will not be running at the time of the configuration. During the configuration the autopilot is restarted several times, and QGC will not allow the script to connect to the autopilot.

The `--force` option runs the `scripts/configure.sh` script that is responsible for autopilot configuration. It uploads the latest suitable PX4-Autopilot firmware, makes reset to default and loads parameters described in the following config files located in this repository:
- configs/px4/v1.14/standard_vtol/airframe.yaml
- configs/px4/v1.14/standard_vtol/dronecan.yaml
- configs/px4/dronecan.yaml
- configs/px4/common.yaml

The autopilot will have the Motors Geometry as shown on the picture below:

<img src="assets/vehicles/vtol_quadplane/actuators.png" width="600" alt="drawing"/>

The `dv` command runs the launch file that brings up all required ROS-nodes and tells to load ROS parameters from the following files located in dynamics repository:
- config/vehicle_params/vtol_7kg/params.yaml
- config/vehicle_params/aerodynamics_coeffs.yaml
- config/vehicle_params/sim_params.yaml

An example of how the script works (speed x4):

![](assets/dronecan_vtol_quadplane.gif)

# 3. (optionally) Run gui_tool

![](assets/dronecan_gui_tool.gif)

# 4. (optionally) Run the 3D-simulator and choose the model

<img src="assets/vehicles/vtol_quadplane/3d_sim.png" width="600" alt="drawing"/>

# 5. Fly

Control the vehicle with QGC.

![](assets/qgc_vtol_quadplane.gif)
