# Getting Started - Setup

## Software Requirements

The following software components are required for LAPRAS IoT system deployment:

- **Operating System**: Raspberry Pi OS Bullseye (64-bit) or later
- **Python**: Version 3.8 or higher
- **MQTT Broker**: Mosquitto or compatible MQTT broker
- **Device Libraries**: Install appropriate libraries based on selected hardware
  - **Phidget Library**: For Phidget-compatible sensors (infrared, distance)
  - **Monnit Library**: For Monnit-compatible sensors (motion, temperature, activity, light)
  - **Philips Hue Library**: For Philips Hue lighting systems
  - **IR Control Libraries**: For infrared device communication

*Note: The libraries listed above correspond to devices used in the reference testbed. LAPRAS supports other sensor brands and types through appropriate driver integration.*

## Hardware Requirements

This section describes the sample hardware setup used in our reference testbed. **Please note that this is just one example configuration - hardware and sensors can be set up according to specific deployment needs.** LAPRAS is designed to be flexible and can integrate with various IoT devices through appropriate driver implementation.

Below is the detailed hardware configuration we use for demonstration and testing:

### Computing Platform
- **Raspberry Pi 4 4GB**: Main computation unit for running LAPRAS agents and services

### Network Infrastructure
- **IpTime AX1500SR Router**: WiFi connectivity for all wireless devices and MQTT communication

### Sensors

#### Distance Sensors (Phidget)
- **Legacy Setup**: Sharp Distance sensor (3522_0) with IR Distance Adapter (1101_0B) and InterfaceKit 8/8/8 (1018_2)
- **Current Setup**: DST1002_0 Distance Sensor with VINT Hub (HUB0002_0)

#### Wireless Sensors (Monnit ALTA Enterprise Series)
*Note: All Monnit sensors require the Monnit ALTA Ethernet Gateway for wireless communication with the cloud.*
- **Gateway**: Monnit ALTA Ethernet Gateway
- **Temperature**: Monnit ALTA Enterprise Long Range Wireless Temperature Sensor
- **Light Detection**: Monnit ALTA Enterprise Wireless Light Meter
- **Motion Detection**: Monnit ALTA Enterprise Wireless Motion Detection Sensor
- **Door Monitoring**: Monnit ALTA Enterprise Wireless Open-Closed Sensor
- **Activity Detection**: Monnit ALTA Enterprise Wireless Activity Detection Sensor

### Smart Lighting
- **Philips Hue Lights**: Smart LED bulbs with full color and brightness control
- **Philips Hue Bridge**: Central hub for Zigbee communication with Hue lights

### Temperature Control
- **IR Remote Controller (1055_0B from Phidget)**: For controlling air conditioners and other IR-controlled devices

### Flexible Hardware Integration

While the above represents our tested configuration, LAPRAS supports:
- **Any MQTT-compatible sensors** with appropriate agent implementations
- **Different sensor brands** through custom driver development
- **Various computing platforms** beyond Raspberry Pi (any Linux-based system)
- **Alternative network setups** including Ethernet, LoRaWAN, or other protocols
- **Custom smart devices** with MQTT or HTTP API support

For guidance on integrating your own hardware, refer to the [Sensor Extension Guide](Sensor-Extension-Guide.md).

## Installation Commands

```bash
# Clone the LAPRAS repository
git clone https://github.com/PantheraXpoint/Lapras.git
cd Lapras

# Install Python dependencies
pip3 install -r requirements.txt

# Install MQTT client tools (optional, for system testing)
sudo apt update
sudo apt install mosquitto-clients
```

The above commands perform repository cloning, dependency installation, and optional MQTT client tool setup for system testing and diagnostics.

## Required Processes

To operate a LAPRAS system, you must run at least **three concurrent processes** simultaneously. These processes represent distinct system components that handle specific responsibilities and communicate via MQTT messaging protocol:

1. **Context Rule Manager** - The central decision engine that receives sensor data and executes automation rules based on configured logic
2. **Virtual Agents** - Device controllers that manage specific hardware components (lighting systems, air conditioning units) or provide system services (dashboard interface, multi-zone management)
3. **Sensor Agents** - Data collection processes that gather information from physical sensors and broadcast measurements to the system

