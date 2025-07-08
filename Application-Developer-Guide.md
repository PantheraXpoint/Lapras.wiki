# Application Developer Guide

## Overview

This guide explains how to create new agents in the LAPRAS (Lightweight Agent Platform for Real-time Autonomous Systems) framework. The system supports two main types of agents:

1. **Sensor Agents** - Individual hardware sensors that read data and broadcast to virtual agents
2. **Virtual Agents** - Application-level agents that manage multiple sensors and execute actions

![Application Developer Overview Figure](https://github.com/PantheraXpoint/lapras-py/blob/main/figures/app_dev.png)

## Application Definition

### Agent Types

#### 1. Sensor Agents
Sensor agents interface with physical hardware sensors and broadcast readings to virtual agents.

**Base Class**: `SensorAgent` (from `lapras_middleware.sensor_agent`)

**Key Responsibilities**:
- Initialize hardware sensors
- Read sensor data at regular intervals
- Broadcast readings via MQTT
- Handle sensor cleanup

**Required Methods**:
```python
def initialize_sensor(self):
    """Initialize sensor hardware."""
    pass

def cleanup_sensor(self):
    """Clean up sensor hardware."""
    pass

def read_sensor(self) -> tuple[Any, Optional[str], Optional[Dict[str, Any]]]:
    """
    Read sensor value.
    Returns: (value, unit, metadata)
    """
    pass
```

#### 2. Virtual Agents
Virtual agents manage multiple sensors and execute application logic.

**Base Class**: `VirtualAgent` (from `lapras_middleware.virtual_agent`)

**Key Responsibilities**:
- Manage multiple sensor agents
- Process sensor data
- Execute actions
- Maintain application state
- Communicate with context manager

**Required Methods**:
```python
def execute_action(self, action_payload: ActionPayload) -> Dict[str, Any]:
    """
    Execute an action command.
    Returns: {"success": bool, "message": str, "new_state": dict}
    """
    pass
```

### Agent Architecture

```
┌─────────────────┐    MQTT    ┌─────────────────┐
│  Sensor Agent   │ ──────────► │ Virtual Agent   │
│  (Hardware)     │             │  (Application)  │
└─────────────────┘             └─────────────────┘
                                        │
                                        ▼
                               ┌─────────────────┐
                               │ Context Manager │
                               │  (Rules Engine) │
                               └─────────────────┘
```

## Register an Application

### Step 1: Create Agent Class

#### For Sensor Agents:

```python
#!/usr/bin/env python3
import logging
import sys
import os
sys.path.append(os.path.dirname(os.path.dirname(os.path.abspath(__file__))))

from lapras_middleware.sensor_agent import SensorAgent

class MySensorAgent(SensorAgent):
    def __init__(self, sensor_id: str = "my_sensor", 
                 virtual_agent_id: str = "any",
                 mqtt_broker: str = "143.248.57.73", 
                 mqtt_port: int = 1883):
        
        # Initialize parent class
        super().__init__(sensor_id, "my_sensor_type", virtual_agent_id, mqtt_broker, mqtt_port)
        
        # Set reading interval
        self.set_reading_interval(1.0)
        
        # Initialize hardware
        self.start_sensor()
        
        logger.info(f"[{self.agent_id}] MySensorAgent initialized")
    
    def initialize_sensor(self):
        """Initialize your hardware sensor here."""
        # Your hardware initialization code
        pass
    
    def cleanup_sensor(self):
        """Clean up your hardware sensor here."""
        # Your cleanup code
        pass
    
    def read_sensor(self) -> tuple[Any, Optional[str], Optional[Dict[str, Any]]]:
        """Read sensor value and return (value, unit, metadata)."""
        try:
            # Your sensor reading code
            value = 42.0
            unit = "units"
            metadata = {"status": "normal"}
            return value, unit, metadata
        except Exception as e:
            logger.error(f"[{self.agent_id}] Error reading sensor: {e}")
            return None, None, None
```

#### For Virtual Agents:

```python
#!/usr/bin/env python3
import logging
import sys
import os
sys.path.append(os.path.dirname(os.path.dirname(os.path.abspath(__file__))))

from lapras_middleware.virtual_agent import VirtualAgent
from lapras_middleware.event import ActionPayload

class MyVirtualAgent(VirtualAgent):
    def __init__(self, agent_id: str = "my_app", 
                 mqtt_broker: str = "143.248.57.73", 
                 mqtt_port: int = 1883,
                 sensor_config: dict = None):
        
        # Default sensor configuration
        if sensor_config is None:
            sensor_config = {
                "my_sensor_type": ["my_sensor_1", "my_sensor_2"]
            }
        
        # Initialize parent class
        super().__init__(agent_id, "my_app_type", mqtt_broker, mqtt_port)
        
        # Store configuration
        self.sensor_config = sensor_config
        
        # Initialize local state
        self.local_state.update({
            "status": "idle",
            "last_action": "none"
        })
        
        # Configure sensors
        self._configure_sensors()
        
        logger.info(f"[{self.agent_id}] MyVirtualAgent initialized")
    
    def _configure_sensors(self):
        """Configure sensors based on sensor_config."""
        for sensor_type, sensor_ids in self.sensor_config.items():
            for sensor_id in sensor_ids:
                self.add_sensor_agent(sensor_id)
                logger.info(f"[{self.agent_id}] Added {sensor_type} sensor: {sensor_id}")
    
    def _process_sensor_update(self, sensor_payload, sensor_id: str):
        """Process sensor data updates."""
        # Your sensor processing logic
        logger.info(f"[{self.agent_id}] Processing {sensor_id}: {sensor_payload.value}")
        
        # Update local state based on sensor data
        with self.state_lock:
            self.local_state["last_sensor_value"] = sensor_payload.value
        
        # Trigger state publication
        self._trigger_state_publication()
    
    def execute_action(self, action_payload: ActionPayload) -> dict:
        """Execute application actions."""
        logger.info(f"[{self.agent_id}] Executing action: {action_payload.actionName}")
        
        try:
            if action_payload.actionName == "my_action":
                # Your action logic here
                result = {"success": True, "message": "Action executed"}
                
                # Update local state
                with self.state_lock:
                    self.local_state["last_action"] = action_payload.actionName
                
                # Trigger state publication
                self._trigger_state_publication()
                
                return result
            else:
                return {
                    "success": False,
                    "message": f"Unknown action: {action_payload.actionName}"
                }
                
        except Exception as e:
            logger.error(f"[{self.agent_id}] Error executing action: {e}")
            return {
                "success": False,
                "message": f"Error: {str(e)}"
            }
```

### Step 2: Create Startup Script

Create a startup script (e.g., `start_my_agent.py`):

```python
#!/usr/bin/env python3
import logging
import time
import sys
import os
import argparse

# Add the project root to Python path
sys.path.append(os.path.dirname(os.path.abspath(__file__)))

from lapras_agents.my_agent import MyAgent  # Import your agent

def main():
    # Set up argument parser
    parser = argparse.ArgumentParser(description='Start My Agent')
    parser.add_argument('--agent_id', type=str, default="my_agent", 
                       help='Agent ID')
    parser.add_argument('--mqtt_broker', type=str, default="143.248.57.73", 
                       help='MQTT broker address')
    parser.add_argument('--mqtt_port', type=int, default=1883, 
                       help='MQTT broker port')
    args = parser.parse_args()
    
    # Set up logging
    logging.basicConfig(
        level=logging.INFO,
        format='%(asctime)s - %(name)s - %(levelname)s - [%(module)s] - %(message)s'
    )
    logger = logging.getLogger(__name__)
    
    agent = None
    try:
        # Initialize agent
        agent = MyAgent(
            agent_id=args.agent_id,
            mqtt_broker=args.mqtt_broker,
            mqtt_port=args.mqtt_port
        )
        logger.info(f"[MY_AGENT] Agent initialized: {args.agent_id}")
        
        # Keep the main thread alive
        while True:
            time.sleep(1)
            
    except KeyboardInterrupt:
        logger.info("[MY_AGENT] Received keyboard interrupt")
    except Exception as e:
        logger.error(f"[MY_AGENT] Error: {e}")
        import traceback
        logger.error(f"[MY_AGENT] Traceback: {traceback.format_exc()}")
    finally:
        if agent:
            agent.stop()
        logger.info("[MY_AGENT] Agent stopped")

if __name__ == "__main__":
    main()
```

### Step 3: Add to Project Structure

1. **Place agent file**: Put your agent class in `lapras_agents/my_agent.py`
2. **Place startup script**: Put your startup script in the project root
3. **Make executable**: `chmod +x start_my_agent.py`

### Step 4: Run the Agent

```bash
# For sensor agents
python start_my_sensor.py --sensor_id my_sensor_1

# For virtual agents
python start_my_virtual_agent.py --agent_id my_app
```

## Modify Existing Application Logic

### Adding New Sensor Types

1. **Create sensor agent class** following the sensor agent template
2. **Implement hardware interface** in `initialize_sensor()`, `read_sensor()`, and `cleanup_sensor()`
3. **Define sensor metadata** in the `read_sensor()` return tuple
4. **Create startup script** for the new sensor

### Adding New Actions to Virtual Agents

1. **Extend `execute_action()` method** to handle new action types
2. **Update local state** when actions are executed
3. **Trigger state publication** after state changes
4. **Add action validation** and error handling

### Modifying Sensor Processing

1. **Override `_process_sensor_update()`** in virtual agents
2. **Add sensor-specific logic** for different sensor types
3. **Update local state** based on sensor readings
4. **Implement rate limiting** if needed

### Configuration Management

1. **Add configuration parameters** to `__init__()` method
2. **Use sensor_config** for dynamic sensor management
3. **Implement `_update_sensor_config()`** for runtime configuration changes
4. **Add configuration validation**

## Best Practices

### Error Handling
- Always wrap hardware operations in try-catch blocks
- Log errors with appropriate detail levels
- Implement graceful degradation for hardware failures

### State Management
- Use `self.state_lock` for thread-safe state access
- Call `_trigger_state_publication()` after state changes
- Keep state updates atomic

### MQTT Communication
- Use QoS 1 for reliable message delivery
- Implement proper topic naming conventions
- Handle connection failures gracefully

### Logging
- Use consistent log format with agent ID prefix
- Log at appropriate levels (DEBUG, INFO, WARNING, ERROR)
- Include context in log messages

### Performance
- Implement rate limiting for sensor readings
- Use efficient data structures for state management
- Minimize blocking operations in main threads

## Example: Complete Temperature Sensor Agent

```python
#!/usr/bin/env python3
import logging
import time
from typing import Optional, Any, Dict

import sys
import os
sys.path.append(os.path.dirname(os.path.dirname(os.path.abspath(__file__))))

from lapras_agents.monnit_sensor_agent import MonnitSensorAgent

logger = logging.getLogger(__name__)

class TemperatureSensorAgent(MonnitSensorAgent):
    """Temperature sensor agent using Monnit temperature sensors."""
    
    def __init__(self, virtual_agent_id: str = "any", 
                 hot_threshold: float = 28.0, cold_threshold: float = 22.0,
                 mqtt_broker: str = "143.248.57.73", mqtt_port: int = 1883):
        
        # Temperature thresholds (configurable)
        self.hot_threshold = hot_threshold
        self.cold_threshold = cold_threshold
        
        # Initialize parent class
        super().__init__("temperature", virtual_agent_id, mqtt_broker, mqtt_port)
        
        # Start sensor discovery and initialization
        self.start_sensor()
        
        logger.info(f"[{self.agent_id}] TemperatureSensorAgent initialized with thresholds: cold<{cold_threshold}°C<normal<{hot_threshold}°C<hot")
```

This guide provides the foundation for creating new agents in the LAPRAS system. Follow the patterns established in the existing codebase and refer to the example implementations for specific details.

# Dashboard Development

📱 **For Dashboard/Frontend Developers**: See **[Dashboard Interface Documentation](https://github.com/PantheraXpoint/lapras-py/blob/main/dashboard_interface/Dashboard_Interface_Documentation.md)** for complete MQTT interface, message formats, and code examples for building dashboard applications.

The dashboard interface provides:
- Real-time device state monitoring via MQTT
- Manual device control commands  
- Standardized Event message structure
- Python and JavaScript client examples
- WebSocket support for web dashboards