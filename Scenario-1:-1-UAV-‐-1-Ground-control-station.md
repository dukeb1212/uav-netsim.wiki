**Here is the tutorial for the setup which involves one UAV and one ground control station in UAV NetSim.**

## 1. Prerequisites
- Unreal Engine 4.27
- AirSim Plugin
- PX4-Autopilot
- Ubuntu 22.04 (or WSL 2 with Ubuntu 22.04)

## 2. Overview
### 2.1. Description
In this scenario, we will simulate a simple setup with one ground control station (GCS) and one unmanned aerial vehicle (UAV). The GCS will monitor the UAV’s telemetry, position, and status through an ad hoc network modeled in ns-3. The UAV will send data such as GPS coordinates, battery status, and health status to the GCS, which responds with control commands as needed.

This setup is designed for testing basic network functionality and verifying real-time communication between the UAV and the GCS. The ns-3 simulator will create an ad hoc network using the IEEE 802.11a Wi-Fi model, and ns-3's TAP bridge module will connect the TAP devices in each environment, allowing packet-level communication through ns-3’s virtual network.

Here is the basic illustrator of scenario 1:
### 2.2. Components
- Ground control station: 
  - Name (Docker container or Linux network namespace): `uav1`
  - Network interface(s): `veth_uav1`
  - IPv4 Address: `10.0.0.1`
- UAV: 
  - Name (Docker container or Linux network namespace): `uav2`
  - Network interface(s): `eth0` `veth_uav2`
  - IPv4 Address: 
    - `eth0`: `172.30.0.2`
    - `veth_uav2`: `10.0.0.4`
- ns-3 Simulator:
  - Name (Docker container or Linux network namespace): `ns3_sim`
  - Network interface(s): `eth0` `veth_host1` `tap_uav1` `veth_host2` `tap_uav2`
  - IPv4 Address: 
    - `eth0`: `172.30.0.254`
    - `veth_host1`: `10.0.0.2`
    - `tap_uav1`: `10.0.0.3`
    - `veth_host2`: `10.0.0.5`
    - `tap_uav2`: `10.0.0.6`

### 2.3. Data Flow and Communication
- **_UAV Startup_**: Start an instance of PX4-Autopilot SITL to simulate flight behavior for the UAV. PX4 communicates with AirSim in Unreal Engine through TCP to provide simulation data, such as GPS position and sensor readings.  

- **_GCS and UAV Network Communication_**: The GCS and UAV establish a network link through ns-3’s simulated ad hoc network. Each component’s TAP device interfaces with ns-3, allowing Layer 2 traffic to pass through the ns-3 network, simulating a realistic wireless communication environment.  

- **_Telemetry and Control_**: An AirSim ROS 2 node running inside the UAV environment publishes telemetry data (e.g., location, battery level) to ROS 2 topics. The GCS subscribes to these topics, receiving real-time data updates. The GCS can send commands to the UAV (e.g., change altitude, navigate to a waypoint) through ROS 2, which directs these commands to the UAV’s flight controller. For a more friendly and interactive UI, QGroundControl (QGC) can be used as the GCS interface, providing a visual display of the UAV's position, health, and mission status, enabling users to send direct commands like changing waypoints or adjusting flight mode.  

- **_AirSim and Unreal Engine Integration_**: AirSim visualizes the UAV’s environment and flight path in Unreal Engine, providing a realistic 3D view.
Environmental variables in Unreal Engine (e.g., weather conditions, obstacles) can be adjusted to observe how the network and control systems handle different scenarios.  

- **_ns-3 Simulation Logging_**: ns-3 logs network events such as packet loss, latency, and throughput, which can be reviewed after the simulation to evaluate network performance and identify any bottlenecks.
