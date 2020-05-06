A number of systems will work together to control the robot.  This page lists the high-level plan and other pages will detail out each system and subsystem.

# Monitor
All systems will push data to the monitor so that it is available for inspection and troubleshooting.  The monitor should record everything and support multiple transports for real-time monitoring.  For example, the Drivetrain should be sending instructions that it has received to the Monitor system; similarly, the Drivetrain should send instructions that it is giving to Motor Controllers to Monitor.  All of the data can be accessed thru the Monitor as needed for investigations.  If someone has a live connection to the monitor they can choose to see the instructions the Drive System received and sent.

![monitor components diagram](https://github.com/mrtidy/trash-wagon/blob/master/wiki-content/Software-monitor.png)

Some subsystem of monitor or control should capture all data and compare to past journeys to notify of significant deviations.  For example, significantly more current used could indicate something stuck under the robot or a broken track that can be resolved with simple intervention.

# Control
This Control system runs the main run loop of the robot.  Data such as Range Sensing, Power, and Navigation is used by Control to make decisions to give to the Drivetrain.  Telemetry from Navigation can be compared with instructions previously given to the Drivetrain to determine if the robot is behaving correctly.  Data from Range Sensing can tell the robot that it is getting into a dangerous condition.

![control components diagram](https://github.com/mrtidy/trash-wagon/blob/master/wiki-content/Software-control.png)

# Navigation
The GPS subsystem publishes telemetry data based on its hardware.  The Path Finding subsystem uses the telemetry data to recommend maneuvers.  

# Drivetrain
The drive train accepts data like speed and angle for normal operation.  The data is translated into instructions for the subsystems to move the robot in the desired way.  Some direct commands may also be supported such as emergency-stop.

# Range Sensing
Range sensing data is intended to keep the robot from colliding with objects, driving into dangerous terrain, and possibly for supplementing Navigation data for up-close operations.

# Power
The Power system should report battery levels, voltage, and instantaneous current.

# Chassis
The robot has a conveyor to dump the trash and a door that opens.  These need to be turned on, off, reversed, opened, and closed as needed.  The Control system will send the instructions but this system needs to take the instructions and communicate with the appropriate motor controllers, limit switches, etc.

![chassis components diagram](https://github.com/mrtidy/trash-wagon/blob/master/wiki-content/Software-chassis.png)