The system architecture follows this data flow: Sensor Agents collect environmental data → Context Rule Manager processes sensor data according to defined rules → Virtual Agents execute control commands on target devices.

## Command Arguments

Now that the required processes are understood, the next step is learning how to start them. Each LAPRAS process is started using a Python script with specific command-line arguments that define its behavior. These arguments allow customization of settings such as:
- Which MQTT broker to connect to
- What sensors to monitor  
- Which devices to control
- How often to check for updates

The following sections explain all the available arguments for configuring each process according to deployment requirements:

### MQTT Communication Configuration (Virtual Agents Only)

These parameters configure MQTT broker connectivity and are available only for virtual agent scripts:

| Argument | Function | Default Value | Available In |
|----------|----------|---------------|--------------|
| `--mqtt-broker` | MQTT broker IP address | "143.248.57.73" | Virtual agents and context rule manager |
| `--mqtt-port` | MQTT broker port number | 1883 | Virtual agents and context rule manager |

**Note**: Sensor agents use hardcoded MQTT settings and do not accept these arguments.

### Virtual Agent Configuration (Device Controllers)

These parameters configure device control behavior and sensor integration:

| Argument | Function | Default | Available In | Description |
|----------|----------|---------|--------------|-------------|
| `--agent-id` | Agent identifier | "hue_light", "aircon", "dashboard" | All virtual agents | Unique identifier for agent instances |
| `--transmission-interval` | Status update frequency (seconds) | 0.5-2.0 | All virtual agents | Interval for broadcasting agent state |
| `--preset` | Sensor configuration preset | none | All virtual agents | Pre-defined sensor group configurations |
| `--sensors` | Custom sensor specification | none | All virtual agents | Manual sensor assignment using type:id format |

**Available sensor presets** (vary by agent):
- `infrared-only`: Proximity detection sensors only
- `motion-only`: Motion detection sensors only  
- `activity-only`: Activity/occupancy sensors only
- `all-sensors`: All available sensor types
- `all`: Full sensor configuration (dashboard agent)
- `back`, `front`, `all`: Zone-specific presets (clubhouse agent)

### Sensor Agent Configuration

These parameters configure individual sensor behavior:

| Argument | Function | Default | Available In | Description |
|----------|----------|---------|--------------|-------------|
| `--virtual_agent_id` | Associated virtual agent | "any" | All sensor agents | Optional association identifier (sensors broadcast globally) |
| `--hot_threshold` | High temperature threshold (°C) | 28.0 | Temperature sensor only | Temperature above which status reports "hot" |
| `--cold_threshold` | Low temperature threshold (°C) | 22.0 | Temperature sensor only | Temperature below which status reports "cold" |
| `--channel` | Starting channel number | 1 | Infrared sensor only | Hint for infrared channel discovery |
| `--sensor_id` | Sensor identifier | "infrared" | Infrared sensor only | Sensor ID for multi-channel infrared sensor |

### Context Rule Manager Configuration

These parameters configure the central decision engine:

| Argument | Function | Default | Description |
|----------|----------|---------|-------------|
| `--rules` | Rule file specification | none | Loads specific automation rule files (supports wildcards) |
| `--rules-dir` | Rule directory path | none | Loads all .ttl files from specified directory |
| `--mqtt-broker` | MQTT broker IP address | "143.248.57.73" | Specifies the target MQTT broker |
| `--mqtt-port` | MQTT broker port number | 1883 | Defines the MQTT connection port |

## Deployment Examples

### Example 1: Energy-Efficient Room Automation

This configuration implements energy-optimized automation where devices activate only upon occupancy detection and environmental threshold conditions.

