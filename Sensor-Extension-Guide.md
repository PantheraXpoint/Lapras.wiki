# Sensor Extension Guide

## Overview

This guide shows you how to extend Lapras with new sensor types and virtual agents based on the actual `sensor_agent.py` and `virtual_agent.py` base classes. The modular architecture makes it easy to add custom sensors and create new application agents.

## Understanding the Base Classes

### SensorAgent Base Class (`lapras_middleware/sensor_agent.py`)

The `SensorAgent` base class provides the foundation for all hardware sensor implementations:

**Key Features:**
- Automatic MQTT connection and topic management
- Configurable reading intervals
- Error handling and recovery
- State tracking and metadata support
- Clean startup and shutdown procedures

**Core Architecture:**
```python
class SensorAgent(Agent, ABC):
    def __init__(self, sensor_id: str, sensor_type: str, virtual_agent_id: str, 
                 mqtt_broker: str = "143.248.57.73", mqtt_port: int = 1883):
        self.sensor_type = sensor_type
        self.virtual_agent_id = virtual_agent_id
        self.last_reading_time = 0
        self.reading_interval = 1.0  # Default 1.0s
        self.reading_count = 0
        
        super().__init__(sensor_id, mqtt_broker, mqtt_port)
```

**Required Implementation Methods:**
```python
@abstractmethod
def initialize_sensor(self):
    """Initialize sensor hardware - called at startup."""
    pass

@abstractmethod
def cleanup_sensor(self):
    """Clean up sensor hardware - called at shutdown."""
    pass

@abstractmethod
def read_sensor(self) -> tuple[Any, Optional[str], Optional[Dict[str, Any]]]:
    """Read sensor value and return (value, unit, metadata)."""
    pass
```

### VirtualAgent Base Class (`lapras_middleware/virtual_agent.py`)

The `VirtualAgent` base class provides the foundation for application-level agents:

**Key Features:**
- Multi-sensor management with dynamic configuration
- State-based communication with context manager
- Action execution with verification and reporting
- Thread-safe state management
- Rate-limited transmission control

**Core Architecture:**
```python
class VirtualAgent(Agent, ABC):
    def __init__(self, agent_id: str, agent_type: str, mqtt_broker: str = "143.248.57.73", mqtt_port: int = 1883):
        self.agent_type = agent_type
        self.sensor_data: Dict[str, Dict[str, Any]] = {}
        self.sensor_agents: List[str] = []
        self.last_published_state: Optional[Dict[str, Any]] = None
        self.processed_command_ids: set = set()
        
        super().__init__(agent_id, mqtt_broker, mqtt_port)
```

**Required Implementation Method:**
```python
@abstractmethod
def execute_action(self, action_payload: ActionPayload) -> Dict[str, Any]:
    """Execute an action command and return result."""
    pass
```

## Adding New Sensor Types

### Step 1: Create the Sensor Agent Class

Based on the actual `sensor_agent.py` patterns, here's a complete implementation:

