# CDSN Testbed Documentation

## Overview

The CDSN (Collaborative and Distributed Systems & Networking) Lab testbed is located in **Room 825, N1 Building, KAIST** and serves as a demonstration environment for the LAPRAS IoT middleware system. This smart room testbed showcases energy-efficient automation, multi-sensor integration, and intelligent device control capabilities.

![Dashboard Overview](https://github.com/PantheraXpoint/Lapras/blob/main/figures/dashboard.png)

## Computing Platform

### Main Controller
- **Device**: Raspberry Pi 4 4GB
- **Purpose**: Main computation unit for running LAPRAS agents and services
- **Purchase Link**: [Raspberry Pi 4 Model B 4GB](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/)
- **Location**: Centrally positioned in the room for optimal WiFi coverage

### Network Infrastructure
- **Router**: IpTime AX1500SR Router
- **Purpose**: WiFi connectivity for all wireless devices and MQTT communication
- **Purchase Link**: [IpTime AX1500SR](https://www.iptime.co.kr/iptime/product/product_view.php?idx=647)
- **Location**: Wall-mounted for maximum coverage

## Sensor Inventory and Placement

### Distance Sensors (Phidget)

#### Current Setup
- **Device**: DST1002_0 Distance Sensor with VINT Hub (HUB0002_0)
- **Quantity**: 2 units
- **Purchase Links**: 
  - [DST1002_0 Distance Sensor](https://www.phidgets.com/product.php?id=DST1002_0)
  - [HUB0002_0 VINT Hub](https://www.phidgets.com/product.php?id=HUB0002_0)
- **Placement**: 
  - **Distance Sensor 1**: Near the entrance door, mounted on wall at 1.5m height
  - **Distance Sensor 2**: Near the workspace area, ceiling-mounted for overhead detection
- **Coverage**: Detects proximity and presence in key areas of the room

#### Legacy Setup (Alternative)
- **Device**: Sharp Distance sensor (3522_0) with IR Distance Adapter (1101_0B) and InterfaceKit 8/8/8 (1018_2)
- **Purchase Links**:
  - [3522_0 Sharp Distance Sensor](https://www.phidgets.com/product.php?id=3522_0)
  - [1101_0B IR Distance Adapter](https://www.phidgets.com/product.php?id=1101_0B)
  - [1018_2 InterfaceKit 8/8/8](https://www.phidgets.com/product.php?id=1018_2)

### Wireless Sensors (Monnit ALTA Enterprise Series)

#### Network Gateway
- **Device**: Monnit ALTA Ethernet Gateway
- **Quantity**: 1 unit
- **Purchase Link**: [Monnit ALTA Ethernet Gateway](https://www.monnit.com/products/sensors/gateways/alta-ethernet-gateway/)
- **Location**: Centrally positioned for optimal wireless sensor coverage
- **Note**: Required for all Monnit sensors to communicate with the cloud

#### Temperature Sensors
- **Device**: Monnit ALTA Enterprise Long Range Wireless Temperature Sensor
- **Quantity**: 3 units
- **Purchase Link**: [ALTA Enterprise Temperature Sensor](https://www.monnit.com/products/sensors/temperature/alta-enterprise-long-range-wireless-temperature-sensor/)
- **Placement**:
  - **Temperature Sensor 1**: Wall-mounted near the entrance (1.2m height)
  - **Temperature Sensor 2**: Middle of the room, ceiling-mounted
  - **Temperature Sensor 3**: Near the air conditioning unit for climate control feedback
- **Coverage**: Monitors ambient temperature for energy-efficient climate control

#### Light Detection Sensors
- **Device**: Monnit ALTA Enterprise Wireless Light Meter
- **Quantity**: 2 units
- **Purchase Link**: [ALTA Enterprise Light Meter](https://www.monnit.com/products/sensors/light/alta-enterprise-wireless-light-meter/)
- **Placement**:
  - **Light Sensor 1**: Near the window, wall-mounted at 1.5m height
  - **Light Sensor 2**: Center of the room, ceiling-mounted
- **Coverage**: Measures ambient light levels for automatic lighting control

#### Motion Detection Sensors
- **Device**: Monnit ALTA Enterprise Wireless Motion Detection Sensor
- **Quantity**: 2 units
- **Purchase Link**: [ALTA Enterprise Motion Sensor](https://www.monnit.com/products/sensors/motion/alta-enterprise-wireless-motion-detection-sensor/)
- **Placement**:
  - **Motion Sensor 1**: Corner of the room, ceiling-mounted for wide coverage
  - **Motion Sensor 2**: Near the workspace area, wall-mounted at 2.5m height
- **Coverage**: Detects general movement and occupancy

#### Door Monitoring Sensors
- **Device**: Monnit ALTA Enterprise Wireless Open-Closed Sensor
- **Quantity**: 1 unit
- **Purchase Link**: [ALTA Enterprise Open-Closed Sensor](https://www.monnit.com/products/sensors/door-window/alta-enterprise-wireless-open-closed-sensor/)
- **Placement**: Installed on the main entrance door
- **Coverage**: Monitors room entry and exit events

#### Activity Detection Sensors
- **Device**: Monnit ALTA Enterprise Wireless Activity Detection Sensor
- **Quantity**: 2 units
- **Purchase Link**: [ALTA Enterprise Activity Sensor](https://www.monnit.com/products/sensors/activity/alta-enterprise-wireless-activity-detection-sensor/)
- **Placement**:
  - **Activity Sensor 1**: Under the main desk, detecting fine-grained activity
  - **Activity Sensor 2**: Near the seating area, wall-mounted at 1.0m height
- **Coverage**: Detects ongoing human activity and space utilization

## Smart Devices

### Smart Lighting System
- **Bulbs**: Philips Hue Smart LED Bulbs (Color & White)
- **Quantity**: 4 bulbs
- **Hub**: Philips Hue Bridge (2nd Generation)
- **Purchase Links**:
  - [Philips Hue Color & White Bulbs](https://www.philips-hue.com/en-us/products/smart-light-bulbs)
  - [Philips Hue Bridge](https://www.philips-hue.com/en-us/products/smart-light-bulbs/philips-hue-bridge)
- **Placement**:
  - **Hue Bulb 1**: Main ceiling fixture (center of room)
  - **Hue Bulb 2**: Desk lamp for focused lighting
  - **Hue Bulb 3**: Corner ambient lighting
  - **Hue Bulb 4**: Near entrance for welcome lighting
- **Features**: Full color control, brightness adjustment, automated scheduling

### Temperature Control System
- **Device**: IR Remote Controller (1055_0B from Phidget)
- **Quantity**: 1 unit
- **Purchase Link**: [1055_0B IR Remote Controller](https://www.phidgets.com/product.php?id=1055_0B)
- **Target Device**: Air conditioning unit (LG or Samsung model)
- **Placement**: Positioned with clear line-of-sight to the AC unit
- **Features**: Remote control of temperature, fan speed, and power state

## Running Services

### Smart Lighting Service
- **Agent**: `start_hue_light_agent.py`
- **Functionality**: 
  - Automatic lighting based on ambient light levels
  - Occupancy-based lighting control
  - Color temperature adjustment throughout the day
  - Manual control via dashboard interface
- **Sensor Integration**: Light sensors, motion sensors, activity sensors

### Smart Air Conditioning Service
- **Agent**: `start_aircon_agent.py`
- **Functionality**:
  - Temperature-based climate control
  - Occupancy-aware energy saving
  - Automatic scheduling based on room usage patterns
  - IR remote control of AC unit
- **Sensor Integration**: Temperature sensors, motion sensors, infrared sensors

### Energy Efficient Appliances Control
- **Agent**: `start_dashboard_agent.py`
- **Functionality**:
  - Real-time monitoring of all sensors and devices
  - Manual override controls
  - Energy consumption tracking
  - System status visualization
- **Interface**: Web-based dashboard accessible via browser

### Context Rule Manager
- **Service**: `start_context_rule_manager.py`
- **Functionality**:
  - Central decision engine for automation rules
  - Sensor data processing and rule execution
  - Dynamic rule loading and modification
  - MQTT message routing between components

## Room Layout and Sensor Coverage

### Room Dimensions
- **Room**: 825, N1 Building, KAIST
- **Area**: Approximately 25 square meters
- **Ceiling Height**: 3.0 meters
- **Windows**: East-facing window providing natural light

### Sensor Coverage Map
- **Zone 1 (Entrance)**: Door sensor, distance sensor, motion sensor
- **Zone 2 (Workspace)**: Activity sensors, temperature sensor, light sensor
- **Zone 3 (Meeting Area)**: Motion sensor, temperature sensor, Hue lighting
- **Zone 4 (Storage/Equipment)**: Temperature sensor, distance sensor

## Network Configuration

### MQTT Broker
- **Default IP**: 143.248.57.73 (configurable)
- **Port**: 1883
- **Protocol**: MQTT v3.1.1
- **Topics**: Organized by sensor type and device ID

### WiFi Network
- **SSID**: CDSN-IoT-Testbed
- **Security**: WPA2-PSK
- **Frequency**: 2.4GHz and 5GHz dual-band
- **Coverage**: Complete room coverage with strong signal strength

## Additional Notes

### Sensor Calibration
- **Temperature sensors**: Calibrated monthly against reference thermometer
- **Light sensors**: Calibrated for office lighting conditions (300-500 lux)
- **Motion sensors**: Adjusted for optimal sensitivity to avoid false positives

### Maintenance Schedule
- **Weekly**: Check sensor battery levels and wireless connectivity
- **Monthly**: Clean sensor surfaces and verify placement
- **Quarterly**: Update firmware and recalibrate sensors

### Power Management
- **Wireless sensors**: Battery-powered with 2-3 year expected life
- **Wired sensors**: Powered via USB or Phidget VINT Hub
- **Smart devices**: Connected to standard AC power with backup monitoring

### System Monitoring
- **Dashboard URL**: Access via Raspberry Pi IP address on port 8080
- **Log Files**: Stored in `/var/log/lapras/` directory
- **Performance**: System utilization typically < 30% CPU, < 512MB RAM

### Troubleshooting
- **Sensor connectivity**: Check WiFi signal strength and gateway status
- **Device control**: Verify IR line-of-sight and Hue Bridge connectivity
- **Rule execution**: Monitor MQTT traffic and context rule manager logs

## Research Applications

This testbed supports research in:
- **Energy-efficient IoT systems**
- **Distributed sensor networks**
- **Smart building automation**
- **Human-computer interaction in IoT**
- **Privacy-preserving sensing**
- **Adaptive control systems**

## Future Expansion Plans

- **Additional sensors**: CO2, humidity, noise level monitoring
- **More smart devices**: Smart plugs, window blinds, door locks
- **Edge computing**: Deploy edge AI for local processing
- **Energy monitoring**: Smart meters for detailed energy analysis
- **Multi-room expansion**: Connect to adjacent rooms for larger testbed