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

![Scenario 1](https://github.com/dukeb1212/uav-netsim/blob/master/image/Scenario1.png)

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

#### 3.3.3. Running orbit mission

To test the abilities of ns-3 network infrastructure, you can run a simple flight mission and capture information as you needed. Here we will setup a mission for the UAV to takeoff about 10m above the current position, then set a position as the orbit center on QGroundControl UI and run the orbit mission. If you are using the default setting of ns-3 Wi-Fi setup inside UAV NetSim, which is IEEE 802.11a, the orbit center should be placed 5-10m away from the takeoff position. This is to test the maximum range between the UAV and GCS to allow a clear communication.  
Inside both UAV and GCS environments, there is a ROS 2 package to draw the current position of the UAV to a matplot figure in Python and store the result to the directory `uav-netsim/result` ordered by date. Make sure to run this package in both UAV and GCS environments as this will show the difference between the actual positions of the UAV (from the UAV itself) and the received positions by the GCS, then we can determine what will be the maximum range of the network.  

**QGroundControl Setup**
- Go to [QGC Installation Guide](https://docs.qgroundcontrol.com/master/en/qgc-user-guide/getting_started/download_and_install.html) and follow the guide to install QGC to your OS.  

- Start QGC, click the Q logo on the top left of the UI then choose `Application Settings`. Go to `Comm Links` tab, click the `Add` button, enter the information about the computer that running the setup. The default protocol and port of PX4 SITL is UDP and 18570. If you are running QGC on Windows with UAV NetSim on WSL 2, add the Linux `eth0` IP address to the `Server Addresses` field. Finally, scroll down and click the `OK` button to confirm the settings. Here is an example setting image of QGC:  

![QGC Settings](https://github.com/dukeb1212/uav-netsim/blob/master/image/qgroundcontrol/qgc_settings.png)

Here are the steps to run this test case.
- Follow the Unreal Engine and Docker setup tutorial in [Start Unreal Engine with AirSim plugin](#31-start-unreal-engine-with-airsim-plugin) and [Running with Docker](#32-running-with-docker).

- After the output `Ground control connected` show on Unreal Engine UI, you can also run some previous tests to check the network setup.

- Open QGroundControl, click the Q logo on the top left, go to `Comm Links` tab, choose the server running UAV NetSim and click the `Connect` button. Go back to the main QGC screen, you should see the connection on the top left and then it will be set to `Not Ready` flight mode.

- Open a terminal, enter the UAV environment and activate ROS 2.

    ```bash
    docker exec -it uav2 bash
    . install/setup.sh

- Run the `ns3_drone_visualizer` package with `-f PREFIX` to prefix the result's name.

    ```bash
    ros2 run ns3_drone_visualizer position_csv.py -f drone

- Wait for the output on terminal. If you see the GPS coordinates show up on the terminal, the script is running perfectly.

- Open another terminal, enter the GCS environment and do the same as the UAV.

    ```bash
    docker exec -it uav1 bash
    . install/setup.sh
    ros2 run ns3_drone_visualizer position_csv.py -f ground_station

- Go back to the QGroundControl screen, click the `Takeoff` button on the left menu then slide the bar on the top to confirm sending the command. You should see the UAV starting to fly in both QGC and Unreal Engine. Wait for the takeoff to finish (when it is set to `Hold` flight mode).  

<p align="center">
  <img src="https://github.com/dukeb1212/uav-netsim/blob/master/image/qgroundcontrol/qgc_takeoff_start.png" alt="QGC Takeoff" width="45%" />
  <img src="https://github.com/dukeb1212/uav-netsim/blob/master/image/qgroundcontrol/qgc_takeoff_finish.png" alt="QGC Hold" width="45%" />
</p>

- Left click a point on QGC screen and choose `Orbit at location` to start the orbit mission at the chosen position. An orange circle will be drawn on the QGC screen and the UAV will follow that path.  

<p align="center">
  <img src="https://github.com/dukeb1212/uav-netsim/blob/master/image/qgroundcontrol/qgc_orbit.png" alt="QGC Orbit" width="45%" />
  <img src="https://github.com/dukeb1212/uav-netsim/blob/master/image/qgroundcontrol/qgc_orbit_start.png" alt="QGC Orbit Path" width="45%" />
</p>

- Wait for the UAV to finish the circle or whenever you want to stop and click the `Return` button on the left menu of QGC screen to return the UAV to start position and finish the mission.  

<p align="center">
  <img src="https://github.com/dukeb1212/uav-netsim/blob/master/image/qgroundcontrol/qgc_return.png" alt="QGC Return"/>
</p>

- Wait for the landing process to finish (when it is set to `Disarmed/Not Ready` flight mode), go back to 2 terminals running ROS 2 python scripts, stop both processes by hitting `Ctrl + C`. Check the results written in CSV file inside the `uav-netsim/result` directory, there will be 2 files named `drone_CURRENT-DATE.csv` and `ground_station_CURRENT_DATE.csv` (or whatever names you set above). 

- To draw the positions figure in Python, go back to the 2 environment terminals and run this command with the file's name you set to each environment.

    ```bash
    ./src/ns3_drone_visualizer/3d_visualizer.py -f ./result/2024-11-14/drone_16-24-45.csv

- There will be 7 images taken at different angles of the figure in the `result` directory. Below is an example result from a previous test; we can see that there are some positions that are outside of the network range and could not be captured by the GCS.  

  - UAV result

  <p align="center">
    <img src="https://github.com/dukeb1212/uav-netsim/blob/master/result/2024-11-06/drone_01-05-21_view_1.png" alt="UAV View 1" width="13%" />
    <img src="https://github.com/dukeb1212/uav-netsim/blob/master/result/2024-11-06/drone_01-05-21_view_2.png" alt="UAV View 2" width="13%" />
    <img src="https://github.com/dukeb1212/uav-netsim/blob/master/result/2024-11-06/drone_01-05-21_view_3.png" alt="UAV View 3" width="13%" />
    <img src="https://github.com/dukeb1212/uav-netsim/blob/master/result/2024-11-06/drone_01-05-21_view_4.png" alt="UAV View 4" width="13%" />
    <img src="https://github.com/dukeb1212/uav-netsim/blob/master/result/2024-11-06/drone_01-05-21_view_5.png" alt="UAV View 5" width="13%" />
    <img src="https://github.com/dukeb1212/uav-netsim/blob/master/result/2024-11-06/drone_01-05-21_view_6.png" alt="UAV View 6" width="13%" />
    <img src="https://github.com/dukeb1212/uav-netsim/blob/master/result/2024-11-06/drone_01-05-21_view_7.png" alt="UAV View 7" width="13%" />
  </p>  

  - GCS result

  <p align="center">
    <img src="https://github.com/dukeb1212/uav-netsim/blob/master/result/2024-11-06/ground_control_01-05-20_view_1.png" alt="GCS View 1" width="13%" />
    <img src="https://github.com/dukeb1212/uav-netsim/blob/master/result/2024-11-06/ground_control_01-05-20_view_2.png" alt="GCS View 2" width="13%" />
    <img src="https://github.com/dukeb1212/uav-netsim/blob/master/result/2024-11-06/ground_control_01-05-20_view_3.png" alt="GCS View 3" width="13%" />
    <img src="https://github.com/dukeb1212/uav-netsim/blob/master/result/2024-11-06/ground_control_01-05-20_view_4.png" alt="GCS View 4" width="13%" />
    <img src="https://github.com/dukeb1212/uav-netsim/blob/master/result/2024-11-06/ground_control_01-05-20_view_5.png" alt="GCS View 5" width="13%" />
    <img src="https://github.com/dukeb1212/uav-netsim/blob/master/result/2024-11-06/ground_control_01-05-20_view_6.png" alt="GCS View 6" width="13%" />
    <img src="https://github.com/dukeb1212/uav-netsim/blob/master/result/2024-11-06/ground_control_01-05-20_view_7.png" alt="GCS View 7" width="13%" />
  </p>

- To close the setup, exit all the terminals, QGC and Unreal Engine. Under the `uav-netsim` directory, run the command `docker compose down`.
</details>

## 4. What to do
Above is the overview and tutorial of the most basic scenario in UAV NetSim. You can take it further by developing or improving the scenario with some of these suggestions:
- **Change the ns-3 simulator parameters:** Go to the file `uav-netsim/src/uav_gs/src/uav_gs.cpp` and change the ns-3 setup there as you needed.  

- **Running more complex missions to evaluate the setup:** QGroundControl or PX4-Autopilot allows users to create and run complex missions. Checkout their official website to learn how to setup those.  

- **Capture more information from the simulation:** UAV's position is only one of the many useful types of information that you can get from the UAV NetSim simulation. Based on the file `uav-netsim/src/ns3_drone_visualizer/scripts/position_csv.py`, you can create more functions and methods to capture other information like network latency, message drop rate, etc. using ROS 2 pub-sub system.  

- **Change the capture image script:** You can modify the capture image Python script in `uav-netsim/src/ns3_drone_visualizer/3d_visualizer.py` for a more dynamic result. For example, adding/changing the image capture angles can provide more information about the mission, or adding methods to keep the visualizer alive for real-time visualizing.

