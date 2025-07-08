# Welcome to the LAPRAS IoT Middleware Documentation

LAPRAS (Lightweight Agent Platform for Real-time Autonomous Systems) is a distributed IoT middleware system that enables intelligent automation through sensor-driven rules and virtual agents.

## Quick Start

🚀 **New to LAPRAS?** Start with the **[Getting Started - Device Setup](Getting-Started---Device-Setup.md)** guide for detailed setup instructions and two comprehensive quick start examples.

## Documentation Overview

### For Developers and Users

📖 **[Getting Started - Device Setup](Getting-Started---Device-Setup.md)**
- Detailed startup parameters and argument explanations
- **Energy Efficient Room Automation** example with customizable thresholds
- **ClubHouse Smart Environment** example with multiple room modes
- MQTT topics reference and troubleshooting quick checks

📱 **[Application Developer Guide](Application-Developer-Guide.md)**
- Complete **MQTT API Reference** with message formats and examples
- Building tools like `test_rule_agent.py` and `test_sensor_config_dashboard.py`
- Real-time dashboard development with `dashboard_app.py`
- Custom MQTT service clients and automation systems
- Integration patterns and best practices

🔧 **[Sensor Extension Guide](Sensor-Extension-Guide.md)**
- Detailed implementation based on actual `sensor_agent.py` and `virtual_agent.py`
- Hardware-specific examples (GPIO, I2C, Serial)
- Advanced patterns: threshold management, state verification
- Complete virtual agent development with multi-sensor support

📋 **[Rule System Guide](Rule-System-Guide.md)**
- Complete catalog of rule presets (hue light, aircon, ClubHouse modes)
- Energy efficient rules from `/energy_efficient` folder
- ClubHouse demo rules from `/demo_rules` folder
- Dynamic rule management with `test_rule_agent.py`

🎛️ **[Dashboard and Testing Guide](Dashboard-and-Testing-Guide.md)**
- Streamlit dashboard usage and real-time monitoring
- Rule Agent Tester (automated and interactive modes)
- Sensor Configuration Dashboard for dynamic sensor management
- Manual Control Dashboard and MQTT monitoring tools

🔍 **[Troubleshooting Guide](Troubleshooting-Guide.md)**
- Quick diagnosis checklist and systematic debugging
- Solutions for common MQTT, sensor, and agent issues
- Advanced debugging techniques and health monitoring
- Emergency procedures and system recovery

### System Architecture

🏗️ **[Middleware Architecture](Middleware-Architecture.md)**
- Core components and communication patterns
- Event-driven architecture and MQTT topic structure
- Agent lifecycle and state management

## Key Features

### 🎯 Rule-Based Automation
- **25+ predefined rule presets** for common scenarios
- **Energy efficient automation** with customizable thresholds
- **ClubHouse multi-room management** with activity-based modes
- **Dynamic rule switching** via `test_rule_agent.py`

### 🔌 Flexible Sensor Integration
- **Plug-and-play sensor agents** with automatic discovery
- **Dynamic sensor configuration** via `test_sensor_config_dashboard.py`
- **Multi-sensor virtual agents** with intelligent data fusion
- **Hardware abstraction** for GPIO, I2C, Serial, and network devices

### 📊 Real-Time Monitoring
- **Streamlit dashboard** with live sensor data visualization
- **MQTT monitoring** with comprehensive message logging
- **State verification** and action execution tracking
- **Health monitoring** with error detection and recovery

### 🔧 Developer-Friendly APIs
- **Complete MQTT API** with structured JSON events
- **EventFactory patterns** for consistent message creation
- **Rate-limited transmission** with configurable intervals
- **Thread-safe state management** with locking mechanisms

## Getting Started Examples

### Energy Efficient Automation
Set up smart lighting and air conditioning that activates only when people are present:

```bash
# Start with customizable thresholds
python start_aircon_agent.py --temp_threshold 22.0
python start_hue_light_agent.py --light_threshold 3000.0

# Load energy efficient rules
python test_rule_agent.py  # Select "aircon_ir_temperature" preset
```

### ClubHouse Multi-Room System
Manage multiple room areas with different automation modes:

```bash
# Start ClubHouse agent
python start_clubhouse_agent.py --preset_mode all-normal

# Test different room modes
python test_rule_agent.py  # Switch between back-read, front-nap, all-clean modes

# Configure sensors dynamically
python test_sensor_config_dashboard.py
```

## System Components

### Core Services
- **Context Rule Manager** - Central rule engine and decision maker
- **Virtual Agents** - Application controllers (hue_light, aircon, clubhouse)
- **Sensor Agents** - Hardware interfaces (infrared, motion, temperature, etc.)
- **Dashboard** - Real-time monitoring and manual control interface

### Available Virtual Agents
- `hue_light` - Philips Hue lighting control with proximity detection
- `aircon` - Air conditioning control with temperature and occupancy sensing
- `clubhouse` - Multi-room environment management with mode switching

### Supported Sensor Types
- `infrared` - Proximity detection with configurable thresholds
- `motion` - Motion detection with activity tracking
- `temperature` - Temperature monitoring with hot/cool classification
- `light` - Ambient light sensing with bright/dark thresholds
- `activity` - Activity monitoring with active/inactive states
- `door` - Door position sensing with open/closed detection

## MQTT API Overview

The system uses standardized MQTT topics for all communication:

### Core Topics
```
sensor_broadcast/{sensor_id}          # Sensor data publication
virtual_to_context/{agent_id}         # Agent state updates
context_to_virtual/{agent_id}         # Action commands
dashboard_rules_request               # Rule management
dashboard_sensor_config_command       # Sensor configuration
```

### Message Structure
All messages follow a consistent JSON event structure with:
- **Event metadata** (ID, type, timestamp)
- **Source/target information** (entity ID, entity type)
- **Typed payloads** (sensor data, action commands, responses)

## Testing and Development Tools

### Command-Line Tools
- `test_rule_agent.py` - Interactive rule management with preset switching
- `test_sensor_config_dashboard.py` - Dynamic sensor configuration interface
- `test_dashboard_manual_control.py` - Manual device control testing

### Monitoring Tools
- `dashboard_app.py` - Streamlit real-time monitoring dashboard
- MQTT monitoring commands for system debugging
- Health check utilities for component status

### Development Support
- **EventFactory patterns** for creating structured messages
- **Base class templates** for sensors and virtual agents
- **Comprehensive logging** with agent ID prefixes
- **Error handling examples** with retry logic

## Contributing

This documentation covers the complete LAPRAS system from basic setup to advanced development. Each guide provides:

- **Step-by-step instructions** with code examples
- **Real-world scenarios** based on actual use cases
- **Best practices** derived from the production codebase
- **Troubleshooting guides** for common issues

For questions or contributions, refer to the individual guide sections for detailed information on each component of the LAPRAS IoT middleware system.