```python
#!/usr/bin/env python3
import logging
import time
import sys
import os
from typing import Optional, Any, Dict

# Add the project root to Python path
sys.path.append(os.path.dirname(os.path.dirname(os.path.abspath(__file__))))

from lapras_middleware.sensor_agent import SensorAgent

logger = logging.getLogger(__name__)

class CustomSensorAgent(SensorAgent):
    """Custom sensor agent following Lapras patterns."""
    
    def __init__(self, sensor_id: str = "custom_sensor_1", 
                 virtual_agent_id: str = "any",
                 mqtt_broker: str = "143.248.57.73", 
                 mqtt_port: int = 1883,
                 reading_interval: float = 1.0,
                 detection_threshold: float = 50.0):
        
        # Store configuration parameters
        self.detection_threshold = detection_threshold
        self.last_error_count = 0
        self.hardware_initialized = False
        
        # Initialize parent class with sensor type
        super().__init__(sensor_id, "custom", virtual_agent_id, mqtt_broker, mqtt_port)
        
        # Set custom reading interval (follows SensorAgent pattern)
        self.set_reading_interval(reading_interval)
        
        # Start sensor hardware (called in SensorAgent.__init__)
        self.start_sensor()
        
        logger.info(f"[{self.agent_id}] CustomSensorAgent initialized with threshold {detection_threshold}")
    
    def initialize_sensor(self):
        """Initialize sensor hardware following Lapras patterns."""
        try:
            # Example hardware initialization
            # For GPIO sensors:
            # import RPi.GPIO as GPIO
            # GPIO.setmode(GPIO.BCM)
            # GPIO.setup(self.pin, GPIO.IN)
            
            # For I2C sensors:
            # import smbus
            # self.bus = smbus.SMBus(1)
            
            # For serial sensors:
            # import serial
            # self.serial_port = serial.Serial('/dev/ttyUSB0', 9600)
            
            # Mark as initialized
            self.hardware_initialized = True
            logger.info(f"[{self.agent_id}] Hardware sensor initialized successfully")
            
        except Exception as e:
            logger.error(f"[{self.agent_id}] Failed to initialize sensor hardware: {e}")
            self.hardware_initialized = False
            raise
    
    def cleanup_sensor(self):
        """Clean up sensor hardware following Lapras patterns."""
        try:
            if self.hardware_initialized:
                # Cleanup hardware resources
                # GPIO.cleanup()
                # self.bus.close()
                # self.serial_port.close()
                pass
            
            logger.info(f"[{self.agent_id}] Hardware sensor cleaned up successfully")
            
        except Exception as e:
            logger.error(f"[{self.agent_id}] Error during sensor cleanup: {e}")
    
    def read_sensor(self) -> tuple[Any, Optional[str], Optional[Dict[str, Any]]]:
        """
        Read sensor value following Lapras metadata patterns.
        
        This method follows the patterns seen in infrared_sensor.py and other sensors:
        - Return (value, unit, metadata) tuple
        - Include status information in metadata
        - Handle errors gracefully
        - Provide threshold-based classification
        """
        try:
            if not self.hardware_initialized:
                return None, None, {"error": "Hardware not initialized"}
            
            # Read raw sensor value (example)
            # raw_value = GPIO.input(self.pin)  # Digital
            # raw_value = self.bus.read_byte(0x48)  # I2C
            # raw_value = float(self.serial_port.readline().decode().strip())  # Serial
            
            # For demonstration, simulate a sensor reading
            import random
            raw_value = random.uniform(0, 100)
            
            # Apply calibration/conversion if needed
            calibrated_value = raw_value
            
            # Create status classification (follows infrared sensor pattern)
            if calibrated_value > self.detection_threshold:
                status = "active"
                detection_status = "detected"
            else:
                status = "inactive"
                detection_status = "not_detected"
            
            # Create comprehensive metadata (follows Lapras patterns)
            metadata = {
                "raw_value": raw_value,
                "threshold": self.detection_threshold,
                "status": status,
                "detection_status": detection_status,
                "sensor_health": "normal",
                "error_count": self.last_error_count,
                "reading_timestamp": time.time(),
                "hardware_status": "operational"
            }
            
            # Reset error count on successful read
            self.last_error_count = 0
            
            # Return following Lapras convention: (value, unit, metadata)
            return calibrated_value, "units", metadata
            
        except Exception as e:
            # Handle errors following Lapras patterns
            self.last_error_count += 1
            error_metadata = {
                "error": str(e),
                "error_count": self.last_error_count,
                "sensor_health": "error",
                "timestamp": time.time()
            }
            
            logger.error(f"[{self.agent_id}] Error reading sensor: {e}")
            return None, None, error_metadata

    def set_threshold(self, new_threshold: float):
        """Update detection threshold dynamically."""
        old_threshold = self.detection_threshold
        self.detection_threshold = new_threshold
        logger.info(f"[{self.agent_id}] Threshold updated: {old_threshold} → {new_threshold}")
```

### Step 2: Create Hardware-Specific Examples

#### GPIO-Based Digital Sensor

```python
class GPIODigitalSensorAgent(SensorAgent):
    """GPIO digital sensor (button, switch, etc.)."""
    
    def __init__(self, sensor_id: str = "gpio_digital_1", 
                 virtual_agent_id: str = "any",
                 gpio_pin: int = 18,
                 pull_up: bool = True,
                 mqtt_broker: str = "143.248.57.73", 
                 mqtt_port: int = 1883):
        
        self.gpio_pin = gpio_pin
        self.pull_up = pull_up
        
        super().__init__(sensor_id, "digital", virtual_agent_id, mqtt_broker, mqtt_port)
        self.start_sensor()
    
    def initialize_sensor(self):
        try:
            import RPi.GPIO as GPIO
            GPIO.setmode(GPIO.BCM)
            
            if self.pull_up:
                GPIO.setup(self.gpio_pin, GPIO.IN, pull_up_down=GPIO.PUD_UP)
            else:
                GPIO.setup(self.gpio_pin, GPIO.IN, pull_up_down=GPIO.PUD_DOWN)
            
            logger.info(f"[{self.agent_id}] GPIO pin {self.gpio_pin} initialized")
            
        except Exception as e:
            logger.error(f"[{self.agent_id}] GPIO initialization failed: {e}")
            raise
    
    def cleanup_sensor(self):
        try:
            import RPi.GPIO as GPIO
            GPIO.cleanup(self.gpio_pin)
        except Exception as e:
            logger.error(f"[{self.agent_id}] GPIO cleanup error: {e}")
    
    def read_sensor(self) -> tuple[Any, Optional[str], Optional[Dict[str, Any]]]:
        try:
            import RPi.GPIO as GPIO
            
            # Read digital value
            digital_value = GPIO.input(self.gpio_pin)
            
            # Convert to boolean (handle pull-up logic)
            if self.pull_up:
                boolean_value = not bool(digital_value)  # Invert for pull-up
            else:
                boolean_value = bool(digital_value)
            
            # Create metadata
            metadata = {
                "gpio_pin": self.gpio_pin,
                "raw_digital": digital_value,
                "pull_up": self.pull_up,
                "button_status": "pressed" if boolean_value else "released"
            }
            
            return boolean_value, "boolean", metadata
            
        except Exception as e:
            logger.error(f"[{self.agent_id}] GPIO read error: {e}")
            return None, None, {"error": str(e)}
```

