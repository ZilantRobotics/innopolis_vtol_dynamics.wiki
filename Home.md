The UAV HITL simulator is designed to be modular. It supports:
- a few protocols: Cyphal, DroneCAN and MAVLink SITL,
- a few dynamics: Zilant General VTOL and Flight Goggles multicopter,
- a few vehicles: Quadcopter, Octorotor Coaxial, VTOL quadplane and VTOL Octoplane coaxial.

Here is a table with links to detailed instructions how to run the simulator of the primary supported modes:

| Mode | 3D-model | PX4 Airframe |
|-|-|-|
| [Cyphal PX4 Quadrotor X](https://github.com/ZilantRobotics/innopolis_vtol_dynamics/wiki/Cyphal-PX4-Quadrotor) <br /> ./docker.sh cq --force | <img src="assets/vehicles/quadrotor_x/3d_sim.png" width="256" alt="drawing"/> | <img src="https://dev.px4.io/v1.10_noredirect/assets/airframes/types/QuadRotorX.svg" alt="drawing" width="120"/> |
| [Cyphal Octorotor Coaxial](https://github.com/ZilantRobotics/innopolis_vtol_dynamics/wiki/Cyphal-PX4-Octorotor-Coaxial) <br /> ./docker.sh co --force | not supported yet | <img src="https://dev.px4.io/v1.10_noredirect/assets/airframes/types/OctoRotorXCoaxial.svg" alt="drawing" width="120"/> |
| Octorotor X <br /> (not yet) | <img src="assets/vehicles/octorotor_x/amazon1.png" width="256" alt="drawing"/> <br /> <img src="assets/vehicles/octorotor_x/amazon2.png" width="256" alt="drawing"/> | <img src="https://dev.px4.io/v1.10_noredirect/assets/airframes/types/OctoRotorX.svg" alt="drawing" width="120"/> |
| PX4-VTOL-Quadplane < br /><br /> [1. Cyphal](https://github.com/ZilantRobotics/innopolis_vtol_dynamics/wiki/Cyphal-PX4-VTOL-Quadplane) <br /> ./docker.sh csv --force <br /><br/ > [2. Dronecan](https://github.com/ZilantRobotics/innopolis_vtol_dynamics/wiki/Dronecan-PX4-VTOL-Quadplane) <br /> ./docker.sh dv --force | <img src="assets/vehicles/vtol_quadplane/3d_sim.png" width="256" alt="drawing"/> | <img src="https://dev.px4.io/master/assets/airframes/types/VTOLPlane.svg" alt="drawing" width="120"/> |
| [Cyphal PX4 VTOL Octoplane Coaxial](https://github.com/ZilantRobotics/innopolis_vtol_dynamics/wiki/Cyphal-PX4-VTOL-Octoplane-Coaxial) <br /> ./docker.sh cv8 --force | <img src="assets/vehicles/vtol_octoplane_coaxial/3d_sim.png" width="256" alt="drawing"/> | <img src="https://dev.px4.io/v1.10_noredirect/assets/airframes/types/VTOLPlaneOcto.svg" alt="drawing" width="120"/> |

