## Adding New Sensors

To add a new sensor to the aircon system:

1. Create a new SensorAgent subclass
2. Implement the required abstract methods:
   - `initialize_sensor()`
   - `cleanup_sensor()`
   - `read_sensor()`
3. Add the sensor to the VirtualAgent using `add_sensor_agent(sensor_id)`
4. Create a start script for the new sensor

## Adding New VirtualAgents

To create a new device type:

1. Create a new VirtualAgent subclass
2. Implement the required abstract methods:
   - `perception()`
   - `execute_action()`
3. Add sensors using `add_sensor_agent()`
4. Define supported action types in `execute_action()`