#### I2C Analog Sensor

```python
class I2CAnalogSensorAgent(SensorAgent):
    """I2C analog sensor (temperature, humidity, etc.)."""
    
    def __init__(self, sensor_id: str = "i2c_analog_1", 
                 virtual_agent_id: str = "any",
                 i2c_address: int = 0x48,
                 i2c_bus: int = 1,
                 mqtt_broker: str = "143.248.57.73", 
                 mqtt_port: int = 1883):
        
        self.i2c_address = i2c_address
        self.i2c_bus_number = i2c_bus
        self.bus = None
        
        super().__init__(sensor_id, "analog", virtual_agent_id, mqtt_broker, mqtt_port)
        self.start_sensor()
    
    def initialize_sensor(self):
        try:
            import smbus
            self.bus = smbus.SMBus(self.i2c_bus_number)
            
            # Test communication
            self.bus.read_byte(self.i2c_address)
            
            logger.info(f"[{self.agent_id}] I2C device at 0x{self.i2c_address:02X} initialized")
            
        except Exception as e:
            logger.error(f"[{self.agent_id}] I2C initialization failed: {e}")
            raise
    
    def cleanup_sensor(self):
        try:
            if self.bus:
                self.bus.close()
        except Exception as e:
            logger.error(f"[{self.agent_id}] I2C cleanup error: {e}")
    
    def read_sensor(self) -> tuple[Any, Optional[str], Optional[Dict[str, Any]]]:
        try:
            # Read raw value from I2C device
            raw_value = self.bus.read_byte(self.i2c_address)
            
            # Convert to meaningful units (example: temperature)
            voltage = (raw_value / 255.0) * 3.3  # Assuming 3.3V reference
            temperature = (voltage - 0.5) * 100  # Example conversion
            
            metadata = {
                "i2c_address": f"0x{self.i2c_address:02X}",
                "raw_value": raw_value,
                "voltage": voltage,
                "conversion_formula": "(V - 0.5) * 100"
            }
            
            return temperature, "celsius", metadata
            
        except Exception as e:
            logger.error(f"[{self.agent_id}] I2C read error: {e}")
            return None, None, {"error": str(e)}
```

### Step 3: Create Startup Script Following Lapras Patterns

```python
#!/usr/bin/env python3
import logging
import time
import sys
import os
import argparse

# Add the project root to Python path
sys.path.append(os.path.dirname(os.path.abspath(__file__)))

from lapras_agents.custom_sensor_agent import CustomSensorAgent

def main():
    # Argument parser following Lapras patterns
    parser = argparse.ArgumentParser(description='Start Custom Sensor Agent')
    parser.add_argument('--sensor_id', type=str, default="custom_sensor_1", 
                       help='Unique sensor identifier')
    parser.add_argument('--virtual_agent_id', type=str, default="any", 
                       help='Associated virtual agent (optional)')
    parser.add_argument('--reading_interval', type=float, default=1.0,
                       help='Sensor reading interval in seconds')
    parser.add_argument('--threshold', type=float, default=50.0,
                       help='Detection threshold value')
    parser.add_argument('--mqtt_broker', type=str, default="143.248.57.73",
                       help='MQTT broker address')
    parser.add_argument('--mqtt_port', type=int, default=1883,
                       help='MQTT broker port')
    args = parser.parse_args()
    
    # Logging setup following Lapras patterns
    logging.basicConfig(
        level=logging.INFO,
        format='%(asctime)s - %(name)s - %(levelname)s - [%(module)s] - %(message)s'
    )
    logger = logging.getLogger(__name__)
    
    logger.info(f"[CUSTOM_SENSOR] Starting sensor agent: {args.sensor_id}")
    
    agent = None
    try:
        # Initialize sensor agent
        agent = CustomSensorAgent(
            sensor_id=args.sensor_id,
            virtual_agent_id=args.virtual_agent_id,
            mqtt_broker=args.mqtt_broker,
            mqtt_port=args.mqtt_port,
            reading_interval=args.reading_interval,
            detection_threshold=args.threshold
        )
        
        logger.info(f"[CUSTOM_SENSOR] Agent initialized successfully")
        
        # Keep the main thread alive (Lapras pattern)
        while True:
            time.sleep(1)
            
    except KeyboardInterrupt:
        logger.info("[CUSTOM_SENSOR] Received keyboard interrupt")
    except Exception as e:
        logger.error(f"[CUSTOM_SENSOR] Error in sensor agent: {e}")
        import traceback
        logger.error(f"[CUSTOM_SENSOR] Traceback: {traceback.format_exc()}")
    finally:
        if agent is not None:
            logger.info("[CUSTOM_SENSOR] Stopping agent...")
            try:
                agent.stop()  # Calls cleanup_sensor()
            except Exception as e:
                logger.error(f"[CUSTOM_SENSOR] Error stopping agent: {e}")
        logger.info("[CUSTOM_SENSOR] Sensor agent stopped")

if __name__ == "__main__":
    main()
```

