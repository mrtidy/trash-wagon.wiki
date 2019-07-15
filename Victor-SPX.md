The FRC team used the Victor SPX motor controller last season and we'll probably use it next season so we chose to use it at home for this project too.  This motor controller has all of the necessary features and was great to work with but if we end up with brushless motors we'll have to use a different controller for those.

## Preparation
In short, we want to cut off any connectors that were on the motor controller and replace them with Anderson Powerpole connectors.  The color coding we're using for CAN is Green (H) and Yellow (L) so this works well with the wires already on the motor controller.  The color coding for the power lines is Red (V) and Black (Ground) so again that works well.  Things aren't as nice on the motor side of the controller: we're going to use Red (V) and Green (Ground).  With Red / Green pairs on the motor side but Red / Black on the power side we should be able to protect the motor controller from being connected backwards.

![Victor SPX Preparation](https://github.com/mrtidy/trash-wagon/blob/master/wiki-content/VictorSPX-preparation.jpg)

Note that this motor controller still has a 1x3P Dupont connector.  I had run out of Anderson Powerpole connectors and had to terminate the CAN bus so I left the Dupont connector on.  I created a Dupont CAN terminator by crimping a 120Ω resistor on a connector and then heat shrinking it.  The terminator is on this motor controller so that I can do some CAN testing with the Raspberry PI.

![Dupont CAN Terminator](https://github.com/mrtidy/trash-wagon/blob/master/wiki-content/Dupont-terminator.jpg)