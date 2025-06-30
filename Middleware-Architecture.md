# LAPRAS Middleware Architecture Guide

## Overview

LAPRAS (Lightweight Agent Platform for Real-time Autonomous Systems) is a distributed IoT middleware that enables intelligent automation through sensor-driven rules and actions.

![Architecture Overview](https://github.com/PantheraXpoint/lapras-py/blob/main/figures/architecture.png)

## System Architecture

```
┌─────────────────┐    MQTT    ┌─────────────────┐    MQTT    ┌─────────────────┐
│  Sensor Agents  │ ──────────► │ Virtual Agents  │ ──────────► │ Context Manager │
│  (Hardware)     │   Broadcast │  (Applications) │   State     │  (Rules Engine) │
└─────────────────┘             └─────────────────┘   Updates   └─────────────────┘
                                        │                              │
                                        │                              │
                                        ▼                              ▼
                               ┌─────────────────┐             ┌─────────────────┐
                               │ Action Commands │             │ Rule Evaluation │
                               │ (MQTT Topics)   │             │ (SPARQL/RDF)    │
                               └─────────────────┘             └─────────────────┘
```

## Core Components

### 1. Sensor Agents
**Purpose**: Interface with physical hardware sensors
**Responsibilities**:
- Read sensor data (temperature, motion, proximity, etc.)
- Broadcast readings via MQTT
- Handle hardware initialization and cleanup

**Example**: `InfraredSensorAgent`, `TemperatureSensorAgent`, `MotionSensorAgent`

### 2. Virtual Agents
**Purpose**: Manage multiple sensors and execute application logic
**Responsibilities**:
- Subscribe to sensor broadcasts
- Process and aggregate sensor data
- Execute actions (turn on lights, adjust AC, etc.)
- Maintain application state
- Report state changes to context manager

**Example**: `LightHueAgent`, `AirconAgent`, `DashboardAgent`

### 3. Context Rule Manager
**Purpose**: Central rules engine that makes intelligent decisions
**Responsibilities**:
- Collect state from all virtual agents
- Evaluate rules using SPARQL queries
- Send action commands to virtual agents
- Handle manual overrides and timing logic

## Communication Flow

![Control Flow Overview](https://github.com/PantheraXpoint/lapras-py/blob/main/figures/control_flow.png)

### 1. Sensor Data Flow (Asynchronous)
```
Sensor Agent → MQTT Broadcast → Virtual Agent → State Processing → Context Manager
```

**Topics**:
- `sensor/{sensor_id}/broadcast` - Sensor readings
- `virtual/{agent_id}/to/context/updateContext` - Agent state updates

### 2. Action Command Flow (Synchronous)
```
Context Manager → MQTT Command → Virtual Agent → Action Execution → Response
```

**Topics**:
- `context/to/virtual/{agent_id}/action` - Action commands
- `virtual/{agent_id}/to/context/actionReport` - Action results

## Event System

### Event Types

#### Asynchronous Events (Continuous Stream)
- **readSensor**: Sensor data broadcasts
- **updateContext**: Agent state updates

#### Synchronous Events (Request-Response)
- **applyAction**: Action commands
- **actionReport**: Action execution results

### Event Structure
```python
@dataclass
class Event:
    event: EventMetadata      # ID, timestamp, type
    source: EntityInfo        # Source entity details
    payload: Dict[str, Any]   # Event-specific data
```

## Rule System

### Rule Format (RDF/Turtle)
Rules are defined using RDF (Resource Description Framework) in Turtle format:

```turtle
# Turn ON light when motion detected
lapras:HueLightOnWhenMotionRule a lapras:Rule ;
    lapras:hasAgent "hue_light" ;
    lapras:hasCondition lapras:IsMotionDetectedCondition ;
    lapras:hasCondition lapras:IsLightOffCondition ;
    lapras:hasAction lapras:SetHueLightPowerOn .
```

### Rule Components
- **Conditions**: Sensor state checks (e.g., `motion_status == "motion"`)
- **Actions**: State updates (e.g., `{"power": "on"}`)
- **Agents**: Target virtual agent for the rule

### Rule Evaluation
1. Context manager receives state updates
2. Evaluates all rules using SPARQL queries
3. Determines required actions
4. Sends action commands to virtual agents

## Key Features

### 1. Dynamic Sensor Management
- Virtual agents can dynamically add/remove sensors
- Runtime sensor configuration changes
- Automatic topic subscription management

### 2. Timing Logic
- **Extended Window**: Prevents rapid on/off cycling
- **Manual Override**: Respects manual commands for 120 seconds
- **Rate Limiting**: Configurable transmission intervals

### 3. Fault Tolerance
- MQTT QoS 1 for reliable message delivery
- Graceful handling of sensor failures
- Automatic reconnection to MQTT broker

### 4. Rule Presets
Predefined rule combinations for common scenarios:
- `hue_motion_only`: Lights controlled by motion only
- `aircon_all_sensors`: AC controlled by all sensors
- `both_devices_all`: Both devices with all sensors

## Configuration

### MQTT Topics
All communication uses structured MQTT topics:
- `sensor/{sensor_id}/broadcast` - Sensor broadcasts
- `virtual/{agent_id}/to/context/updateContext` - State updates
- `context/to/virtual/{agent_id}/action` - Action commands
- `virtual/{agent_id}/to/context/actionReport` - Action reports

### Agent Configuration
```python
# Virtual agent with sensor configuration
agent = LightHueAgent(
    agent_id="hue_light",
    sensor_config={
        "infrared": ["infrared_1", "infrared_2"],
        "motion": ["motion_1"],
        "light": ["light_1"]
    },
    transmission_interval=0.1  # State update frequency
)
```

### Message Structure

All MQTT messages use standardized data structures:

- **SensorData**: Sensor readings with metadata
- **VirtualAgentState**: Combined state of virtual agent and all sensors
- **ActionCommand**: Commands from ContextRuleManager to VirtualAgent
- **ActionResult**: Results of action execution

## Getting Started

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

## Benefits

1. **Modularity**: Independent sensor and virtual agents
2. **Scalability**: Easy to add new sensors and applications
3. **Flexibility**: Dynamic rule-based automation
4. **Reliability**: MQTT-based reliable messaging
5. **Extensibility**: Standard event system for new components

This architecture enables intelligent, sensor-driven automation while maintaining simplicity and reliability. 