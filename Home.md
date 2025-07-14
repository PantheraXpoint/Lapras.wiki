Welcome to the Lapras wiki!
Lapras is a middleware for smart distributed IoT systems developed by [CDSN Lab](http://cds.kaist.ac.kr).
This is the second version of this middleware written in Python and optimized for minimal overhead.
It can be run as a Plug-n-Play middleware with simple modification to fit different scenarios.

## Table of Contents

* [Lapras Philosophy](#lapras-philosphy)
* [Middleware Architecture](https://github.com/PantheraXpoint/lapras-py/wiki/Middleware-Architecture)
* [Getting Started / Device Setup](https://github.com/PantheraXpoint/lapras-py/wiki/Getting-Started---Device-Setup)
* [Application Developer Guide](https://github.com/PantheraXpoint/lapras-py/wiki/Application-Developer-Guide)
* [Sensor Extension Guide](https://github.com/PantheraXpoint/lapras-py/wiki/Sensor-Extension-Guide)
* [CDSN Testbed Documentation](https://github.com/PantheraXpoint/lapras-py/wiki/CDSN-Testbed-Documentation)
* [Citation](#citation)

![Lapras Overview](https://github.com/PantheraXpoint/Lapras/blob/main/figures/overview.png)

## Lapras Philosphy

1. **Modularity**: Sensors can be easily added, removed, or reused across different virtual agents
2. **Scalability**: Each sensor runs as an independent process
3. **Flexibility**: VirtualAgents can have different sensor combinations and control logic
4. **Separation of Concerns**: Sensor data collection is separate from control logic
5. **Efficiency**: Reduce resources in operation and target energy efficient control logic

## Extending Lapras

This architecture easily supports:

- Multiple sensor types per VirtualAgent
- Multiple VirtualAgents in the system
- Sensor sharing between VirtualAgents (different topics)
- Complex control logic in VirtualAgents
- Easy testing and mocking of sensors