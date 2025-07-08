# Application Developer Guide

## Overview

This guide shows you how to build applications and services that interact with the LAPRAS IoT middleware system. You'll learn to create dashboard applications, testing tools, and monitoring services by studying real examples from the codebase.

![Application Developer Overview Figure](https://github.com/PantheraXpoint/Lapras/blob/main/figures/app_dev.png)

## Key Application Types

### 1. Dashboard Applications
Real-time monitoring and control interfaces like `dashboard_app.py`

### 2. Testing and Configuration Tools
Command-line tools like `test_rule_agent.py` and `test_sensor_config_dashboard.py`

### 3. MQTT Service Clients
Custom services that interact with the Lapras system via MQTT

### 4. Virtual Agent Extensions
Custom virtual agents for specific hardware or application domains

## MQTT API Reference

The Lapras system exposes a comprehensive MQTT API for building applications. All communication happens through structured JSON events.

### Core Topics and Message Formats

#### 1. Sensor Data Subscription
**Topic Pattern**: `sensor_broadcast/{sensor_id}`
**Direction**: Sensor → Application
**QoS**: 1

**Message Format**:
```json
{
  "event": {
    "id": "uuid-string",
    "type": "readSensor", 
    "timestamp": "2024-01-15T10:30:00Z"
  },
  "source": {
    "entityId": "infrared_1",
    "entityType": "sensor"
  },
  "payload": {
    "sensor_type": "infrared",
    "value": 25.5,
    "unit": "cm", 
    "metadata": {
      "proximity_status": "near",
      "raw_value": 24.8
    }
  }
}
```

#### 2. Virtual Agent State Updates
**Topic Pattern**: `virtual_to_context/{agent_id}`
**Direction**: Virtual Agent → Application
**QoS**: 1

**Message Format**:
```json
{
  "event": {
    "id": "uuid-string", 
    "type": "updateContext",
    "timestamp": "2024-01-15T10:30:00Z"
  },
  "source": {
    "entityId": "hue_light",
    "entityType": "virtual_agent"
  },
  "payload": {
    "agent_type": "hue_light",
    "state": {
      "power": "on",
      "proximity_status": "near",
      "activity_detected": true
    },
    "sensors": {
      "infrared_1": {
        "sensor_type": "infrared", 
        "value": 25.5,
        "unit": "cm",
        "metadata": {"proximity_status": "near"}
      }
    }
  }
}
```

#### 3. Action Commands to Virtual Agents
**Topic Pattern**: `context_to_virtual/{agent_id}`
**Direction**: Application → Virtual Agent
**QoS**: 1

**Message Format**:
```json
{
  "event": {
    "id": "uuid-string",
    "type": "applyAction", 
    "timestamp": "2024-01-15T10:30:00Z"
  },
  "source": {
    "entityId": "dashboard_app",
    "entityType": "application"
  },
  "target": {
    "entityId": "hue_light",
    "entityType": "virtual_agent"
  },
  "payload": {
    "actionName": "turn_on",
    "parameters": {
      "skip_verification": false
    }
  }
}
```

#### 4. Action Execution Results
**Topic Pattern**: `virtual_to_context_report/{agent_id}`
**Direction**: Virtual Agent → Application
**QoS**: 1

**Message Format**:
```json
{
  "event": {
    "id": "uuid-string",
    "type": "actionReport",
    "timestamp": "2024-01-15T10:30:00Z"
  },
  "source": {
    "entityId": "hue_light", 
    "entityType": "virtual_agent"
  },
  "payload": {
    "command_id": "original-command-uuid",
    "success": true,
    "message": "Light turned on successfully",
    "new_state": {
      "power": "on"
    }
  }
}
```

#### 5. Rule Management Commands
**Topic**: `dashboard_rules_request`
**Direction**: Application → Context Rule Manager
**QoS**: 1

**Message Format**:
```json
{
  "event": {
    "id": "uuid-string",
    "type": "dashboardRulesRequest", 
    "timestamp": "2024-01-15T10:30:00Z"
  },
  "source": {
    "entityId": "rule_tester",
    "entityType": "application"
  },
  "payload": {
    "action": "switch_preset",
    "preset_name": "hue_motion_only",
    "rule_files": null
  }
}
```

**Available Actions**:
- `list_presets` - List available rule presets
- `list` - List currently loaded rules  
- `switch_preset` - Switch to a named preset
- `switch` - Load specific rule files
- `load` - Add additional rule files
- `clear` - Remove all rules

#### 6. Rule Management Responses
**Topic**: `dashboard_rules_response`
**Direction**: Context Rule Manager → Application
**QoS**: 1

**Message Format**:
```json
{
  "event": {
    "id": "uuid-string",
    "type": "dashboardRulesResponse",
    "timestamp": "2024-01-15T10:30:00Z"
  },
  "source": {
    "entityId": "context_rule_manager",
    "entityType": "rule_manager"
  },
  "payload": {
    "command_id": "original-command-uuid",
    "success": true,
    "message": "Switched to preset hue_motion_only",
    "action": "switch_preset"
  }
}
```

#### 7. Sensor Configuration Commands
**Topic**: `dashboard_sensor_config_command`
**Direction**: Application → Context Rule Manager
**QoS**: 1

**Message Format**:
```json
{
  "event": {
    "id": "uuid-string",
    "type": "sensorConfig",
    "timestamp": "2024-01-15T10:30:00Z"
  },
  "source": {
    "entityId": "sensor_config_dashboard",
    "entityType": "application"
  },
  "payload": {
    "target_agent_id": "hue_light",
    "action": "add",
    "sensor_config": {
      "infrared": ["infrared_3", "infrared_4"],
      "motion": ["motion_05"]
    }
  }
}
```

**Available Actions**:
- `configure` - Replace all sensors
- `add` - Add sensors to existing configuration
- `remove` - Remove specific sensors  
- `list` - List current sensor configuration

#### 8. Sensor Configuration Results
**Topic Pattern**: `dashboard_sensor_config_result/{agent_id}`
**Direction**: Virtual Agent → Application
**QoS**: 1

**Message Format**:
```json
{
  "event": {
    "id": "uuid-string",
    "type": "sensorConfigResult",
    "timestamp": "2024-01-15T10:30:00Z"
  },
  "source": {
    "entityId": "hue_light",
    "entityType": "virtual_agent"
  },
  "payload": {
    "command_id": "original-command-uuid",
    "success": true,
    "message": "Successfully added 3 sensors",
    "action": "add",
    "current_sensors": ["infrared_1", "infrared_2", "infrared_3", "infrared_4", "motion_05"]
  }
}
```

## Example 1: Building a Rule Management Tool (test_rule_agent.py)

This example shows how to build a command-line tool for managing automation rules.

### Key Implementation Features

```python
import paho.mqtt.client as mqtt
from lapras_middleware.event import EventFactory, MQTTMessage, TopicManager
import uuid
import time

class RuleAgentTester:
    def __init__(self, mqtt_broker="143.248.57.73", mqtt_port=1883):
        # Create unique client ID to prevent conflicts
        self.client_id = f"RuleAgentTester_{int(time.time())}_{str(uuid.uuid4())[:8]}"
        
        self.mqtt_client = mqtt.Client(client_id=self.client_id)
        self.mqtt_client.on_connect = self._on_connect
        self.mqtt_client.on_message = self._on_message
        
        # Track responses for synchronous operation
        self.responses = {}
        
        # Connect to broker
        self.mqtt_client.connect(mqtt_broker, mqtt_port)
        self.mqtt_client.loop_start()
    
    def _on_connect(self, client, userdata, flags, rc):
        if rc == 0:
            # Subscribe to rule responses
            response_topic = TopicManager.dashboard_rules_response()
            client.subscribe(response_topic, qos=1)
            print(f"✅ Connected and subscribed to rule responses")
    
    def _on_message(self, client, userdata, msg):
        if msg.topic == TopicManager.dashboard_rules_response():
            event = MQTTMessage.deserialize(msg.payload.decode())
            command_id = event.payload.get('command_id')
            success = event.payload.get('success')
            message = event.payload.get('message')
            
            # Store response for later retrieval
            self.responses[command_id] = {
                'success': success,
                'message': message,
                'timestamp': time.time()
            }
            
            status = "✅ SUCCESS" if success else "❌ FAILED"
            print(f"📥 Response: {status} - {message}")
    
    def send_dashboard_rules_request(self, action, preset_name=None, rule_files=None):
        """Send a rule management request."""
        # Create the request event
        event = EventFactory.create_dashboard_rules_request_event(
            action=action,
            preset_name=preset_name,
            rule_files=rule_files,
            source_entity_id=self.client_id
        )
        
        # Send to rule manager
        request_topic = TopicManager.dashboard_rules_request()
        message = MQTTMessage.serialize(event)
        result = self.mqtt_client.publish(request_topic, message, qos=1)
        
        if result.rc == mqtt.MQTT_ERR_SUCCESS:
            print(f"📤 Sent request: {action}")
            return event.event.id
        else:
            print(f"❌ Failed to send request")
            return None
    
    def wait_for_response(self, command_id, timeout=10):
        """Wait for a response to a specific command."""
        start_time = time.time()
        while time.time() - start_time < timeout:
            if command_id in self.responses:
                return self.responses[command_id]
            time.sleep(0.1)
        return None

# Usage example
def test_rule_switching():
    tester = RuleAgentTester()
    
    # List available presets
    cmd_id = tester.send_dashboard_rules_request("list_presets")
    response = tester.wait_for_response(cmd_id)
    
    # Switch to energy efficient preset
    cmd_id = tester.send_dashboard_rules_request("switch_preset", preset_name="aircon_ir_temperature")
    response = tester.wait_for_response(cmd_id)
    
    # Load custom rules
    cmd_id = tester.send_dashboard_rules_request("load", rule_files=["rules/hue_motion.ttl"])
    response = tester.wait_for_response(cmd_id)
```

### Available Rule Presets

The system includes these predefined rule presets:

**Hue Light Presets:**
- `hue_motion_only` - Motion sensor only
- `hue_ir_only` - IR proximity sensor only  
- `hue_ir_motion` - IR + Motion (OR logic)
- `hue_all_sensors` - All sensors (OR logic)

**Aircon Presets:**
- `aircon_motion_only` - Motion sensor only
- `aircon_ir_only` - IR proximity sensor only
- `aircon_all_sensors` - All sensors (OR logic)
- `aircon_door_only` - Door sensor only

**ClubHouse Presets:**
- `back_read` - Back area reading mode
- `front_read` - Front area reading mode
- `back_nap` - Back area nap mode
- `front_nap` - Front area nap mode
- `all_normal` - All areas normal mode
- `all_clean` - All areas cleaning mode

## Example 2: Building a Sensor Configuration Tool (test_sensor_config_dashboard.py)

This example shows how to build a tool for dynamically configuring sensors on virtual agents.

### Key Implementation Features

```python
import paho.mqtt.client as mqtt
from lapras_middleware.event import EventFactory, MQTTMessage, TopicManager
import threading

class InteractiveSensorConfigDashboard:
    def __init__(self, mqtt_broker="143.248.57.73", mqtt_port=1883):
        self.mqtt_client = mqtt.Client(client_id="SensorConfigDashboard", clean_session=True)
        self.mqtt_client.on_connect = self._on_connect
        self.mqtt_client.on_message = self._on_message
        
        # Response tracking
        self.response_received = threading.Event()
        self.last_response = None
        
        # Connect and start
        self.mqtt_client.connect(mqtt_broker, mqtt_port)
        self.mqtt_client.loop_start()
    
    def _on_connect(self, client, userdata, flags, rc):
        if rc == 0:
            # Subscribe to sensor config results from all agents
            result_topic = TopicManager.dashboard_sensor_config_result()
            client.subscribe(result_topic, qos=1)
    
    def _on_message(self, client, userdata, msg):
        if msg.topic == TopicManager.dashboard_sensor_config_result():
            event = MQTTMessage.deserialize(msg.payload.decode())
            self.last_response = event.payload
            self.response_received.set()
    
    def send_sensor_config_command(self, agent_id, action, sensor_config=None):
        """Send sensor configuration command and wait for response."""
        # Reset response state
        self.response_received.clear()
        
        # Create sensor config event
        config_event = EventFactory.create_sensor_config_event(
            target_agent_id=agent_id,
            action=action,
            sensor_config=sensor_config or {},
            source_entity_id="SensorConfigDashboard"
        )
        
        # Send command
        command_topic = TopicManager.dashboard_sensor_config_command()
        command_message = MQTTMessage.serialize(config_event)
        self.mqtt_client.publish(command_topic, command_message, qos=1)
        
        print(f"📤 Sending {action} command to {agent_id}")
        
        # Wait for response
        if self.response_received.wait(timeout=10):
            success = self.last_response.get('success', False)
            message = self.last_response.get('message', 'No message')
            current_sensors = self.last_response.get('current_sensors', [])
            
            if success:
                print(f"✅ Success: {message}")
                if current_sensors:
                    print(f"   Current sensors: {', '.join(current_sensors)}")
            else:
                print(f"❌ Failed: {message}")
            
            return success
        else:
            print("❌ Timeout: No response received")
            return False

# Usage examples
def configure_hue_light_sensors():
    dashboard = InteractiveSensorConfigDashboard()
    
    # Add infrared sensors to hue light
    sensor_config = {
        "infrared": ["infrared_1", "infrared_2"],
        "motion": ["motion_01"]
    }
    dashboard.send_sensor_config_command("hue_light", "add", sensor_config)
    
    # List current sensors
    dashboard.send_sensor_config_command("hue_light", "list")
    
    # Remove specific sensors
    remove_config = {
        "motion": ["motion_01"]
    }
    dashboard.send_sensor_config_command("hue_light", "remove", remove_config)
```

## Example 3: Building a Real-time Dashboard (dashboard_app.py)

This example shows how to build a Streamlit dashboard with real-time monitoring and control.

### Key Implementation Features

```python
import streamlit as st
import paho.mqtt.client as mqtt
from lapras_middleware.event import MQTTMessage, TopicManager, EventFactory
import time
import pandas as pd

class DashboardSubscriber:
    def __init__(self, mqtt_broker="143.248.57.73", mqtt_port=1883):
        self.mqtt_client = mqtt.Client(client_id="StreamlitDashboard")
        self.mqtt_client.on_connect = self._on_connect
        self.mqtt_client.on_message = self._on_message
        
        # Data storage
        self.all_sensors = {}
        self.all_agents = {}
        
        # Connect
        self.mqtt_client.connect(mqtt_broker, mqtt_port)
        self.mqtt_client.loop_start()
    
    def _on_connect(self, client, userdata, flags, rc):
        if rc == 0:
            # Subscribe to all sensor broadcasts
            client.subscribe("sensor_broadcast/+", qos=1)
            # Subscribe to all virtual agent updates
            client.subscribe("virtual_to_context/+", qos=1)
    
    def _on_message(self, client, userdata, msg):
        try:
            event = MQTTMessage.deserialize(msg.payload.decode())
            
            if "sensor_broadcast" in msg.topic:
                # Handle sensor data
                sensor_id = event.source.entityId
                payload = event.payload
                
                self.all_sensors[sensor_id] = {
                    'sensor_type': payload.get('sensor_type'),
                    'value': payload.get('value'),
                    'unit': payload.get('unit'),
                    'metadata': payload.get('metadata', {}),
                    'timestamp': event.event.timestamp
                }
            
            elif "virtual_to_context" in msg.topic:
                # Handle virtual agent state updates
                agent_id = event.source.entityId
                payload = event.payload
                
                self.all_agents[agent_id] = {
                    'agent_type': payload.get('agent_type'),
                    'state': payload.get('state', {}),
                    'sensors': payload.get('sensors', {}),
                    'timestamp': event.event.timestamp
                }
                
        except Exception as e:
            st.error(f"Error processing MQTT message: {e}")
    
    def send_command(self, agent_id, action_name, parameters=None):
        """Send action command to virtual agent."""
        command_event = EventFactory.create_action_event(
            target_virtual_agent_id=agent_id,
            action_name=action_name,
            parameters=parameters or {},
            source_entity_id="StreamlitDashboard"
        )
        
        command_topic = TopicManager.context_to_virtual_action(agent_id)
        message = MQTTMessage.serialize(command_event)
        self.mqtt_client.publish(command_topic, message, qos=1)
        
        return command_event.event.id

# Streamlit Dashboard Implementation
def main():
    st.set_page_config(page_title="Lapras IoT Dashboard", layout="wide")
    st.title("🏠 Lapras IoT Control Dashboard")
    
    # Initialize MQTT subscriber
    if 'subscriber' not in st.session_state:
        st.session_state.subscriber = DashboardSubscriber()
    
    subscriber = st.session_state.subscriber
    
    # Layout
    col1, col2 = st.columns([0.7, 0.3])
    
    with col1:
        st.subheader("📊 Real-time Sensor Data")
        
        # Display sensor data
        if subscriber.all_sensors:
            for sensor_id, data in subscriber.all_sensors.items():
                with st.expander(f"🌡️ {sensor_id} ({data.get('sensor_type', 'unknown')})"):
                    col_a, col_b = st.columns(2)
                    with col_a:
                        st.metric("Value", f"{data.get('value', 'N/A')} {data.get('unit', '')}")
                    with col_b:
                        st.metric("Status", data.get('metadata', {}).get('status', 'Unknown'))
        else:
            st.info("Waiting for sensor data...")
    
    with col2:
        st.subheader("🎛️ Device Control")
        
        # Manual device controls
        if subscriber.all_agents:
            for agent_id, data in subscriber.all_agents.items():
                st.write(f"**{agent_id}**")
                
                current_power = data.get('state', {}).get('power', 'unknown')
                st.write(f"Status: {current_power}")
                
                col_on, col_off = st.columns(2)
                with col_on:
                    if st.button(f"Turn On", key=f"on_{agent_id}"):
                        command_id = subscriber.send_command(agent_id, "turn_on")
                        st.success(f"Sent turn_on command")
                
                with col_off:
                    if st.button(f"Turn Off", key=f"off_{agent_id}"):
                        command_id = subscriber.send_command(agent_id, "turn_off")
                        st.success(f"Sent turn_off command")
                
                st.divider()
        else:
            st.info("Waiting for agent data...")
    
    # Auto-refresh every 2 seconds
    time.sleep(2)
    st.rerun()

if __name__ == "__main__":
    main()
```

## Example 4: Building Custom MQTT Service Clients

### Simple Monitoring Client

```python
import paho.mqtt.client as mqtt
import json
import logging
from datetime import datetime

class LaprasMonitor:
    def __init__(self, mqtt_broker="143.248.57.73", mqtt_port=1883):
        self.client = mqtt.Client(client_id="LaprasMonitor")
        self.client.on_connect = self._on_connect
        self.client.on_message = self._on_message
        
        # Connect
        self.client.connect(mqtt_broker, mqtt_port)
        self.client.loop_start()
    
    def _on_connect(self, client, userdata, flags, rc):
        if rc == 0:
            # Monitor all system traffic
            client.subscribe("#", qos=1)  # Subscribe to all topics
            print("✅ Connected to Lapras MQTT broker")
    
    def _on_message(self, client, userdata, msg):
        try:
            # Parse the message
            if msg.payload:
                data = json.loads(msg.payload.decode())
                event_type = data.get('event', {}).get('type', 'unknown')
                source = data.get('source', {}).get('entityId', 'unknown')
                timestamp = datetime.now().isoformat()
                
                print(f"[{timestamp}] {msg.topic}: {event_type} from {source}")
                
                # Log specific event types
                if event_type == "readSensor":
                    payload = data.get('payload', {})
                    value = payload.get('value')
                    unit = payload.get('unit', '')
                    print(f"  📊 Sensor reading: {value} {unit}")
                
                elif event_type == "updateContext":
                    payload = data.get('payload', {})
                    state = payload.get('state', {})
                    print(f"  🏠 Agent state: {state}")
                
                elif event_type == "actionReport":
                    payload = data.get('payload', {})
                    success = payload.get('success')
                    message = payload.get('message')
                    status = "✅" if success else "❌"
                    print(f"  {status} Action result: {message}")
                    
        except Exception as e:
            print(f"Error processing message: {e}")

# Usage
monitor = LaprasMonitor()
```

### Custom Automation Client

```python
import paho.mqtt.client as mqtt
from lapras_middleware.event import EventFactory, MQTTMessage, TopicManager
import time

class CustomAutomationClient:
    def __init__(self):
        self.client = mqtt.Client(client_id="CustomAutomation")
        self.client.on_connect = self._on_connect
        self.client.on_message = self._on_message
        
        # Track sensor states
        self.sensor_states = {}
        self.agent_states = {}
        
        self.client.connect("143.248.57.73", 1883)
        self.client.loop_start()
    
    def _on_connect(self, client, userdata, flags, rc):
        if rc == 0:
            # Subscribe to sensor data and agent states
            client.subscribe("sensor_broadcast/+", qos=1)
            client.subscribe("virtual_to_context/+", qos=1)
    
    def _on_message(self, client, userdata, msg):
        try:
            event = MQTTMessage.deserialize(msg.payload.decode())
            
            if "sensor_broadcast" in msg.topic:
                sensor_id = event.source.entityId
                payload = event.payload
                
                # Store sensor state
                self.sensor_states[sensor_id] = payload
                
                # Custom automation logic
                self.check_custom_automation_rules()
            
            elif "virtual_to_context" in msg.topic:
                agent_id = event.source.entityId
                payload = event.payload
                
                # Store agent state
                self.agent_states[agent_id] = payload
                
        except Exception as e:
            print(f"Error: {e}")
    
    def check_custom_automation_rules(self):
        """Implement your custom automation logic here."""
        # Example: Turn on lights when motion detected at night
        motion_detected = any(
            sensor.get('metadata', {}).get('motion_status') == 'motion'
            for sensor in self.sensor_states.values()
            if sensor.get('sensor_type') == 'motion'
        )
        
        current_hour = time.localtime().tm_hour
        is_night = current_hour < 7 or current_hour > 20
        
        hue_agent = self.agent_states.get('hue_light', {})
        hue_power = hue_agent.get('state', {}).get('power', 'unknown')
        
        if motion_detected and is_night and hue_power == 'off':
            self.send_action_command('hue_light', 'turn_on')
            print("🌙 Night motion detected - turning on lights")
    
    def send_action_command(self, agent_id, action_name, parameters=None):
        """Send action command to virtual agent."""
        event = EventFactory.create_action_event(
            target_virtual_agent_id=agent_id,
            action_name=action_name,
            parameters=parameters or {},
            source_entity_id="CustomAutomation"
        )
        
        topic = TopicManager.context_to_virtual_action(agent_id)
        message = MQTTMessage.serialize(event)
        self.client.publish(topic, message, qos=1)

# Usage
automation = CustomAutomationClient()
```

## Best Practices for Application Development

### 1. MQTT Connection Management
- Use unique client IDs to prevent conflicts
- Implement proper connection callbacks
- Handle reconnection gracefully
- Use QoS 1 for reliable message delivery

### 2. Event Handling
- Always use the EventFactory for creating events
- Validate event structure before processing
- Implement proper error handling for malformed messages
- Track command IDs for synchronous operations

### 3. State Management
- Cache frequently accessed data locally
- Use threading.Event for synchronous operations
- Implement timeout handling for responses
- Clean up old data to prevent memory leaks

### 4. User Interface Design
- Provide real-time feedback for user actions
- Implement proper loading states
- Show connection status prominently
- Use clear error messages

### 5. Testing and Debugging
- Monitor MQTT traffic during development
- Log all important events with timestamps
- Test with multiple concurrent clients
- Validate message formats against schema

## Integration Patterns

### 1. Request-Response Pattern
Used for commands that need confirmation:
```python
def send_command_and_wait(self, agent_id, action_name, timeout=10):
    command_id = self.send_action_command(agent_id, action_name)
    
    start_time = time.time()
    while time.time() - start_time < timeout:
        if command_id in self.action_responses:
            return self.action_responses[command_id]
        time.sleep(0.1)
    
    return {"success": False, "message": "Timeout"}
```

### 2. Subscribe-Process Pattern  
Used for real-time monitoring:
```python
def _on_message(self, client, userdata, msg):
    event = MQTTMessage.deserialize(msg.payload.decode())
    
    # Process immediately
    self.process_real_time_event(event)
    
    # Store for historical analysis
    self.store_event_data(event)
    
    # Trigger UI updates
    self.notify_ui_update()
```

### 3. Batch Operation Pattern
Used for configuring multiple devices:
```python
def configure_multiple_agents(self, configurations):
    results = {}
    
    for agent_id, config in configurations.items():
        command_id = self.send_sensor_config(agent_id, "configure", config)
        results[agent_id] = self.wait_for_response(command_id)
    
    return results
```

This guide provides the foundation for building robust applications that interact with the Lapras IoT system. Use the provided examples as starting points and adapt them to your specific requirements.