## Adding New Virtual Agents

### Step 1: Create the Virtual Agent Class

Based on the actual `virtual_agent.py` patterns from `aircon_agent.py` and `light_hue_agent.py`:

```python
#!/usr/bin/env python3
import logging
import time
import sys
import os
from collections import defaultdict
from typing import Dict, Any

# Add the project root to Python path
sys.path.append(os.path.dirname(os.path.dirname(os.path.abspath(__file__))))

from lapras_middleware.virtual_agent import VirtualAgent
from lapras_middleware.event import ActionPayload, SensorPayload

logger = logging.getLogger(__name__)

class CustomVirtualAgent(VirtualAgent):
    """Custom virtual agent following Lapras patterns."""
    
    def __init__(self, agent_id: str = "custom_app", 
                 mqtt_broker: str = "143.248.57.73", 
                 mqtt_port: int = 1883,
                 sensor_config: dict = None,
                 transmission_interval: float = 0.5):
        
        # Transmission control (pattern from aircon_agent.py)
        self.transmission_interval = transmission_interval
        self.last_transmission_time = 0.0
        self.pending_state_update = False
        
        # Initialize parent class
        super().__init__(agent_id, "custom_app", mqtt_broker, mqtt_port)
        
        # Default sensor configuration (pattern from Lapras agents)
        if sensor_config is None:
            sensor_config = {
                "custom": ["custom_sensor_1"],
                "digital": ["digital_sensor_1"]
            }
        
        self.sensor_config = sensor_config
        self.supported_sensor_types = ["custom", "digital", "analog"]
        
        # Initialize local state (pattern from aircon_agent.py)
        self.local_state.update({
            "power": "off",
            "custom_status": "unknown",
            "activity_detected": False,
            "last_action": "none",
            "error_count": 0
        })
        
        # Initialize sensor data storage (pattern from virtual_agent.py)
        self.sensor_data = defaultdict(dict)
        
        # Configure sensors dynamically
        self._configure_sensors()
        
        logger.info(f"[{self.agent_id}] CustomVirtualAgent initialized with sensors: {sensor_config}")
        
        # Publish initial state (pattern from Lapras agents)
        self._trigger_initial_state_publication()
    
    def _configure_sensors(self):
        """Configure sensors following Lapras patterns."""
        total_sensors = 0
        for sensor_type, sensor_ids in self.sensor_config.items():
            if sensor_type not in self.supported_sensor_types:
                logger.warning(f"[{self.agent_id}] Unsupported sensor type: {sensor_type}")
                continue
                
            for sensor_id in sensor_ids:
                self.add_sensor_agent(sensor_id)
                total_sensors += 1
                logger.info(f"[{self.agent_id}] Added {sensor_type} sensor: {sensor_id}")
        
        logger.info(f"[{self.agent_id}] Configured {total_sensors} sensors")
    
    def _update_sensor_config(self, new_sensor_config: dict, action: str = "configure"):
        """Update sensor configuration (pattern from aircon_agent.py)."""
        try:
            if action == "configure":
                self.sensor_config = new_sensor_config
            elif action == "add":
                for sensor_type, sensor_ids in new_sensor_config.items():
                    if sensor_type not in self.sensor_config:
                        self.sensor_config[sensor_type] = []
                    for sensor_id in sensor_ids:
                        if sensor_id not in self.sensor_config[sensor_type]:
                            self.sensor_config[sensor_type].append(sensor_id)
            elif action == "remove":
                for sensor_type, sensor_ids in new_sensor_config.items():
                    if sensor_type in self.sensor_config:
                        for sensor_id in sensor_ids:
                            if sensor_id in self.sensor_config[sensor_type]:
                                self.sensor_config[sensor_type].remove(sensor_id)
                        if not self.sensor_config[sensor_type]:
                            del self.sensor_config[sensor_type]
            
            logger.info(f"[{self.agent_id}] Updated sensor configuration: {self.sensor_config}")
            
        except Exception as e:
            logger.error(f"[{self.agent_id}] Error updating sensor configuration: {e}")
    
    def _process_sensor_update(self, sensor_payload: SensorPayload, sensor_id: str):
        """Process sensor updates (pattern from aircon_agent.py)."""
        current_time = time.time()
        logger.info(f"[{self.agent_id}] Processing sensor update: {sensor_id}, type: {sensor_payload.sensor_type}, value: {sensor_payload.value}")
        
        # Process based on sensor type (pattern from Lapras agents)
        if sensor_payload.sensor_type == "custom":
            self._process_custom_sensor(sensor_payload, sensor_id, current_time)
        elif sensor_payload.sensor_type == "digital":
            self._process_digital_sensor(sensor_payload, sensor_id, current_time)
        elif sensor_payload.sensor_type == "analog":
            self._process_analog_sensor(sensor_payload, sensor_id, current_time)
        else:
            logger.warning(f"[{self.agent_id}] Unsupported sensor type: {sensor_payload.sensor_type}")
    
    def _process_custom_sensor(self, sensor_payload: SensorPayload, sensor_id: str, current_time: float):
        """Process custom sensor updates (pattern from infrared processing)."""
        with self.state_lock:
            # Update sensor data
            self.sensor_data[sensor_id] = {
                "sensor_type": sensor_payload.sensor_type,
                "value": sensor_payload.value,
                "unit": sensor_payload.unit,
                "metadata": sensor_payload.metadata,
            }
            
            # Extract status from metadata (pattern from aircon_agent.py)
            if sensor_payload.metadata and "detection_status" in sensor_payload.metadata:
                detection_status = sensor_payload.metadata["detection_status"]
                
                if self.local_state.get("custom_status") != detection_status:
                    self.local_state["custom_status"] = detection_status
                    logger.info(f"[{self.agent_id}] Updated custom_status to: {detection_status}")
                
                # Update activity detection (pattern from Lapras agents)
                self._update_activity_detected()
                
                # Schedule transmission (pattern from aircon_agent.py)
                self._schedule_transmission()
    
    def _process_digital_sensor(self, sensor_payload: SensorPayload, sensor_id: str, current_time: float):
        """Process digital sensor updates."""
        with self.state_lock:
            self.sensor_data[sensor_id] = {
                "sensor_type": sensor_payload.sensor_type,
                "value": sensor_payload.value,
                "unit": sensor_payload.unit,
                "metadata": sensor_payload.metadata,
            }
            
            # Convert boolean to status
            if isinstance(sensor_payload.value, bool):
                digital_status = "active" if sensor_payload.value else "inactive"
                
                if self.local_state.get("digital_status") != digital_status:
                    self.local_state["digital_status"] = digital_status
                    logger.info(f"[{self.agent_id}] Updated digital_status to: {digital_status}")
                
                self._update_activity_detected()
                self._schedule_transmission()
    
    def _process_analog_sensor(self, sensor_payload: SensorPayload, sensor_id: str, current_time: float):
        """Process analog sensor updates."""
        with self.state_lock:
            self.sensor_data[sensor_id] = {
                "sensor_type": sensor_payload.sensor_type,
                "value": sensor_payload.value,
                "unit": sensor_payload.unit,
                "metadata": sensor_payload.metadata,
            }
            
            # Store the latest analog value
            try:
                analog_value = float(sensor_payload.value)
                self.local_state["analog_value"] = analog_value
                logger.info(f"[{self.agent_id}] Updated analog_value to: {analog_value}")
                
                self._schedule_transmission()
                
            except (ValueError, TypeError) as e:
                logger.warning(f"[{self.agent_id}] Could not convert analog value: {e}")
    
    def _update_activity_detected(self):
        """Update activity detection (pattern from aircon_agent.py)."""
        activity_detected = (
            self.local_state.get("custom_status") == "detected" or
            self.local_state.get("digital_status") == "active"
        )
        
        old_activity = self.local_state.get("activity_detected", False)
        if old_activity != activity_detected:
            self.local_state["activity_detected"] = activity_detected
            logger.info(f"[{self.agent_id}] Updated activity_detected: {old_activity} → {activity_detected}")
    
    def _schedule_transmission(self):
        """Schedule rate-limited transmission (pattern from aircon_agent.py)."""
        current_time = time.time()
        self.pending_state_update = True
        
        if current_time - self.last_transmission_time >= self.transmission_interval:
            self._transmit_to_context_manager()
    
    def _transmit_to_context_manager(self):
        """Transmit state to context manager (pattern from aircon_agent.py)."""
        if self.pending_state_update:
            self._trigger_state_publication()
            self.last_transmission_time = time.time()
            self.pending_state_update = False
            logger.debug(f"[{self.agent_id}] Transmitted state to context manager")
    
    def perception(self):
        """Perception loop (pattern from virtual_agent.py)."""
        current_time = time.time()
        
        # Handle rate-limited transmissions
        if (self.pending_state_update and 
            current_time - self.last_transmission_time >= self.transmission_interval):
            self._transmit_to_context_manager()
        
        # Periodic logging
        if not hasattr(self, '_last_perception_log') or current_time - self._last_perception_log > 10:
            with self.state_lock:
                logger.info(f"[{self.agent_id}] Current state: {self.local_state}")
            self._last_perception_log = current_time
    
    def execute_action(self, action_payload: ActionPayload) -> dict:
        """Execute actions (required by VirtualAgent)."""
        logger.info(f"[{self.agent_id}] Executing action: {action_payload.actionName}")
        
        try:
            if action_payload.actionName == "turn_on":
                return self._turn_on_device()
            elif action_payload.actionName == "turn_off":
                return self._turn_off_device()
            elif action_payload.actionName == "set_mode":
                mode = action_payload.parameters.get("mode", "default")
                return self._set_device_mode(mode)
            else:
                return {
                    "success": False,
                    "message": f"Unknown action: {action_payload.actionName}",
                    "new_state": {}
                }
                
        except Exception as e:
            logger.error(f"[{self.agent_id}] Error executing action: {e}")
            return {
                "success": False,
                "message": f"Error executing action: {str(e)}"
            }
    
    def _turn_on_device(self) -> dict:
        """Turn on the virtual device."""
        try:
            # Your device control logic here
            # hardware_interface.turn_on()
            
            with self.state_lock:
                self.local_state["power"] = "on"
                self.local_state["last_action"] = "turn_on"
            
            # Trigger state publication (pattern from Lapras agents)
            self._trigger_state_publication()
            
            return {
                "success": True,
                "message": "Device turned on successfully",
                "new_state": {"power": "on"}
            }
            
        except Exception as e:
            return {
                "success": False,
                "message": f"Failed to turn on device: {str(e)}"
            }
    
    def _turn_off_device(self) -> dict:
        """Turn off the virtual device."""
        try:
            # Your device control logic here
            # hardware_interface.turn_off()
            
            with self.state_lock:
                self.local_state["power"] = "off"
                self.local_state["last_action"] = "turn_off"
            
            self._trigger_state_publication()
            
            return {
                "success": True,
                "message": "Device turned off successfully",
                "new_state": {"power": "off"}
            }
            
        except Exception as e:
            return {
                "success": False,
                "message": f"Failed to turn off device: {str(e)}"
            }
    
    def _set_device_mode(self, mode: str) -> dict:
        """Set device mode."""
        try:
            # Your mode setting logic here
            valid_modes = ["normal", "eco", "turbo"]
            
            if mode not in valid_modes:
                return {
                    "success": False,
                    "message": f"Invalid mode: {mode}. Valid modes: {valid_modes}"
                }
            
            with self.state_lock:
                self.local_state["mode"] = mode
                self.local_state["last_action"] = "set_mode"
            
            self._trigger_state_publication()
            
            return {
                "success": True,
                "message": f"Device mode set to {mode}",
                "new_state": {"mode": mode}
            }
            
        except Exception as e:
            return {
                "success": False,
                "message": f"Failed to set mode: {str(e)}"
            }
    
    def _trigger_initial_state_publication(self):
        """Trigger initial state publication (pattern from Lapras agents)."""
        try:
            time.sleep(0.5)  # Wait for MQTT connection
            self._trigger_state_publication()
            logger.info(f"[{self.agent_id}] Initial state published")
        except Exception as e:
            logger.error(f"[{self.agent_id}] Error publishing initial state: {e}")
    
    def stop(self):
        """Stop the agent (pattern from virtual_agent.py)."""
        logger.info(f"[{self.agent_id}] CustomVirtualAgent stopping")
        super().stop()
```