#### Step 1: Initialize Context Rule Manager with Specific Rules
```bash
python start_context_rule_manager.py --rules rules/energy_efficient/aircon_ir_temperature.ttl rules/energy_efficient/hue_ir_light.ttl
```
Initializes the central decision engine with two specific rule sets:
- **aircon_ir_temperature.ttl**: Controls air conditioning services using infrared distance sensors for proximity detection and temperature sensors for energy-efficient threshold management
- **hue_ir_light.ttl**: Controls Hue lighting systems using infrared distance sensors for occupancy detection and light sensors for ambient brightness assessment

#### Step 2: Deploy Virtual Agents (Device Controllers)
These processes can be distributed across multiple machines to reduce computational load on individual systems.

```bash
# Air conditioning controller with all sensor types
python start_aircon_agent.py --preset all-sensors

# Lighting controller with all sensor types  
python start_hue_light_agent.py --preset all-sensors
```
The `--preset all-sensors` configuration enables the virtual agents to receive data from all available sensor types (motion, activity, infrared distance, temperature, light) rather than limiting input to specific sensor categories.

#### Step 3: Deploy Optional Dashboard Interface
```bash
python3 start_dashboard_agent.py --preset all
```
**Note**: The dashboard agent is optional for energy-efficient automation but provides real-time system monitoring and manual device control capabilities.

#### Step 4: Initialize Sensor Network
All sensor agents can be deployed on separate devices for distributed sensing architecture. The following commands use default configurations that require no additional arguments:

```bash
# Activity detection (default: virtual_agent_id="any")
python start_activity_sensor.py

# Infrared proximity sensing (default: channel=1, sensor_id="infrared", virtual_agent_id="any")
python start_infrared_sensor.py

# Temperature monitoring (default: hot_threshold=28.0°C, cold_threshold=22.0°C, virtual_agent_id="any")
python start_temperature_sensor.py

# Additional sensors as needed
python start_motion_sensor.py
python start_light_sensor.py
python start_door_sensor.py
```

**Default Configuration Explanation**: Sensor agents use pre-configured default values that eliminate the need for explicit arguments in most deployments:
- **virtual_agent_id="any"**: Sensors broadcast data to all virtual agents by design
- **Automatic sensor discovery**: Sensor agents automatically detect and configure available hardware
- **Standard thresholds**: Temperature sensors use research-validated threshold values for energy efficiency

**System Behavior**: Air conditioning activates when occupancy is detected (via infrared proximity sensor) AND temperature exceeds the configured threshold. Lighting activates when occupancy is detected AND ambient light levels are insufficient, ensuring energy-efficient operation through intelligent sensor coordination.

### Example 2: Multi-Sensor Comprehensive Automation

This configuration deploys all available sensor types for maximum detection coverage and automation reliability.

#### Step 1: Initialize Rule Manager with Complete Rule Set
```bash
python start_context_rule_manager.py --mqtt-broker 192.168.1.100 --rules-dir rules/
```
Initializes the Context Rule Manager with all available automation rules loaded from the rules directory.

#### Step 2: Deploy Virtual Agents with Full Sensor Integration
```bash
# Climate control with comprehensive sensor input
python start_aircon_agent.py --agent-id main_ac --mqtt-broker 192.168.1.100 --preset all-sensors

# Lighting control with comprehensive sensor input
python start_hue_light_agent.py --agent-id main_lights --mqtt-broker 192.168.1.100 --preset all-sensors
```
Configures virtual agents to process input from all sensor categories: proximity, motion, activity, and environmental sensors.

#### Step 3: Deploy Comprehensive Sensor Array
```bash
# Motion detection across zones
python start_motion_sensor.py

# Activity monitoring for occupancy analysis
python start_activity_sensor.py

# Environmental condition monitoring
python start_temperature_sensor.py
python start_light_sensor.py

# Proximity detection for presence confirmation
python start_infrared_sensor.py

# Access point monitoring
python start_door_sensor.py
```
Establishes a multi-layered sensor network providing redundant occupancy detection through motion, activity, proximity, and access monitoring, plus environmental condition tracking.

**System Behavior**: Enhanced reliability through multiple occupancy detection methods combined with environmental monitoring for comprehensive automation decision-making.

### Example 3: Multi-Zone Event Space Management

