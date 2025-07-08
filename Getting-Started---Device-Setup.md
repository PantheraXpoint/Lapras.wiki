# Getting Started - Device Setup

## Software Requirements

- **Raspberry Pi OS**: Bullseye (64-bit) or later
- **Python**: 3.8 or higher
- **MQTT Broker**: Mosquitto (running on 143.248.57.73:1883)
- **Hardware**: Infrared sensors, motion sensors, temperature sensors, Hue lights, IR controllers

## Install Commands

```bash
# Clone the repository
git clone https://github.com/PantheraXpoint/Lapras.git
cd Lapras

# Install Python dependencies
pip3 install -r requirements.txt

# Install system dependencies (if needed)
sudo apt update
sudo apt install mosquitto-clients  # For MQTT testing
```

## System Architecture Overview

For a complete Lapras IoT system, you need to run **multiple processes** that communicate via MQTT:

1. **Context Rule Manager** - Central rule engine and decision maker
2. **Virtual Agents** - Application controllers (e.g., light control, aircon control)
3. **Sensor Agents** - Hardware sensor interfaces
4. **Dashboard** (optional) - Real-time monitoring and manual control interface

Each component runs as a separate process and communicates via MQTT on specific topics.

## Startup Script Arguments

Most startup scripts support the following common arguments:

### Common Arguments for All Agents

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| `--mqtt_broker` | str | "143.248.57.73" | MQTT broker IP address |
| `--mqtt_port` | int | 1883 | MQTT broker port |
| `--help` | - | - | Show help message with all available arguments |

### Virtual Agent Arguments (Aircon, Hue Light, ClubHouse)

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| `--agent_id` | str | varies | Unique agent identifier |
| `--transmission_interval` | float | 0.5 | State update interval (seconds) |
| `--temp_threshold` | float | 20.0 | Temperature threshold for aircon (°C) |
| `--light_threshold` | float | 4000.0 | Light threshold for hue agent (lux) |

**Examples:**
```bash
# Aircon agent with custom threshold
python start_aircon_agent.py --agent_id aircon --temp_threshold 25.0 --transmission_interval 1.0

# Hue light agent with custom light threshold
python start_hue_light_agent.py --agent_id hue_light --light_threshold 5000.0

# ClubHouse agent with specific preset
python start_clubhouse_agent.py --agent_id clubhouse --preset_mode back-read
```

### Sensor Agent Arguments

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| `--sensor_id` | str | varies | Unique sensor identifier |
| `--virtual_agent_id` | str | "any" | Associated virtual agent |
| `--reading_interval` | float | 1.0 | Sensor reading interval (seconds) |
| `--pin` | int | varies | GPIO pin number (for GPIO sensors) |
| `--threshold` | float | varies | Detection threshold |

**Examples:**
```bash
# Infrared sensor with custom settings
python start_infrared_sensor.py --sensor_id infrared_1 --reading_interval 0.5 --threshold 30.0

# Motion sensor on specific GPIO pin
python start_motion_sensor.py --sensor_id motion_01 --pin 18 --reading_interval 0.2
```

### Context Rule Manager Arguments

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| `--preset` | str | "hue_motion_only" | Initial rule preset to load |
| `--config_file` | str | None | Configuration file path |

**Example:**
```bash
# Start with energy efficient preset
python start_context_rule_manager.py --preset aircon_ir_temperature
```

## Quick Start Examples

### Example 1: Energy Efficient Room Automation

This example sets up energy-efficient lighting and air conditioning with customizable thresholds.

#### Step 1: Start the Context Rule Manager
```bash
python start_context_rule_manager.py --preset hue_ir_only
```

#### Step 2: Start Virtual Agents with Custom Thresholds
```bash
# Aircon with 22°C threshold (energy efficient)
python start_aircon_agent.py --agent_id aircon --temp_threshold 22.0

# Hue lights with 3000 lux threshold (activate in darker conditions)
python start_hue_light_agent.py --agent_id hue_light --light_threshold 3000.0
```

#### Step 3: Start Sensor Agents
```bash
# Temperature sensor for aircon control
python start_temperature_sensor.py --sensor_id temperature_3 --reading_interval 5.0

# Light sensor for brightness detection
python start_light_sensor.py --sensor_id light_1 --reading_interval 2.0

# Infrared sensors for proximity detection
python start_infrared_sensor.py --sensor_id infrared_1 --threshold 30.0
python start_infrared_sensor.py --sensor_id infrared_2 --threshold 30.0
```

#### Step 4: Load Energy Efficient Rules
```bash
# Use rule agent to switch to energy efficient preset
python test_rule_agent.py
# Choose option 3, then select "aircon_ir_temperature" preset
```

#### Step 5: Customize Thresholds (Optional)
```bash
# Use sensor config dashboard to adjust thresholds
python test_sensor_config_dashboard.py
# Add temperature and light sensors to agents
```