### Step 2: Create Startup Script

```python
#!/usr/bin/env python3
import logging
import time
import sys
import os
import argparse

# Add the project root to Python path
sys.path.append(os.path.dirname(os.path.abspath(__file__)))

from lapras_agents.custom_virtual_agent import CustomVirtualAgent

def main():
    # Argument parser following Lapras patterns
    parser = argparse.ArgumentParser(description='Start Custom Virtual Agent')
    parser.add_argument('--agent_id', type=str, default="custom_app", 
                       help='Agent ID')
    parser.add_argument('--transmission_interval', type=float, default=0.5,
                       help='State transmission interval in seconds')
    parser.add_argument('--mqtt_broker', type=str, default="143.248.57.73",
                       help='MQTT broker address')
    parser.add_argument('--mqtt_port', type=int, default=1883,
                       help='MQTT broker port')
    args = parser.parse_args()
    
    # Logging setup
    logging.basicConfig(
        level=logging.INFO,
        format='%(asctime)s - %(name)s - %(levelname)s - [%(module)s] - %(message)s'
    )
    logger = logging.getLogger(__name__)
    
    logger.info(f"[CUSTOM_AGENT] Starting virtual agent: {args.agent_id}")
    
    agent = None
    try:
        # Initialize virtual agent
        agent = CustomVirtualAgent(
            agent_id=args.agent_id,
            mqtt_broker=args.mqtt_broker,
            mqtt_port=args.mqtt_port,
            transmission_interval=args.transmission_interval
        )
        
        logger.info(f"[CUSTOM_AGENT] Agent initialized successfully")
        
        # Keep the main thread alive
        while True:
            time.sleep(1)
            
    except KeyboardInterrupt:
        logger.info("[CUSTOM_AGENT] Received keyboard interrupt")
    except Exception as e:
        logger.error(f"[CUSTOM_AGENT] Error in virtual agent: {e}")
        import traceback
        logger.error(f"[CUSTOM_AGENT] Traceback: {traceback.format_exc()}")
    finally:
        if agent is not None:
            logger.info("[CUSTOM_AGENT] Stopping agent...")
            try:
                agent.stop()
            except Exception as e:
                logger.error(f"[CUSTOM_AGENT] Error stopping agent: {e}")
        logger.info("[CUSTOM_AGENT] Virtual agent stopped")

if __name__ == "__main__":
    main()
```