This configuration demonstrates zone-based automation for spaces requiring different operational modes across distinct areas.

#### Step 1: Initialize Context Rule Manager
```bash
python start_context_rule_manager.py --mqtt-broker 192.168.1.100
```

#### Step 2: Deploy Zone-Specific Control Agents
```bash
# Back zone configuration for focused activities
python start_clubhouse_agent.py --agent-id back_area --mqtt-broker 192.168.1.100 --preset back

# Front zone configuration for presentation activities
python start_clubhouse_agent.py --agent-id front_area --mqtt-broker 192.168.1.100 --preset front

# Full space configuration for event management
python start_clubhouse_agent.py --agent-id whole_space --mqtt-broker 192.168.1.100 --preset all
```
Deploys multiple ClubHouse agents configured for different zone management, each with optimized device control parameters for specific use cases.

#### Step 3: Deploy Multi-Zone Sensor Network
```bash
# Cross-zone sensor deployment
python start_motion_sensor.py
python start_activity_sensor.py  
python start_infrared_sensor.py
python start_temperature_sensor.py
```

**System Behavior**: Enables mode switching between operational configurations (study, presentation, event) with zone-specific lighting and climate optimization.

## Available Sensors and Virtual Agents

### Available Sensor Types

| Sensor Type | Startup Script | What It Detects | Common Use |
|-------------|----------------|-----------------|------------|
| Motion | `start_motion_sensor.py` | People moving around | General occupancy detection |
| Activity | `start_activity_sensor.py` | Ongoing human activity | Detecting if people are actively using a space |
| Infrared | `start_infrared_sensor.py` | Close proximity (heat signatures) | Detecting people near specific devices |
| Temperature | `start_temperature_sensor.py` | Room temperature | Climate control decisions |
| Light | `start_light_sensor.py` | Ambient light levels | Automatic lighting decisions |
| Door | `start_door_sensor.py` | Door opening/closing | Entry/exit detection |
| Distance | `start_distance_sensor.py` | Object distance | Advanced proximity detection |

### Available Device Controllers

| Controller Type | Startup Script | What It Controls | Purpose |
|-----------------|----------------|------------------|----------|
| Hue Lights | `start_hue_light_agent.py` | Philips Hue smart bulbs | Automatic lighting |
| Air Conditioning | `start_aircon_agent.py` | IR-controlled AC units | Climate control |
| ClubHouse | `start_clubhouse_agent.py` | Multiple devices in zones | Multi-room or multi-mode control |
| Dashboard | `start_dashboard_agent.py` | Web monitoring interface | Manual control and monitoring |

## System Verification and Testing

### MQTT Connectivity Verification
```bash
# Test MQTT broker connectivity (replace with actual broker IP)
mosquitto_pub -h 143.248.57.73 -t "test" -m "hello"
```
Verifies MQTT broker connectivity by publishing a test message to the specified broker.

### System Message Monitoring
```bash
# Monitor all system MQTT traffic (replace with actual broker IP)
mosquitto_sub -h 143.248.57.73 -t "#" -v
```
Subscribes to all MQTT topics for comprehensive system message monitoring and troubleshooting analysis.

### Individual Sensor Monitoring
```bash  
# Monitor specific sensor output (replace with actual broker IP)
mosquitto_sub -h 143.248.57.73 -t "sensor_broadcast/temperature_3"
```
Monitors messages from individual sensors for focused diagnostic analysis and sensor validation.

## Post-Deployment Configuration

1. **System Validation**: Execute monitoring commands to verify inter-component communication
2. **Rule Customization**: Modify automation rules according to specific deployment requirements
3. **System Expansion**: Integrate additional sensors or smart devices as needed
4. **Dashboard Interface**: Deploy the web-based monitoring interface for system oversight and manual control

For comprehensive troubleshooting procedures, reference the **[Troubleshooting Guide](Troubleshooting-Guide.md)**.

**Configuration Note**: Replace `143.248.57.73` in all command examples with the actual MQTT broker IP address for the deployment environment. For virtual agents, use the `--mqtt-broker` argument to specify the broker address.