**What this does:**
- Aircon turns on when temperature > 22°C AND proximity detected
- Lights turn on when ambient light < 3000 lux AND proximity detected
- Energy efficient because devices only activate when people are present

### Example 2: ClubHouse Smart Environment

This example demonstrates the ClubHouse agent scenario with multiple room modes and rule switching.

#### Step 1: Start the Context Rule Manager
```bash
python start_context_rule_manager.py --preset all_normal
```

#### Step 2: Start ClubHouse Agent
```bash
# ClubHouse agent managing multiple devices
python start_clubhouse_agent.py --agent_id clubhouse --preset_mode all-normal
```

#### Step 3: Start Comprehensive Sensor Network
```bash
# Motion sensors for different areas
python start_motion_sensor.py --sensor_id motion_01 --pin 18
python start_motion_sensor.py --sensor_id motion_02 --pin 19
python start_motion_sensor.py --sensor_id motion_03 --pin 20

# Activity sensors for occupancy detection
python start_activity_sensor.py --sensor_id activity_s1b
python start_activity_sensor.py --sensor_id activity_s2a
python start_activity_sensor.py --sensor_id activity_s3a

# Infrared proximity sensors
python start_infrared_sensor.py --sensor_id infrared_1 --threshold 25.0
python start_infrared_sensor.py --sensor_id infrared_2 --threshold 25.0

# Temperature and light sensors
python start_temperature_sensor.py --sensor_id temperature_3
python start_light_sensor.py --sensor_id light_1

# Door sensor for entry detection
python start_door_sensor.py --sensor_id door_01
```

#### Step 4: Test Different Room Modes
```bash
# Start rule agent for mode switching
python test_rule_agent.py
```

**Available ClubHouse modes (demo_rules):**
- `all-normal`: Normal operation mode
- `all-clean`: Cleaning mode (all lights on, aircon off)
- `back-read`: Back area reading mode (focused lighting)
- `front-read`: Front area reading mode
- `back-nap`: Back area nap mode (dim lights, cool temperature)
- `front-nap`: Front area nap mode

**Example mode switching sequence:**
1. Start with `all-normal` mode
2. Switch to `back-read` for study sessions
3. Switch to `back-nap` for rest time
4. Switch to `all-clean` for maintenance

#### Step 5: Dynamic Sensor Configuration
```bash
# Start sensor configuration dashboard
python test_sensor_config_dashboard.py
```

**Configuration tasks:**
1. Add/remove sensors from ClubHouse agent
2. Configure sensor types (motion, activity, infrared)
3. Test different sensor combinations

#### Step 6: Monitor with Dashboard
```bash
# Start real-time monitoring dashboard
streamlit run dashboard_app.py
```

**Dashboard features:**
- Real-time sensor data visualization
- Manual device control (lights, aircon)
- Sensor threshold adjustment
- Rule switching interface

**What this does:**
- ClubHouse agent manages multiple room areas with different automation rules
- Each mode optimizes lighting and climate for specific activities
- Dynamic sensor configuration allows real-time system adaptation
- Dashboard provides complete system monitoring and control

## MQTT Topics Reference

The Lapras system uses standardized MQTT topics for communication:

### Sensor Data Topics
```
sensor_broadcast/{sensor_id}        # Sensor readings
```

### Virtual Agent Topics
```
context_to_virtual/{agent_id}       # Action commands to agents
virtual_to_context/{agent_id}       # Agent state updates
virtual_to_context_report/{agent_id} # Action execution results
```

### Rule Management Topics
```
dashboard_rules_request             # Rule management commands
dashboard_rules_response            # Rule management responses
```

### Sensor Configuration Topics
```
dashboard_sensor_config_command     # Sensor config commands
dashboard_sensor_config_result      # Sensor config responses
```

### Testing and Monitoring
You can monitor MQTT traffic using:
```bash
# Monitor all topics
mosquitto_sub -h 143.248.57.73 -t "#" -v

# Monitor specific sensor
mosquitto_sub -h 143.248.57.73 -t "sensor_broadcast/infrared_1"

# Monitor virtual agent state
mosquitto_sub -h 143.248.57.73 -t "virtual_to_context/aircon"
```

## Troubleshooting Quick Checks

### Verify MQTT Connection
```bash
# Test MQTT broker connectivity
mosquitto_pub -h 143.248.57.73 -t "test" -m "hello"
```

### Check Process Status
```bash
# List running python processes
ps aux | grep python

# Check specific agent logs
tail -f logs/aircon_agent.log  # If logging to file
```

### Verify System Integration
```bash
# Test complete system integration
python test_new_architecture.py
```

## Next Steps

After completing the quick start:

1. **Customize Rules**: Create custom automation rules using the Rule System Guide
2. **Add Sensors**: Extend the system with new sensor types using the Sensor Extension Guide
3. **Build Applications**: Create custom applications using the Application Developer Guide
4. **Monitor System**: Use the Dashboard and Testing Guide for ongoing system management

For detailed troubleshooting, see the **[Troubleshooting Guide](Troubleshooting-Guide.md)**.