## Advanced Implementation Patterns

### Threshold Management (from aircon_agent.py)

```python
class ThresholdManagedAgent(VirtualAgent):
    """Virtual agent with dynamic threshold management."""
    
    def __init__(self, agent_id: str = "threshold_agent", **kwargs):
        super().__init__(agent_id, "threshold_managed", **kwargs)
        
        # Threshold configuration (pattern from aircon_agent.py)
        self.threshold_config = {
            "threshold": 25.0,
            "last_update": time.time()
        }
        
        # Add to local state
        self.local_state["threshold"] = self.threshold_config["threshold"]
    
    def _on_connect(self, client, userdata, flags, rc):
        """Override to add threshold subscription."""
        super()._on_connect(client, userdata, flags, rc)
        
        if rc == 0:
            # Subscribe to threshold config commands
            from lapras_middleware.event import TopicManager
            threshold_topic = TopicManager.threshold_config_command(self.agent_id)
            client.subscribe(threshold_topic, qos=1)
            logger.info(f"[{self.agent_id}] Subscribed to threshold config")
    
    def _on_message(self, client, userdata, msg):
        """Override to handle threshold config messages."""
        from lapras_middleware.event import TopicManager
        
        if msg.topic == TopicManager.threshold_config_command(self.agent_id):
            self._handle_threshold_config_message(client, userdata, msg)
        else:
            super()._on_message(client, userdata, msg)
    
    def _handle_threshold_config_message(self, client, userdata, msg):
        """Handle threshold configuration updates."""
        try:
            from lapras_middleware.event import MQTTMessage, ThresholdConfigPayload
            
            event = MQTTMessage.deserialize(msg.payload.decode())
            if event.event.type == "thresholdConfig":
                threshold_payload = MQTTMessage.get_payload_as(event, ThresholdConfigPayload)
                self._process_threshold_config(threshold_payload, event.event.id)
                
        except Exception as e:
            logger.error(f"[{self.agent_id}] Error handling threshold config: {e}")
    
    def _process_threshold_config(self, threshold_payload, command_id: str):
        """Process threshold configuration (pattern from aircon_agent.py)."""
        try:
            config = threshold_payload.config
            
            if "threshold" in config:
                new_threshold = float(config["threshold"])
                
                with self.state_lock:
                    old_threshold = self.threshold_config["threshold"]
                    self.threshold_config["threshold"] = new_threshold
                    self.threshold_config["last_update"] = time.time()
                    self.local_state["threshold"] = new_threshold
                
                logger.info(f"[{self.agent_id}] Threshold updated: {old_threshold} → {new_threshold}")
                self._trigger_state_publication()
                
                # Send success response
                self._send_threshold_config_result(command_id, True, 
                    f"Threshold updated to {new_threshold}")
            else:
                self._send_threshold_config_result(command_id, False, 
                    "No threshold value provided")
                
        except Exception as e:
            logger.error(f"[{self.agent_id}] Error processing threshold config: {e}")
            self._send_threshold_config_result(command_id, False, str(e))
```

