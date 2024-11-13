**Here is the tutorial for the setup which involves one UAV and one ground control station in UAV NetSim.**

## 1. Prerequisites
- Unreal Engine 4.27
- AirSim Plugin
- PX4-Autopilot
- Ubuntu 22.04 (or WSL 2 with Ubuntu 22.04)
- Docker

## 2. Overview
<details>
  <summary> Click here to expand</summary>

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

</details>

## 3. Tutorial  

Here are the steps to start the scenario's setup. Make sure you have already installed and built Unreal Engine 4.27, AirSim and PX4-Autopilot (no need to build PX4 if you are using Docker).  

### 3.1. Start Unreal Engine with AirSim plugin  

<details>
  <summary> Click here to expand</summary>

- Create a new Unreal Engine project and add the `AirSim/Unreal/Plugins` directory into the project's directory. (Or use the `Blocks` project under the directory `AirSim/Unreal/Environments/Blocks/`).  

- Build and run the project.  

- Inside Unreal Editor UI, go to `Windows -> World Settings` and change the game mode to AirSimGameMode.  

<p align="center">
  <img src="https://github.com/dukeb1212/uav-netsim/blob/master/image/ue4.27_ui/ue_world_setting.png?raw=true" alt="World Settings" width="45%" />
  <img src="https://github.com/dukeb1212/uav-netsim/blob/master/image/ue4.27_ui/ue_world_setting_airsim.png?raw=true" alt="AirSim Game Mode" width="45%" />
</p>

- Click the `Play` button. If you see the output "Waiting for TCP connection", then AirSim is successfully started.

![Game start](https://github.com/dukeb1212/uav-netsim/blob/master/image/ue4.27_ui/ue_game_start_default.png)

</details>

### 3.2. Running with Docker  

<details>
  <summary> Click here to expand </summary>

#### 3.2.1. Set up the environment variables  

- Create `.env` file inside the `uav-netsim/` directory.
  
  ```env
  AIRSIM_DIR=/path/to/AirSim
  PX4_DIR=/path/to/PX4-Autopilot
  WSL_HOST_IP=<WSL-IP-Address> # For WSL user, set to 'localhost' if using Ubuntu OS directly

*To find the WSL IP address, open command prompt in Windows and use `ipconfig`, find the IPv4 address of the WSL interface.*

 - **(For WSL user only)** Set up network route in Windows.
   Open `Command Prompt` in Administrator mode and run the command *(change the WSL_IP_ADDR to real WSL IP address)*.
   
   ```bash
   route add 172.30.0.0 MASK 255.255.255.0 <WSL_IP_ADDR> METRIC 1 -p  

#### 3.2.2. Set up AirSim Setting

- Copy `settings.json` to `~/Documents/AirSim`.

- **(WSL User)** Add these two values into `settings.json` at the vehicle's settings after `TcpPort`. Change the values to real IP addresses.

   ```json
   "LocalHostIp": "wsl-ip-addr",
   "ControlIp": "linux-eth0-addr",

_To find Linux eth0 address, go to Terminal and run the command `ip a`. The address must be in the WSL IP subnet._

#### 3.2.3. Start the setup script

- Inside `uav-netsim` directory, run the command:

	```bash
	sudo ./docker_setup.sh

![Docker setup](https://github.com/dukeb1212/uav-netsim/blob/master/image/terminal/docker_setup.png)

- Wait for the script to finish and then go back to Unreal Engine game screen. If the setup is done right, you should see the connect output on the Unreal Engine screen.

![UE Connected](https://github.com/dukeb1212/uav-netsim/blob/master/image/ue4.27_ui/ue_game_connected.png)

</details>

### 3.3. Testing

<details>
  <summary> Click here to expand </summary>

Here are some test cases to verify and evaluate the performance of the setup.

#### 3.3.1. Ping

This is a basic way to check the network connection between UAV and GCS. To perform ping check, you need to use the command `docker exec` to enter the isolated Docker environment.

- Enter the UAV (`uav2`) or the GCS (`uav1`).  

    ```bash
    docker exec -it uav2 bash

- Use `ping` command to perform ping check with ICMP. To get addresses of the UAV and GCS, go back to the [Overview](#2-overview) section.  

    ```bash
    ping 10.0.0.1

- Check the terminal output to see the ping result.

![Ping result](https://github.com/dukeb1212/uav-netsim/blob/master/image/terminal/terminal_ping_result.png)

#### 3.3.2. ROS 2 message

Here we will test the ROS 2 setup inside the system. ROS 2 is installed inside every environment but will not be automatically activated each time you enter the environment.

- First, we enter the UAV `uav2` environment.

    ```bash
    docker exec -it uav2 bash

- Activate ROS 2.

    ```bash
    . install/setup.sh

- Check the ROS 2 topics.

    ```bash
    ros2 topic list

- You should see many topics like `drone_location`, `drone_command`, `/airsim_node/uav1/gps/gps`, etc. Here is some information about those topics.

  - `drone_location`: position of the ns-3 node in the network simulation. It also contains the distance (m) from node's current position with the point `(0, 0, 0)` which is the position of the GCS. 

  - `drone_command`: command from the GCS.  

  - `/airsim_node/VEHICLE_NAME/gps/gps`: The current GPS coordinates of the UAV in the AirSim simulation environment.  

  - `/airsim_node/origin_geo_point`: GPS coordinates corresponding to global NED frame. This is set in the AirSim's [settings.json](https://github.com/dukeb1212/uav-netsim/blob/master/settings.json) file under the `OriginGeopoint` key. This will also be the coordinates of the GCS.  

  - For more information about AirSim ROS 2 topics list, checkout the page [AirSim ROS Wrapper](https://github.com/microsoft/AirSim/blob/main/docs/airsim_ros_pkgs.md)  

- Try to get some messages from any topic, for example here we will use the `drone_location` topic.

    ```bash
    ros2 topic echo drone_location

- The messages should be on the terminal output after a few seconds. If you did not run any command to control the UAV, it should return the position `(5, 0, 0)` by default.
</details>