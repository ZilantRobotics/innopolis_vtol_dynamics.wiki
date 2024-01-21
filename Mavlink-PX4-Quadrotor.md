# 1. Prerequisites

**1.1. Use the latest version of the repository**

It is expected that you clone the latest version of the repository and updated the submodules.

```bash
git clone https://github.com/ZilantRobotics/innopolis_vtol_dynamics.git --recursive
```

If you are not sure that your version is the latest, don't forget to:

```bash
git pull
git submodule update --init --recursive
```

**1.2. Build the image**

Build the docker image:

```bash
./scripts/docker.sh b
```


# 2. Run the docker container

```bash
./scripts/docker.sh sitl_flight_goggles
```

> It doesn't need any additional autopilot configuration.

# 3. Run PX4 SITL flight stack

If you have ubuntu-20.04 with installed ROS-melodic and PX4-Autopilot software in used, you can just try to run `roslaunch px4 px4.launch vehicle:=iris`.

Here, it is recommended trying to run PX4 SITL flight stack in Docker.

> The instruction is based on [gist](https://gist.github.com/PonomarevDA/1a600056a3c01cebae878b642dafe6ea).

```bash
# 1. Download the Dockerfile:
mkdir PX4-Autopilot-Docker && cd PX4-Autopilot-Docker
wget https://gist.githubusercontent.com/PonomarevDA/1a600056a3c01cebae878b642dafe6ea/raw/Dockerfile

# 2. Build the Docker image:
docker build -t px4-sitl .

# 3. Run in interactive mode:
docker container run --rm -it --net=host px4-sitl /bin/bash

# 4. Then run launch file:
roslaunch px4 px4.launch vehicle:=iris
```

# 3. Run the 3D-simulator and choose the model

<img src="assets/vehicles/quadrotor_x/3d_sim.png" width="600" alt="drawing"/>

# 4. Fly

Control the vehicle with QGC.