### State Verification (from light_hue_agent.py)

```python
class VerifiedStateAgent(VirtualAgent):
    """Virtual agent with state verification."""
    
    def __init__(self, agent_id: str = "verified_agent", **kwargs):
        super().__init__(agent_id, "verified", **kwargs)
    
    def execute_action(self, action_payload: ActionPayload) -> dict:
        """Execute action with verification (pattern from light_hue_agent.py)."""
        logger.info(f"[{self.agent_id}] Executing action: {action_payload.actionName}")
        
        # Check if verification should be skipped
        skip_verification = action_payload.parameters and \
                          action_payload.parameters.get("skip_verification", False)
        
        try:
            if action_payload.actionName == "turn_on":
                # Execute the physical action
                result = self._execute_turn_on()
                
                if skip_verification:
                    # Fast response without verification
                    with self.state_lock:
                        self.local_state["power"] = "on"
                    result["message"] = "Turn ON: executed (verification skipped)"
                else:
                    # Verify actual state
                    verification_success, actual_state, verification_message = \
                        self._verify_action_result("on")
                    
                    with self.state_lock:
                        self.local_state["power"] = actual_state
                    
                    result["success"] = verification_success
                    result["message"] = f"Turn ON: {verification_message}"
                    result["new_state"]["power"] = actual_state
                
                self._trigger_state_publication()
                return result
                
        except Exception as e:
            logger.error(f"[{self.agent_id}] Error executing action: {e}")
            return {
                "success": False,
                "message": f"Error executing action: {str(e)}"
            }
    
    def _verify_action_result(self, expected_state: str, max_retries: int = 2, 
                            retry_delay: float = 0.2) -> tuple:
        """Verify action result (pattern from light_hue_agent.py)."""
        for attempt in range(max_retries):
            try:
                time.sleep(retry_delay)
                actual_state = self._check_device_state()
                
                if actual_state == expected_state:
                    return True, actual_state, f"Verification successful after {attempt + 1} attempt(s)"
                
                if attempt < max_retries - 1:
                    logger.debug(f"[{self.agent_id}] Verification attempt {attempt + 1} failed, retrying...")
                    
            except Exception as e:
                logger.warning(f"[{self.agent_id}] Verification attempt {attempt + 1} failed: {e}")
        
        return False, actual_state, f"Verification failed after {max_retries} attempts"
```

