## Welcome to the uav-netsim Wiki!

Here we provide some test cases and scenarios for research purpose, and also the 'Build from source' tutorial for anyone who wants to customize the source code as needed.

### [1. Build from source](https://github.com/dukeb1212/uav-netsim/wiki/Build-from-source)
### [2. Scenario 1: One ground control station and one drone setup](https://github.com/dukeb1212/uav-netsim/wiki/One-ground-control-station-and-one-drone-setup)

## Architecture
The system's architecture contains 4 main components: network simulator (ns3, Linux tap devices), ROS 2 message-distributed system, 3D visualizer (UE4.27) and SITL with AirSim-PX4 integration. Here is the basic illustrator of the architecture.

![System Architecture](https://github.com/dukeb1212/uav-netsim/blob/master/image/UAV-NetSim-Architecture.png?raw=true)

### Network and communication (ns-3, ROS 2)
The UAV NetSim system uses ns-3 to model the network infrastructure and the ROS 2 message system to manage communication among components like UAVs, AirSim, and Unreal Engine. Each UAV is represented as a node in ns-3’s ad hoc network, which simulates a wireless communication environment. To connect each UAV to ns-3, a TAP device (a Linux-based Layer 2 virtual network interface) is set up in each UAV's isolated environment (e.g., Docker container or Linux network namespace). Using ns-3’s TAP bridge module, the TAP device acts as a virtual network interface for the UAV, redirecting Layer 2 (Ethernet frame) traffic from the UAV environment into ns-3’s simulated network infrastructure.

The ROS 2 publish-subscribe system in UAV NetSim enables communication among UAVs. Each UAV can publish telemetry data, status updates, and other information to topics, allowing other components to receive this data by subscribing to the relevant topics. ROS 2 also bridges AirSim and ns-3 using a message converter to synchronize data and parameters, supporting a cohesive simulation of UAV behavior and network performance.

### SITL and UAV simulation 
To simulate UAV behavior, a SITL tool is needed, such as Ardupilot, PX4-Autopilot, etc. The UAV NetSim system currently uses PX4-Autopilot for SITL simulation due to its compatibility with AirSim and simple Docker-based deployment. You can experiment with Ardupilot or other SITL tools, as the primary requirement is a connection between AirSim and the chosen SITL tool. AirSim provides a platform to configure and set up vehicle parameters and sensors. Unreal Engine visualizes the simulation environment via AirSim and can dynamically alter environmental conditions, affecting both the network and SITL setup.