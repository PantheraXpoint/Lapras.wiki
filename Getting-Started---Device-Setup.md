## Software Requirements

Raspberry Pi OS XXX
Python 3.XX

## Install Commands

```bash
git clone ...
pip3 install -r requirements.txt
```

## Running the System
Give some more context here and explain about this example as well as each component

### 1. Start the ContextRuleManager
```bash
python start_context_rule_manager.py
```

### 2. Start the VirtualAgent (Aircon)
```bash
python start_aircon_agent.py
```

### 3. Start the SensorAgent (Infrared)
```bash
python start_infrared_sensor.py
```

### 4. Test the System (Optional)
```bash
python test_new_architecture.py
```

## Quick Start Example

For a basic, but complete system, you need to run **3 processes**:

1. **ContextRuleManager** - Central rule engine
2. **ApplicationAgent** (VirtualAgent) - e.g. Air conditioner control
3. **SensorAgent** (SensorAgent) - e.g. Infrared Distance sensor

Each process communicates via MQTT on specific topics.

### 1. Start Context Manager
```bash
python start_rule_agent.py
```

### 2. Start Virtual Agents
```bash
python start_hue_light_agent.py --agent_id hue_light
python start_aircon_agent.py --agent_id aircon
```

### 3. Start Sensor Agents
```bash
python start_infrared_sensor.py --sensor_id infrared_1
python start_motion_sensor.py --sensor_id motion_1
```

### 4. Load Rules
Rules are automatically loaded by the context manager, or you can switch presets via dashboard commands.

## Start and Connect to the Dashboard