## Testing Your Extensions

### Test Your Sensor

```bash
# Make the startup script executable
chmod +x start_custom_sensor.py

# Test with default settings
python3 start_custom_sensor.py --sensor_id custom_test_1 --reading_interval 2.0

# Test with custom threshold
python3 start_custom_sensor.py --sensor_id custom_test_1 --threshold 75.0

# Monitor MQTT output
mosquitto_sub -h 143.248.57.73 -t "sensor_broadcast/custom_test_1" -v
```

### Test Your Virtual Agent

```bash
# Start the virtual agent
python3 start_custom_virtual_agent.py --agent_id custom_app_test

# Monitor agent state
mosquitto_sub -h 143.248.57.73 -t "virtual_to_context/custom_app_test" -v

# Send test command
mosquitto_pub -h 143.248.57.73 -t "context_to_virtual/custom_app_test" \
  -m '{"event":{"id":"test-123","type":"applyAction","timestamp":"2024-01-15T10:30:00Z"},"source":{"entityId":"test_client","entityType":"application"},"target":{"entityId":"custom_app_test","entityType":"virtual_agent"},"payload":{"actionName":"turn_on","parameters":{}}}'
```

### Integration Testing

```bash
# Test complete system integration
python3 start_context_rule_manager.py &
python3 start_custom_virtual_agent.py --agent_id custom_app &
python3 start_custom_sensor.py --sensor_id custom_sensor_1 &

# Use the sensor config dashboard to add sensor to agent
python3 test_sensor_config_dashboard.py
```

## Best Practices for Sensor Extensions

### 1. Error Handling
- Always wrap hardware operations in try-catch blocks
- Return appropriate error metadata when sensor reads fail
- Implement retry logic for transient failures
- Log errors with sufficient detail for debugging

### 2. State Management
- Use thread-safe state access with `self.state_lock`
- Call `_trigger_state_publication()` after significant state changes
- Implement rate limiting to prevent MQTT flooding
- Keep state updates atomic

### 3. Resource Management
- Properly initialize and cleanup hardware resources
- Handle missing dependencies gracefully
- Implement timeout mechanisms for slow operations
- Clean up on shutdown to prevent resource leaks

### 4. Configuration Management
- Support dynamic sensor configuration via `_update_sensor_config()`
- Validate configuration parameters
- Provide sensible defaults
- Document all configuration options

### 5. Testing and Debugging
- Test both success and failure scenarios
- Monitor MQTT traffic during development
- Use consistent logging patterns
- Implement health checks where appropriate

This guide provides the foundation for extending Lapras with new sensor types and virtual agents. Follow the established patterns from the existing codebase to ensure compatibility and maintainability.