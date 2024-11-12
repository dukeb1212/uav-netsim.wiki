## Welcome to the uav-netsim Wiki!

Here we provide some test cases and scenarios for research purpose, and also the 'Build from source' tutorial for anyone who wants to customize the source code as needed.

### 1. [Build from source](https://github.com/dukeb1212/uav-netsim/wiki/Build-from-source)
### 2. [Scenario 1: One ground control station and one drone setup.](https://github.com/dukeb1212/uav-netsim/wiki/One-ground-control-station-and-one-drone-setup)

## Architecture
The system's architecture contains 4 main components: network simulator (ns3, Linux tap devices), ROS 2 message-distributed system, 3D visualizer (UE4.27) and SITL with AirSim-PX4 integration. Here is the basic illustrator of the architecture.

![System Architecture](https://github.com/dukeb1212/uav-netsim/blob/master/image/UAV-NetSim-Architecture.png?raw=true)


